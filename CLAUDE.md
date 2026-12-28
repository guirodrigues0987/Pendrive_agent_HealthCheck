# Pendrive Agent HealthCheck

System triage agent that runs from a USB drive with a local LLM: it collects processes, connections and startup items, compares them with the last scan and explains what looks unusual.

## Stack
Python 3.10+, `psutil`. The LLM is a local server compatible with the OpenAI chat API (llama.cpp or Ollama).

## Commands
```bash
pip install -r requirements-dev.txt
pytest
ruff check . && ruff format --check .
python agent.py --host http://localhost:8080 --model local-model   # needs the LLM server running
```

## Where things are
- `agent.py`: orchestration and prompt. `tools.py`: data collection. `history.py`: snapshots and diff.
- `whitelist.json`: known processes and startup items.

## Constraints
- 100% local: no cloud calls and no telemetry.
- Read-only on the host: the agent never kills, deletes or changes anything.
- Must work on Windows and Linux.
- `scans/` holds data from the user's computer and never goes to Git.
- It is triage, not an antivirus: keep that wording honest.

## Working rules
- Everything in the repository is in English: code, comments, docs, commits and PRs. Talk to the owner in informal Brazilian Portuguese.
- Do only what was asked. Suggest extras instead of adding them.
- Run the checks above before saying something is done, and report what you did not test.
- Work on a short branch and ask for approval before committing or pushing.
- Never commit secrets or personal data.
- At the end of a session, update `docs/STATUS.md`: what changed, what failed and the next step. Keep it short and remove what is no longer true.

@docs/STATUS.md
