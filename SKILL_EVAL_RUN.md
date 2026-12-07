# 🧪 Evaluating the `fastapi-endpoint` Skill

A step-by-step runbook for evaluating, reviewing, and iteratively improving the `fastapi-endpoint` skill with `skill-creator`.

| | |
|---|---|
| 🎯 **Skill under test** | [`.claude/skills/fastapi-endpoint/SKILL.md`](.claude/skills/fastapi-endpoint/SKILL.md) |
| 📁 **Workspace** | `.claude/skills/fastapi-endpoint-workspace/` |
| 🖥️ **Review viewer** | <http://localhost:3117/> |

---

## 🗺️ Workflow at a glance

```mermaid
flowchart LR
    A["1️⃣ Run the eval"] --> B["2️⃣ Review in viewer"]
    B --> C{"Satisfied?"}
    C -- Yes --> D["3.1 Save feedback.json"]
    C -- No --> E["3.2 Improve skill & re-run"]
    E --> B
```

| Step | What you do | Outcome |
|:----:|-------------|---------|
| **0** | Reload plugins (`/reload-plugins`) | `skill-creator` available in the CLI |
| **1** | Run the eval | Workspace, test cases, and iteration-1 results |
| **2** | Review results in the viewer | Feedback submitted |
| **3.1** | Satisfied → save feedback | `feedback.json` written |
| **3.2** | Not satisfied → improve and re-run | Skill updated, iteration-2 results |

---

## 0️⃣ Step 0: Make sure the `skill-creator` plugin is loaded

The `skill-creator` plugin is configured in [`.claude/settings.json`](.claude/settings.json) (`extraKnownMarketplaces` + `enabledPlugins`), so you don't install it by hand. However, the Claude CLI only reads `settings.json` at startup. If you change it while a session is open, reload the plugins from inside the CLI:

```text
/reload-plugins
```

| Situation | What to do |
|-----------|------------|
| First time opening the project, or you just edited `settings.json` | Run `/reload-plugins` (or restart `claude`) |
| `/skill-creator:skill-creator` is not recognized | Run `/reload-plugins`, then check `/plugin` to confirm `skill-creator@claude-plugins-official` is enabled |
| Marketplace not found | Run `/plugin marketplace add anthropics/claude-plugins-official`, then `/reload-plugins` |

> [!TIP]
> After reloading, type `/skill-creator` in the CLI. If it autocompletes, you're ready for Step 1.

---

## 1️⃣ Step 1: Run the eval

Paste this prompt into the Claude CLI:

```text
Use the /skill-creator:skill-creator to evaluate my existing skill at
.claude/skills/fastapi-endpoint. Don't rewrite it yet. Create test cases
for: (a) adding a new endpoint, (b) modifying an existing endpoint, and
(c) two unrelated prompts that should NOT use the skill. Run each with
the skill and without it (baseline), then open the eval viewer.
```

### ✅ What to check afterwards

| Item | Where to look |
|------|---------------|
| **Dedicated workspace** | A `<skill-name>-workspace` folder holds the whole eval process, e.g. `.claude/skills/fastapi-endpoint-workspace/` |
| **Eval definitions** | [`evals/evals.json`](.claude/skills/fastapi-endpoint-workspace/evals/evals.json): each prompt and its assertion conditions |
| **Per-iteration folder** | Each iteration stores its results separately, e.g. [`iteration-1/`](.claude/skills/fastapi-endpoint-workspace/iteration-1). It holds one folder per eval case, each with `with_skill/` and `without_skill/` runs containing the outputs, `grading.json` and `timing.json` |
| **Benchmark results** | [`benchmark.md`](.claude/skills/fastapi-endpoint-workspace/iteration-1/benchmark.md) |

---

## 2️⃣ Step 2: Review in the viewer

Open <http://localhost:3117/> and submit your feedback. Consider:

- 👍 What is good about the current eval?
- 🔧 What could be improved or changed?

> [!IMPORTANT]
> After clicking **Submit All Reviews**, return to the Claude CLI and run the prompt for Step 3.1 or 3.2.

---

## 3️⃣ Step 3: Choose your path

### 3.1 😌 Satisfied, no further testing needed

Run this prompt to save `feedback.json`:

```text
I am done reviewing
```

### 3.2 🔁 Improve the skill and run the eval again

Run this prompt:

```text
I am done reviewing. Use the /skill-creator:skill-creator
to continue the eval of fastapi-endpoint.
I've finished reviewing and submitted feedback in the viewer.
Read feedback.json from the workspace, improve the skill based on it,
and rerun all test cases (with baseline runs).
Then open the viewer again with iteration-1 as the previous workspace.
```

### ✅ What to check afterwards

| Item | Where to look |
|------|---------------|
| **Previous skill version** | Saved in `.claude/skills/fastapi-endpoint-workspace/skill-snapshot` |
| **New iteration results** | `.claude/skills/fastapi-endpoint-workspace/iteration-2` |
| **Keep iterating** | Open <http://localhost:3117/> again and repeat Steps 2 and 3 |

---

## ➕ Additional steps (optional)

### ⚙️ Optimize the skill description

```text
use /skill-creator:skill-creator to run description optimization for
.claude/skills/fastapi-endpoint. The eval outputs look good now.
```

### ⚖️ Blind A/B comparison

```text
use /skill-creator:skill-creator to run a blind comparison of the revised fastapi-endpoint skill against the original
```

**Typical output:**

> The revised skill won all four blind comparisons, in both orderings of the A and B positions.

| Case | Judge round | Winner | Revised skill | Original skill |
|------|-------------|:------:|:-------------:|:--------------:|
| Add endpoint | 1 | Revised | 9.7 | 8.0 |
| Add endpoint | 2 (positions swapped) | Revised | 9.4 | 7.3 |
| Modify endpoint | 1 | Revised | 9.7 | 8.7 |
| Modify endpoint | 2 (positions swapped) | Revised | 9.4 | 8.7 |
