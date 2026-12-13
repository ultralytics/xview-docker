# AGENTS.md

Inference-only Docker container for the 2018 xView Detection Challenge, built from a trimmed copy of [`ultralytics/xview-yolov3`](https://github.com/ultralytics/xview-yolov3).

## Core Principles (CRITICAL)

**Less is more. The simplest solution is the best solution.** The action hierarchy for every change: **Delete > Replace > Add**.

1. **Solve at the owner**: Put behavior in the code path that owns or observes it. For fixes, never guard a symptom with a staleness check, initialization flag, skip-first-call branch, or `try/except` around broken logic; relocate the trigger and delete the wrong path. For features, extend the existing owner rather than creating a parallel abstraction.
2. **Search and reuse first**: Search the whole repository before creating a feature, component, helper, workflow, or utility. Reuse or adapt what exists, consolidate in-scope duplication in the shared owner, and delete duplicate paths. Three similar lines beat a helper nobody else calls.
3. **Delete and modify existing code before creating new code**: Bugfixes are net-negative by default unless deletion and relocation are demonstrably impossible. A new file must first prove it cannot fit cleanly in an existing owner.
4. **Keep scope minimal**: Implement only the simplest complete solution. Avoid impossible-state handling, speculative flags, compatibility shims, policy scaffolding, and unrelated cleanup. Tests are out of scope by default — rely on existing coverage and focused validation; only an uncovered, high-risk regression path justifies minimal new test code.
5. **Ship zero-regression, production-ready changes**: Understand what you remove instead of retaining broken code as insurance. Remove unused imports, functions, types, files, and comments; run relevant cleanup checks; and thoroughly debug and validate the changed owner. Do not break existing features or workflows unless the PR intentionally removes them with evidence.

**Review gate:** for every addition, the reviewer decides whether deleting or changing existing code would have fixed the problem instead — if it would, that is a blocking finding. A missing or thin PR description is never itself a finding.

NEVER push to `main`. NEVER force push. Always start work in a new git worktree (`git worktree add`) on a feature branch and open a PR — never edit the primary checkout directly, it may hold in-flight work.

## PR Workflow

After opening a PR:

1. Wait for the automated PR review and auto-format commit from Ultralytics Actions (`format.yml`), then pull and address every finding.
2. Review the full diff in-session against the Core Principles, performance, and the review gate above, then batch the fixes into one commit and push. After each round of bot or human commits, pull and resume the same reviewer on `<last-reviewed-sha>..HEAD` plus anything that delta could have invalidated. Repeat until the local head matches the live head.
3. Hand off or merge only on a clean final pass: one cold full-diff review returning LGTM with no findings, on a head that is still live at merge time.
4. Never fight other commits: Ultralytics Actions pushes auto-format and header commits, and multiple users may work on the same PR. `git pull --rebase` before pushing; never reset or revert commits you did not author.
5. After the PR merges, clean up: remove local worktrees and branches for it, then `git checkout main && git pull`.

## Commands

```bash
pip3 install -U -r requirements.txt                                  # Python 3.6 on Linux x86_64 only (cp36 torch wheel)
mkdir checkpoints && cp ../xview-yolov3/weights/best.pt checkpoints/ # detect.py loads checkpoints/best.pt
bash run.sh ./1047.tif ./tmp                                         # inference on the bundled sample image
sudo docker build -t friendlyhello . && sudo docker tag friendlyhello ultralytics/xview:v30
sudo docker run -it --memory=8g --cpus=1 ultralytics/xview:v30 bash -c './run.sh /1047.tif /tmp && cat /tmp/1047.tif.txt'
```

- CI is only `format.yml` (Ultralytics Actions: Ruff, docformatter, Prettier, codespell, lychee) and `cla.yml`; nothing builds the image or runs the code.
- No weights ship in the repo (`*.pt` and `checkpoints` are gitignored, but the Docker build context still includes `checkpoints/`).

## Where to look

- `run.sh`: container entry point called by the challenge harness, `python3 detect.py -image_folder $1 -output_folder $2`.
- `detect.py`: loads `checkpoints/best.pt` (plus `checkpoints/classifier.pt` with `-secondary_classifier`), runs `Darknet` from `models.py`, writes `<output_folder>/<image>.txt` and an annotated JPEG to `<output_folder>_img/`.
- `models.py`, `utils/`, `cfg/`: trimmed copy of the `xview-yolov3` model and helpers; fix shared bugs in `xview-yolov3` first.
- `Dockerfile`: `python:3.6.5-onbuild` (installs `requirements.txt`, copies the repo) and moves `1047.tif` to `/1047.tif`.

## Pitfalls

- `Dockerfile` and the pinned `torch-0.4.1-cp36` wheel in `requirements.txt` reproduce the submitted container; treat them as frozen unless the task is to rebuild it.
- Flags use a single dash (`-image_folder`, `-conf_thres`); `-plot_flag`/`-secondary_classifier` use `type=bool`, so any non-empty value is truthy.
- `detect.py` runs on CPU except on macOS, reads `utils/targets_c60.mat` and `./xview.names` relative to the working directory, and `rm -rf`s `-output_folder` and `<output_folder>_img` on start.
- No version or release process; the deliverable is a Docker Hub tag on `ultralytics/xview`.
