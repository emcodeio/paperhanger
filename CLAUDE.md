# CLAUDE.md

## What this is

paperhanger turns a folder of images into desktop and phone wallpapers on macOS: measure, crop into thirds where useful, ML-upscale only when the source is too small, resize to the exact target, export HEIC. It replaces a set of zsh scripts that depended on Pixelmator Pro and ImageMagick.

**All the imaging is CoreGraphics and ImageIO, called in-process through `ctypes`.** `paperhanger/_cg.py` is the only module that touches `ctypes`; `paperhanger/imaging.py` is the only one that touches images. The tool spawns exactly one subprocess, `upscayl-bin`, and nothing else. It used to drive `/usr/bin/sips` for measuring, cropping, resampling, encoding and colour conversion, and that is gone — but the word still appears about ninety times in `paperhanger/`, always as the measurement a construction was accepted on and never as something the code runs. The **seven** defects that motivated the move are `docs/research/2026-09-11-replacing-pixelmator-and-imagemagick.md` section 12, and their numbering ("fact 6") is referenced from the code. That section lists an eighth, which motivated nothing: it was found *during* the migration, in Task 3, and it turned out never to have been a `sips` defect at all — it is ImageIO's, which means it is still ours. Two tasks were spent correcting that attribution, so do not re-merge the eighth into the seven.

## Status

Complete and in use. No work is in progress. `paperhanger/` is the tool: classification, cropping, execution, CLI and reporting. `tests/` is its suite, in three gating tiers. README "Testing" gives the command and the cost of each tier; a bare `uv run pytest` runs tier 1 only. README "Tests that must not be deleted" names the tests that alone guard against a silent wrong wallpaper.

All imaging is CoreGraphics and ImageIO (see above). No code runs `sips`. A photo that needs the model is enlarged once, as a whole frame, and every slice is cut from that frame; above a 300 Mpx 4x frame, each slice is enlarged on its own. Spec section 7 holds the measurement behind that choice.

`library/` holds the tools that add a new batch to the author's wallpaper library. They are not part of the package. They read their paths from the environment and run from the checkout as `uv run python -m library.<tool>` (README, "Adding a batch to a library").

The full-corpus run (tier 4) is the author's acceptance pass and gates nothing. Two operational gaps are known and open: progress lines are not flushed, and SIGHUP is not handled. `library/run_paperhanger.sh` works around both.

## Read first

1. `docs/research/2026-09-11-replacing-pixelmator-and-imagemagick.md` — what was established before design began: the chosen upscaler and its limits, the `sips` findings, the legacy behaviors to preserve or change, test evidence with provenance hashes, and the open design questions.
2. `legacy/` — the scripts being replaced. Reference only. Never extend or "fix" them; the spec cites their behavior.

## Conventions

- Specs, plans and build records are not kept in this repository. The brainstorm, the spec and the plan for a change are written in the author's development notes, outside the repository. This replaces the superpowers default of `docs/superpowers/specs/` and `docs/superpowers/plans/`.
- A build session works from copies in `.superpowers/records/<name>/` inside its worktree: the plan as `<name>.md`, its task file as `<name>.md.tasks.json`. It writes its fence report and handback into that folder and copies its ledger there before it finishes. It never removes or cleans a worktree (`git worktree remove`, `git clean -x`, the finish step's "merge locally"): the session that launched it copies the records out first.
- When a spec becomes the contract the code cites, the build's first task commits it here as a current document. A dated working spec never goes in. The current contract is `docs/superpowers/specs/2026-09-11-paperhanger-design.md`: "spec section N" in the code means a section of that file.
- `.superpowers/` and `.worktrees/` are git-ignored scratch.
- Keep the wallpaper images themselves out of this repo. Test fixtures should be tiny.
