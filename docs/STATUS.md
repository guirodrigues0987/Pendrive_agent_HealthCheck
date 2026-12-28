# Status

Last updated: 2026-12-28

## Current state
- Works on Windows and Linux. Tests: 3 passing, all for `history.py`.
- `agent.py` and `tools.py` have no tests.

## Next
- Tests for `tools.py` with mocked system data.
- Rotation of old snapshots in `scans/`.
- Better error handling when the LLM server fails.

## Learned and ruled out
- Startup item coverage is uneven between Windows and Linux.
