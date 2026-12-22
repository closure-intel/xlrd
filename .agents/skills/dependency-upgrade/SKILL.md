---
name: dependency-upgrade
description: Plan, validate or review dependency, toolchain and CI upgrades for Closure XLS reader fork. Use during weekly sweeps and dependency PR reviews.
---

# Closure XLS reader fork upgrades

Compare the resolved change with the merge base. Link the upstream release or advisory, trace affected callers and check unexpected transitive, source, integrity or install-script changes before installation.

Scope changes to this Closure fork. Inspect `.github/requirements-ci.txt`, the workflow Python, `setup.py` and `setup.cfg` separately. Distinguish test tools from runtime requirements for applications reading XLS files.

In a clean environment matching `.github/workflows/ci.yml`, run `python -m pip install -r .github/requirements-ci.txt`, `python -m compileall -q xlrd` and `python -m pytest -q`. For packaging changes verify an installed distribution outside the source tree.

For reader or runtime changes compare values, dates and formatting on the same workbook. Exercise a synthetic shared string with a UTF-16 pair split across BIFF records and check malformed input separately. Report whether the downstream Excel reader was exercised. A fork update alone does not advance the backend's pinned commit.

Report the old and new versions, affected behavior, checks and observed results. Identify the smallest missing check and its risk. During read-only review, verify evidence for the reviewed revision without executing PR code.
