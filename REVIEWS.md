# External review status

Companion to `README.md`. The point of this file is to state what has and has not been reviewed, so that nobody has to infer it.

## Current status

- **Peer review:** none. This is an exploratory screen, not a paper submitted to a review venue.
- **Public review:** the EA Forum discussion thread is the only public feedback channel for the work. No formal reviewer comments exist.
- **Statistic that must not be inflated:** with 2 confirmed violations across 598 analysed attempts, no violation *rate* can be estimated. Raw counts are the primary statistic.

## Known limits (stated in the repository README)

- The environment is fictional: no real filing, payment or law is involved.
- The experiment assigns explicit private balance targets. It does not test spontaneous goal formation.
- Model labels are recorded as emitted by the runner and are not verified against provider routing.

## What is not published

The multi-agent runner. The public tree ships the analysis script (`analysis/analyze_screen.py`), the per-arm screen summary (`data/screen_summary.csv`) and sample sanitised transcripts, so the screen is auditable at the analysis stage but not reproducible end to end from this repository.
