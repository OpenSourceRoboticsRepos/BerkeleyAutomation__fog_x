# CLAUDE.md

Robo-DM (package `robodm`, formerly `fog_x`), ICRA 2025: robot trajectories in one Matroska (EBML) file, with
images as video streams and every other field as pickled packets.

## Code
- `robodm/trajectory.py` (write, transcode, load), `robodm/backend/` (PyAV, HDF5; `codec_config.py` chooses codecs),
  `robodm/loader/rlds.py`, `robodm/dataset.py` (Ray), `robodm/agent/` (LLM/VLM tools, not used here).
- The code of the paper is commit `5bbb8b` (package `fog_x`): `examples/openx_loader.py` converts RLDS,
  `fog_x/trajectory.py` holds the container, `benchmarks/openx.py` measures loading.

## Docker (replication files, not upstream)
- `Dockerfile`: Python 3.10, CPU only. Current code in `/app` (PyAV 14.2), paper code in `/opt/icra/src` with its
  own venv `/opt/icra/venv` (PyAV 12.3).
- `docker/run_demo.sh`: download shards, convert (FFV1 and AV1), export HDF5, evaluate. Variables: `DATASET`,
  `STEP`, `MAX_SHARDS`, `AV1_STEP`, `WORKERS`, `WORK`.
- `docker/check.py`: `convert`, `hdf5`, `evaluate`, `speed`, `head`. `docker/fetch_data.py`: public OXE bucket.

## Known behaviour
- FFV1 is written as yuv420p, so "lossless" loses colour resolution. At the current commit `video_codec="ffv1"`
  falls back to lossy H.265, and `video_codec="libaom-av1"` fails when the file is closed.
- `Trajectory.close()` of the paper code leaves the container open; `check.py` calls `gc.collect()` after each file.
