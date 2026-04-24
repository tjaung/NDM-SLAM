# API

- high-level lifecycle at the top level
- pipeline telemetry as structured frame/map data
- AR helpers in a dedicated sub-API

Top level API:

- `Initialize(...)`
- `StartVideo(...)`
- `StartDatasetRun(...)`
- `Stop()`
- `Pause()`
- `Resume()`
- `Reset()`
- `Shutdown()`

Top-level data:

- `GetCurrentFrameData()`
- `GetPreviousFrameData()`
- `GetMapState()`
- `GetRunMetrics()`

AR API:

- `api.ar.CreateAnchorAtCurrentPose()`
- `api.ar.CreateAnchor(...)`
- `api.ar.GetAnchors()`
- `api.ar.RemoveAnchor(...)`

Pipeline level API:

- `monocular_slam::SessionConfig`
- `monocular_slam::FrameData`
- `monocular_slam::MonocularPipeline`
- `monocular_slam::MonocularSession`

Top level API:

- `Initialize(...)`
- `Shutdown()`
- `IsInitialized()`
- `ProcessFrame(...)`
- `GetCurrentFrameData()`
- `GetPreviousFrameData()`
- `GetLastFrameData()`
- `StartVideo(...)`
- `StartDatasetRun(...)`
- `Stop()`
- `Pause()`
- `Resume()`
- `Wait()`
- `GetRunMetrics()`
- `session.ar.CreateAnchorAtCurrentPose()`
- `session.ar.CreateAnchor(...)`
- `session.ar.GetAnchors()`
- `session.ar.RemoveAnchor(...)`
- `session.ar.ClearAnchors()`

Exposed Data:

- current pose
- tracking state
- current/previous frame telemetry snapshots
- raw ORB keypoints before mask filtering
- filtered ORB keypoints after mask filtering
- ORB keypoints for the current frame
- tracked keypoints and tracked map-point count
- current dynamic mask
- current estimated depth
- YOLO detections
- optical-flow tracks
- mask-propagation seed points, flowed points, tracked 3D points, and clusters
- keyframe request / keyframe status
- active map keyframe and map-point counts