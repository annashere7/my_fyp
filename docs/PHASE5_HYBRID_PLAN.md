# Phase 5 plan -- hybrid MiDaS + ARCore reconstruction

Status: **PLAN ONLY.** Nothing in this document is implemented.
Prepared on branch `phase-4-android` at `900c3bd`, after supervisor approval
that **both MiDaS and ARCore must remain part of the FYP**.

Evidence base:
- `PHASE4B_M3_METRIC_DEPTH_EXPERIMENT.md`: MiDaS metric calibration did not
  generalise across scenes.
- `PHASE4B_ARCORE_PROBE_REPORT.md`
- `PHASE4B_ARCORE_CONTROLLED_EXPERIMENT.md`
- `PHASE4B_POINT_CLOUD_FEASIBILITY.md`: point cloud not yet validated; Phase 5
  NO-GO until the conditions below are met.

## 1. Current repository state (inspected)

| Component | Current state | Relevance |
|---|---|---|
| Android streaming app (`android/app`) | CameraX -> YUV -> JPEG + JSON metadata (`seq`, `ts_ns`, Camera2 intrinsics) -> OkHttp WebSocket `/ws/video`. Verified on the Pixel 7 Pro over Wi-Fi | **Unchanged.** It is the working live path |
| ARCore probe (`android/arcore_probe`) | Separate app. Logs pose, depth **statistics** and intrinsics. **No depth frames or RGB are saved** | The place to add a capture recorder |
| Backend (`backend/api/main.py`) | MiDaS DPT-Hybrid on streamed frames; float32 `/latest-depth-raw` with `seq`; 8-bit preview | MiDaS remains here |
| Offline reconstruction (`scripts/fyp30_run_pipeline.sh`) | frames -> MiDaS -> COLMAP poses -> `realroom_fuse.py` -> `realroom_cloud_to_map.py` (voxel/SOR/RANSAC floor, free-space carving) -> `.pgm/.yaml` -> Gazebo world -> Nav2 | Most of it can be reused |
| ROS 2 `depth_to_scan.py` | `relative` mode (MiDaS, `near_range_anchor`) and an existing **`metric`** mode (32FC1 + `CameraInfo`, levelled scan) | Metric input already exists downstream |
| ROS 2 `depth_bridge_node` | Reads the 8-bit `/latest-depth-image` | Unchanged in Phase 5 |

**Pre-existing limitation found during inspection.** `realroom_fuse.py`:
- normalises **each MiDaS frame independently** (2nd-98th percentile, then
  `z = 1/(d+0.05)`);
- uses COLMAP poses, which have arbitrary scale;
- never aligns the two, yet the map is written at "0.05 m/cell".

So the current reconstructed maps are **not metric**. Adding ARCore
addresses this while keeping MiDaS.

## 2. Proposed architecture: offline-first "ARCore-anchored MiDaS"

Record a short ARCore session on the phone and reconstruct **offline** on the
laptop with the existing pipeline:
- ARCore supplies **metric pose and per-frame scale**.
- MiDaS supplies **dense depth**, rescaled frame by frame using ARCore's
  confident raw depth.
- The **live streaming path stays exactly as it is.**

Why offline first:
- Thermal: SEVERE status in under 8 minutes in milestone 2.
- It reuses the existing map/world/Nav2 chain.
- It needs no change to the WebSocket protocol or the production app.

```
PHONE (ARCore capture app = probe v0.4, separate from the FYP app)
  ARCore session (RAW depth, 30 fps cap, short capture, cool start)
    per KEYFRAME (2-5 Hz, only when TRACKING and raw depth is fresh with data):
      RGB      : CPU image 640x480 -> JPEG
      RAW depth: 160x90 uint16 mm   + confidence 160x90 uint8
      pose     : t (m), q [x,y,z,w]  (world, OpenGL axes)
      intrinsics: CPU image + texture; timestamps (frame, camera, depth); tracking state
    -> dataset folder (app-private storage), copied over USB

LAPTOP (offline, existing pipeline extended)
  1. MiDaS on each keyframe RGB          -> relative inverse depth D (dense)      [MiDaS]
  2. Per-frame alignment: fit 1/Z = a*D + b on ARCore RAW pixels
     (conf >= 128, 0.5-4 m, fresh, after 10 s warm-up), robust fit,
     half the pixels held out for scoring                                          [MiDaS + ARCore]
  3. Per-pixel depth choice (source-labelled):
       ARCore RAW where confident   |   aligned MiDaS where the frame fit passed   [both]
  4. Back-project with intrinsics; transform with the ARCore pose                  [ARCore pose]
  5. Voxel accumulation -> filtered cloud (existing voxel/SOR/RANSAC)
  6. realroom_cloud_to_map.py (carving from ARCore camera centres) -> metric .pgm/.yaml
  7. Existing world/bake -> Gazebo + Nav2 (unchanged)
```

## 3. Roles

| Stage | MiDaS | ARCore |
|---|---|---|
| Capture | -- | camera, tracking, RAW depth + confidence, pose, intrinsics |
| Dense depth | **main dense source**: every pixel of every keyframe | sparse 160x90; empty without motion |
| Metric scale | none on its own (M3: global calibration does not generalise) | **per-frame scale reference** from confident raw pixels |
| Pose | -- | **sole pose source** (metric), replacing COLMAP's arbitrary scale |
| Gaps (blank walls, no motion) | fills them only if that frame's fit passed | no depth there |
| Evaluation | MiDaS-only baseline (existing pipeline) | ARCore-only map; fused map |
| Live navigation | unchanged (relative scan) | not used live in Phase 5 |

## 4. Data contracts

| Component | Receives | Produces |
|---|---|---|
| Probe v0.4 recorder | ARCore `Frame` | Per keyframe: `rgb.jpg` (640x480), `depth_raw.u16` (160x90 mm, LE), `conf.u8`, `meta.json` (pose `t`/`q`, image and texture intrinsics, depth->image pixel mapping, `frame_ts` / `android_ts` / `depth_ts`, tracking state). Plus `session.json` (device, ARCore version, camera config) |
| Dataset loader (Python) | dataset folder | validated frame list; rejects frames that are not TRACKING, have stale depth or mismatched sizes |
| MiDaS (existing `midas_processor`) | `rgb.jpg` | float32 relative inverse depth, 640x480 |
| Aligner | MiDaS D, ARCore raw + confidence, pixel mapping | per frame: `a`, `b`, inlier count, held-out error, PASS/FAIL |
| Fusion / back-projection | per-pixel depth source, intrinsics, pose | world points with a source label |
| Cloud -> map (existing, small adapter) | cloud, ARCore camera centres | metric `.pgm/.yaml` |
| Nav2 (existing) | `.pgm/.yaml` | unchanged |

**Pixel mapping.** The depth image is 16:9 (it follows the 1920x1080
texture); the CPU image is 4:3 (640x480). Milestone 1 showed texture = CPU x3
with a 180 px vertical crop. So a depth pixel corresponds to the central
640x360 band of the CPU image, at scale x4. The recorder must **log** this
mapping via `Frame.transformCoordinates2d` rather than rely on the derivation.

## 5. Comparing, calibrating and fusing honestly

1. **Compare first.** Per frame, split ARCore's confident raw pixels into fit
   and held-out halves. Report aligned-MiDaS error on the held-out pixels
   only.
2. **Calibrate per frame, never globally** (M3). A frame fails on too few
   inliers, too little depth range, `a <= 0`, or a high held-out error.
   Failed frames contribute **no MiDaS depth**. There is no propagation from
   neighbouring frames in the first version. Thresholds are fixed **before**
   results are inspected.
3. **Fuse only to fill gaps, and measure it.** Build an ARCore-only map, an
   aligned-MiDaS-only map and a fused map from the same recording, and score
   each against tape-measured room geometry. If fusion does not beat
   ARCore-only, report that. MiDaS then remains as baseline, comparison and
   density source.
4. **Pose is not fused.** ARCore pose is used directly; COLMAP stays available
   as a comparison in the existing pipeline.

## 6. Point-cloud generation

For a pixel (u, v) with metric depth Z (Z along the optical axis, as ARCore
defines it):

```
optical frame (x right, y down, z forward):  X = (u - cx) Z / fx,  Y = (v - cy) Z / fy,  Z
ARCore camera frame (OpenGL: +x right, +y up, -z forward):  p_c = (X, -Y, -Z)
world:  p_w = R(q) p_c + t        (q, t from Camera.getPose() of the same frame)
```

- **Intrinsics:** ARCore image intrinsics for 640x480 pixels; for 160x90 depth
  pixels, texture intrinsics divided by 12 (milestone 1 derivation, to be
  confirmed).
- **Filters:** confidence >= 128, Z in 0.5-4 m, TRACKING only, fresh depth
  only, first 10 s discarded, then voxel (5 cm) plus statistical outlier
  removal.

## 7. Handing over to ROS 2

- **Phase 5:** the metric cloud goes through `realroom_cloud_to_map.py` to
  `.pgm/.yaml`, then the existing `map_server`, Gazebo world and Nav2.
  - The obstacle band is a range of world Y; gravity-up is expected but must
    be confirmed with RANSAC on the floor plane.
  - Axis conversion to REP-103: `x = -Z_ar`, `y = -X_ar`, `z = Y_ar`
    (right-handed).
- **Later, optional:** metric depth as 32FC1 + `CameraInfo` into
  `depth_to_scan`'s existing `metric` mode. This is only meaningful with the
  phone physically mounted on a robot.

## 8. Implementation sequence

| Step | Work | Touches production? |
|---|---|---|
| **P5.1** | **Probe v0.4 keyframe recorder** (dataset bundle in section 4) plus unit tests for the binary writer | probe module only |
| P5.2 | Python dataset loader and validator (association, sizes, pixel mapping, freshness) | new script |
| P5.3 | ARCore-only point cloud plus planarity test (the missing dense validation) | new script |
| P5.4 | MiDaS per-frame alignment with held-out scoring | new script, reuses `midas_processor` |
| P5.5 | Fused cloud; three-map comparison against tape geometry | new script |
| P5.6 | Pose adapter for `realroom_cloud_to_map.py` (ARCore centres instead of COLMAP `images.txt`), then Gazebo/Nav2 on the metric map | optional flag; default COLMAP path unchanged |
| P5.7 (optional) | live metric depth topic | later decision |

## 9. Main risks and validation

| Risk | Validation |
|---|---|
| Thermal (SEVERE in under 8 min) | captures <= 3 min, cool start, 30 fps cap, RAW-only mode; thermal status logged per keyframe |
| ARCore depth needs motion and texture | steady walking capture; report the share of keyframes with confident depth |
| Wrong depth->image pixel mapping | recorder logs `transformCoordinates2d`; check by projecting a known edge (door frame) from both sources |
| Pose/depth timing mismatch | require fresh depth per keyframe; report how many are rejected |
| MiDaS fit unstable per frame | held-out error per frame; PASS/FAIL thresholds fixed in advance |
| Fusion does not help | three-map comparison, reported either way |
| AUTOMATIC warm-up garbage | RAW only; discard the first 10 s |
| ARCore world re-adjustment | short captures; check the start/end positions of a marked spot |

## 10. Minimum experiments before claiming successful 3D reconstruction

1. **Dense ARCore planarity:** walk past 2-3 tape-measured flat targets. Each
   must be planar within a few cm, and the distance between parallel surfaces
   must match the tape.
2. **Held-out MiDaS alignment:** error on held-out confident pixels, and the
   share of frames that pass.
3. **Three-map comparison** (ARCore-only / MiDaS-only / fused) against tape
   room dimensions (wall-to-wall lengths, one obstacle position), plus the
   existing MiDaS + COLMAP baseline.
4. **Repeatability:** two captures of the same room agree within a stated
   tolerance.
5. **Nav2 end-to-end:** the metric map loads in Gazebo and a goal is reached.
   This shows the pipeline works, not that the map is accurate.

Exact tape readings (not nominal ones) are required throughout.

## 11. Recommendation and first task

Adopt **offline-first ARCore-anchored MiDaS fusion**:
- ARCore provides metric pose and per-frame scale.
- MiDaS remains the dense depth estimator, calibrated per frame against
  ARCore, and is always reported against an ARCore-only baseline.
- The live streaming app and ROS 2/Nav2 stay untouched.

**First task: P5.1 -- probe v0.4 keyframe recorder.** It is confined to the
probe module. For each fresh, confident, TRACKING frame, at most 2-5 per
second, it saves:
- RGB as JPEG;
- raw depth and confidence;
- the pose;
- both sets of intrinsics and the depth->image pixel mapping;
- all three timestamps.

Everything goes to app-private storage, with no network, plus unit tests for
the file format.

**Acceptance:** a 60 s capture yields a dataset whose frames all pass an
association check.
