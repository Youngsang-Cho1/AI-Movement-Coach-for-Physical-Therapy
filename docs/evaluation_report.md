# Evaluation report

Pilot feasibility study — not clinical validity.

## Status (2026-12-07)
No labeled volunteer data yet. Angle error, rep-count agreement and feedback
precision/recall are **not yet validated**. Everything below is informal.

## Informal tests
| Test | Result |
|---|---|
| Unit tests (synthetic skeletons) | 19/19 pass |
| Own demo, knee extension, side view (phone camera at floor level, ~2.5 m) | Tracking reliable most of the time; angle, hold timer and all three messages (`good_rep`, `extend_more`, `hold_longer`) fire |
| Same, front view | Extended foot hides the ankle → `low confidence: ankle`; knee angle jitters and reps are over-counted (12 → 15 within ~1.5 s) |
| Public CDC 30-s chair stand video, 20-s demo segment (sit-to-stand) | 3 stands counted vs ~6 visible by eye (unlabeled). Missed: rep already in progress at clip start (by design, rest pose required); reps with a second person in frame (tracker appears to follow them) |
| Processing latency (MacBook, video file, frame grabbed → feedback ready) | mean 21 ms, p95 32 ms. Excludes camera capture and display |

## Known issues
- **Knee extension rep never closes if the foot rests forward.** A rep ends only
  when the knee drops below `return_angle` (110°). Resting with the foot ahead of
  the knee (~120–145°) keeps the state in `returning`; lifting again re-enters
  `holding` and counts another good rep, so `good_reps` can exceed `reps`
  (seen: reps 3, good 9).
- **Full video vs clip differ.** The CDC 20-s segment gives 3 reps on its own but 0
  when processed inside the full 2-min video. Not caused by side selection (L and R
  both give 3). Cause unknown.
- Single-person assumption; a second person in frame can take over tracking.
- Tempo limits (`min_ascent_s` 0.6 s) suit slow rehab reps; a speed test such as the
  30-s chair stand triggers `ascent_too_fast` by design.

## To do (from docs/evaluation_protocol.md)
Record 2–3 consenting volunteers, label reps / reference angles / therapist feedback,
vary lighting and camera position, run `coach.evaluation.evaluate` on held-out sets.

Targets (project goals, not results): MAE ≤ 5°, exact reps in ≥ 95% of sets,
feedback precision ≥ 90%, recall ≥ 85%.

## Limitations
Small n, 2D reference vs 3D estimate, single camera, no clinical validation.
