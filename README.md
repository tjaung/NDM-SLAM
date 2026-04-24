# NDM-SLAM.

A SLAM algorithm that runs on monocular cameras in real time on dynamic settings.
This repo gives a simple API for using it. There are example scripts in the examples folder.

The package is used by starting a session for the slam pipeline. During each frame, it exposes some data like object segmentation, optical flow tracking, orbslam data, etc. This exposed data can then be fetched using session level and top level api functions.

### Build

This is built on a Mac OS platform, but it tries to be platform agnostic. Recommended to use a Mac computer for this just in case.

From `package/`:

```bash
./build.sh
```
After building, you can try examples:

```
// for running on a dataset, you must download a TUMS dataset and point the example to the dataset path
./examples/dataset_debug_session \
  Vocabulary/ORBvoc.txt \                      
  apps/Monocular/TUM3.yaml \                   
  path/to/dataset

// for running the live video from your webcam:
./examples/video_debug_session \
  Vocabulary/ORBvoc.txt \
  apps/Monocular/TUM3.yaml \
  0     

// for ar:
./examples/video_ar_session \
  Vocabulary/ORBvoc.txt \
  apps/Monocular/TUM3.yaml \
  0
  ```

  # NDM-SLAM
