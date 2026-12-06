# Claude Code setup

## Default project settings (`.claude/settings.json`)

These defaults are checked into the repo and apply to everyone who trusts the folder:

| Setting | Value | Purpose |
|---|---|---|
| `model` | `claude-sonnet-5-5` | Default model for the project, so skill evals are comparable across the team. |
| `extraKnownMarketplaces` | `claude-plugins-official` (GitHub: `anthropics/claude-plugins-official`) | Registers the official plugin marketplace. |
| `enabledPlugins` | `skill-creator@claude-plugins-official` | Enables the skill-creator plugin. |

Claude Code should offer to install the plugin when you trust the folder. If it doesn't, or you see "enabled in project settings but isn't installed", run:

```
claude plugin install skill-creator@claude-plugins-official --scope project
```

## What `/skill-creator:skill-creator` does for us

It helps build and improve Claude Code skills, which are reusable instruction packs like the `fastapi-endpoint` skill in this repo. It does five things:

1. **Create a skill from scratch.** It interviews you about the workflow, then drafts a `SKILL.md` with a trigger description and instructions. It can add helper scripts or reference files.
2. **Edit or improve an existing skill.** For example, tighten `fastapi-endpoint` or the backend skill in `.claude/skills/backend/SKILL.md`.
3. **Run evals.** It writes test prompts, runs them with and without the skill using subagents, and grades the outputs against assertions.
4. **Benchmark with variance analysis.** It aggregates multiple runs into `benchmark.json`, so you can see whether the skill beats the baseline in pass rate, time and tokens.
5. **Optimize the description.** It tunes the skill's `description` field so the skill triggers when it should and stays quiet when it shouldn't (via `run_loop.py`).

### Repo conventions for evals

- Evals go under `<skill>-workspace/iteration-N/eval-<name>/<config>/run-1/`, with `<config>` set to `with_skill` or `without_skill`.
- Evals run on Sonnet 5.5 (`claude-sonnet-5-5`), and subagents are spawned with `model: "sonnet"`.
- Runs are graded automatically; the eval viewer is optional.

The full rules live in the "Skill evals" section of [CLAUDE.md](../../CLAUDE.md).
