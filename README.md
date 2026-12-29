# Glimmer repair data

**640 public code edits for training and validating a model that writes unified diffs.** Each exercise starts with an upstream task description and the code before a change. The target is the patch to the selected source files.

| Split | TypeScript | Rust | Python | JavaScript | Total |
| --- | ---: | ---: | ---: | ---: | ---: |
| [Train](dataset/train.jsonl) | 315 | 132 | 114 | 28 | 589 |
| [Validation](dataset/validation.jsonl) | 24 | 9 | 15 | 3 | 51 |

## Read one example

Run from the repository root with Python 3.

```sh
python3 - <<'PY'
import json
from pathlib import Path

with Path("dataset/train.jsonl").open(encoding="utf-8") as rows:
    messages = json.loads(next(rows))["messages"]

for message in messages:
    print(message["role"], message["content"], sep="\n")
PY
```

Each JSON line contains a `messages` array. The system message specifies the patch format. The user message contains a short task and one-based excerpts. The assistant response is a unified diff. Use only the assistant response as a training target. Reserve validation for checkpoint selection.

## Check an edit

Look up the file and one-based row number in [attribution.jsonl](attribution.jsonl). The record links to the upstream commit, names the changed source paths and identifies the parent revision. Apply the patch to those full files at the parent revision. The excerpts omit unrelated lines.

All 640 edits passed `git apply --check` on their selected parent files and reproduced the corresponding committed contents. The split keeps shared source and test paths together. The selection filters repeated edits and matching code windows.

630 changes have an assertion signal in the upstream diff. The other 10 are focused Farm bundler changes. An assertion signal is a heuristic. The upstream projects' complete test suites were not run for these rows. Commit subjects can leave requirements implicit, and historical APIs can differ from current versions. The separate test set, benchmark prompts, reference solutions and model weights are excluded from this release.

## Sources and licenses

These examples come from 14 public repositories, including [Farm](https://github.com/farm-fe/farm), [Farm.js](https://github.com/farming-labs/farm.js), [Vite](https://github.com/vitejs/vite), [Tokio](https://github.com/tokio-rs/tokio) and [pytest](https://github.com/pytest-dev/pytest). Each attribution record links its source to the exact MIT or BSD-3-Clause notices in [licenses](licenses). Keep the applicable copyright and license notices with redistributed material.

Verify the release files with `shasum -a 256 -c SHA256SUMS` on macOS or `sha256sum -c SHA256SUMS` on Linux.
