# Bug log

Newest first.

## 001 — Slack client import fails on a clean install: `aiohttp` is an undeclared runtime dependency

**Cause:** `src/iras/tools/slack.py:48` imports `slack_sdk.web.async_client.AsyncWebClient`, which needs `aiohttp`. `slack-sdk` lists `aiohttp` only under its `optional` extra, and `pyproject.toml` never declares it, so it was only present when another package happened to pull it in. A fresh `pip install -e ".[dev]"` (CI run 50680208613, 2026-12-20, slack-sdk 3.53.0) installs no `aiohttp`; `mock.patch("slack_sdk.web.async_client.AsyncWebClient")` then falls back to attribute lookup and fails with `AttributeError: module 'slack_sdk.web' has no attribute 'async_client'` (`tests/integration/nodes/test_postmortem_node.py::TestPostMortemNode::test_build_slack_client_with_token_returns_real_client`). The same import would fail at runtime in production.

**Fix:** `pyproject.toml:24` — declared `"aiohttp>=3.7.3,<4"` (slack-sdk's own range for it) in `[project.dependencies]`.

**Verified:** reproduced locally — with `aiohttp` made unimportable, `pkgutil.resolve_name("slack_sdk.web.async_client.AsyncWebClient")` (what `mock.patch` uses) raises exactly that `AttributeError`; with `aiohttp` present it resolves. After the fix: `pyproject.toml` parses with `aiohttp` declared; the Slack integration + unit tests pass locally (27 passed). The clean-install proof is the PR #17 CI re-run.
