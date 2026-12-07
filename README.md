# Pet Clinic API

FastAPI backend for the Pet Clinic application.

## Prerequisites

- Python 3.12+
- [`uv`](https://docs.astral.sh/uv/)

## Setup

```bash
cd backend_app
uv sync
```

## Run

```bash
uv run uvicorn petclinic.main:app --reload --app-dir src
```

The API is available at http://localhost:8000, with interactive docs at http://localhost:8000/docs.

## Test

```bash
uv run pytest
```


## Evaluating Claude skills

The `skill-creator` plugin is enabled through [`.claude/settings.json`](.claude/settings.json). If you open the project or edit that file while the Claude CLI is running, run `/reload-plugins` in the CLI so the plugin is picked up.

To evaluate and iteratively improve the `fastapi-endpoint` skill with `skill-creator`, follow the step-by-step runbook in [SKILL_EVAL_RUN.md](SKILL_EVAL_RUN.md). It covers running the eval, reviewing results, and improving the skill and re-running.

Background on the default settings and what skill-creator does: [claude-setup](docs/tech/claude-setup.md).