# AI Movement Coach for Physical Therapy

Webcam app giving real-time feedback on PT exercises using MediaPipe pose estimation.
Pilot/feasibility project — **not a clinical tool**.

Exercises: seated knee extension, sit-to-stand, shoulder raise.

## Setup
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
scripts/download_model.sh
pytest
```
If `import coach` fails on macOS (hidden `.pth`): `chflags nohidden .venv/lib/python3*/site-packages/*.pth`.
If macOS keeps re-hiding it, run without the entry point: `PYTHONPATH=src python -m coach.run ...`.

macOS camera notes: the terminal app needs Camera permission (System Settings → Privacy &
Security → Camera), otherwise the run ends with `frames: 0`. With an iPhone nearby,
Continuity Camera adds a second device and OpenCV's index order may differ from the
system's; try `--source 0` and `--source 1`.

## Run
```bash
coach knee_extension --source 0                       # webcam, side view
coach sit_to_stand --source clip.mp4 --no-display --out runs/clip
coach shoulder_raise --source 0                       # webcam, front view
```
Therapist targets live in `configs/<exercise>.json` (e.g. `target_angle`, `hold_s`).
When tracking is unreliable (low landmark confidence, no person, jumps) the app withholds
movement advice and asks you to adjust camera/lighting.

## Record test clips
```bash
python -m coach.tools.record --volunteer v1 --exercise knee_extension --set 1 --camera side
```
Asks for consent confirmation first; clips stay local (git-ignored).

## Layout
- `src/coach/exercises/` — per-exercise state machines (reps, hold, tempo, lean)
- `src/coach/tracker.py` — MediaPipe pose wrapper; `run.py` — webcam/video runner + latency logging
- `src/coach/evaluation/` — metrics + `evaluate.py`; `tools/annotate_angle.py` — manual reference angles
- `docs/evaluation_protocol.md`, `docs/consent_template.md`

## Status
Logic is unit-tested on synthetic skeletons and demoed live (side view). **Not yet validated
on labeled volunteer video.** Informal results and known issues: `docs/evaluation_report.md`.
