---
name: gemini
description: >
  Local Gemini for large-context analysis, multimodal reasoning, architecture
  review. Runs on the Antigravity CLI (`agy`, Gemini 4 Neon High) by default, with the
  legacy `gemini` CLI as fallback. Use when user says /gemini, asks to consult Gemini,
  or when Gemini's strengths (long feature chains, large context, grounded search,
  multimodal) complement Claude's analysis. Also the third voice in a Duetto duet, for
  specific tasks only. NOT a code reviewer or judge.
user-invocable: true
argument-hint: "<prompt or review request>"
compatibility: Requires the Antigravity CLI (`agy`) or the legacy `gemini` CLI installed and authenticated.
---

# Gemini

Use the local Gemini backend through the wrapper scripts. The skill auto-selects its backend (see below); the public flags and output shapes are identical regardless of which backend runs, so consumer skills (`/coordinate`, `/pr`, `/handover`, `/verify`, debate mode) need no changes.

## Backends

The wrappers resolve a backend via the `GEMINI_BACKEND` env var (default `auto`):

| `GEMINI_BACKEND` | Backend | Model | Notes |
|---|---|---|---|
| `auto` *(default)* | `agy` if installed, else `gemini` | Gemini 4 Neon High (agy) | Prefer the modern CLI |
| `agy` | Antigravity CLI (`agy` ≥ 1.5) | `--model` per call, default `gemini-4-neon-high` | Required after 18/6/2026 when the legacy CLI stops serving the Google One AI Pro plan |
| `gemini` | Legacy Gemini CLI (`gemini`) | auto → 3.1 Pro, 2.5 fallback | Needed for `--list` (session listing) and very large prompts |

Key differences on the **agy** backend (handled transparently by the wrappers):
- Model per call (agy 1.5, 16/12/2026). The reasoning level is part of the id (`agy models` lists them); `--effort` is never passed because agy refuses it on Neon and Carbon. Default `gemini-4-neon-high`; `--fast` → `gemini-4-hydrogen-high`; `--deep` → `gemini-4-neon-xhigh`; `--model <id>` passes any agy id (`gemini-4-carbon-high`, ...).
- The prompt is attached to the flag (`--print=<text>`): agy's `--print` does not read stdin. Prompts over 50 KB travel as a file that agy reads with its own tools.
- agy is an agent: in print mode it CAN write files in the working directory if the prompt invites it. Always say "answer inline, do not write files" unless writing is the point.
- Gemini 3.1 Pro is retired (agy warns and falls back). Requires the Google AI Pro plan for Neon and Carbon: the free Starter quota serves Hydrogen only.
- JSON output comes from the prompt instruction (`--structured` still works, prints clean JSON).
- `--plan` is implicit (single-shot `--print` is non-interactive); `--yolo` maps to `--dangerously-skip-permissions`.
- `--resume latest` → `agy -c`; `--resume <id>` → `agy --conversation <id>`. Numeric session indices have no agy mapping.
- `--list` (session listing) is gemini-only and transparently falls back to the legacy CLI.

## Context

- Working directory: !`pwd`
- Current branch: !`git branch --show-current 2>/dev/null || true`
- Git status: !`git status -sb 2>/dev/null | head -20 || true`

## Workflow

1. Decide whether the request is a **consultation** (ask) or a **code review**.
2. For consultations, decide the session strategy (see below).
3. For reviews, use the review wrapper (see below).

### Consultations

Start a fresh consultation (default — most common case):

```bash
bash "${CLAUDE_SKILL_DIR}/scripts/gemini-ask.sh" "<prompt>"
```

Resume the latest Gemini session when the user is clearly continuing a previous Gemini conversation:

```bash
bash "${CLAUDE_SKILL_DIR}/scripts/gemini-ask.sh" --resume latest "<follow-up prompt>"
```

Resume a specific session by index:

```bash
bash "${CLAUDE_SKILL_DIR}/scripts/gemini-ask.sh" --resume 2 "<follow-up prompt>"
```

List available sessions for the current project:

```bash
bash "${CLAUDE_SKILL_DIR}/scripts/gemini-ask.sh" --list
```

### Approval Modes

- `--plan`: Read-only mode. Best for analysis, reviews, and when Gemini should not touch files.
- `--yolo`: Auto-approve all tool calls. Only for trusted automated tasks.
- `--approval <mode>`: Explicit mode — one of `default`, `auto_edit`, `yolo`, `plan`.

Default is `default` for consultations. Reviews default to `plan`.

### Code Reviews

Use the dedicated review wrapper. It defaults to `plan` mode for safety.

```bash
bash "${CLAUDE_SKILL_DIR}/scripts/gemini-review.sh" --uncommitted
bash "${CLAUDE_SKILL_DIR}/scripts/gemini-review.sh" --base main
bash "${CLAUDE_SKILL_DIR}/scripts/gemini-review.sh" --commit <sha>
```

Add custom instructions with `--prompt`:

```bash
bash "${CLAUDE_SKILL_DIR}/scripts/gemini-review.sh" --uncommitted --prompt "Focus on security"
```

## Depth Control

Choose the depth level based on task complexity (agy backend; the legacy `gemini` backend maps the same flags to 2.5 Flash / auto / Pro):

- `--fast`: `gemini-4-hydrogen-high`. Quick lookups, simple questions, bulk work. Cheapest on the quota.
- *(default)*: `gemini-4-neon-high`. The normal level for real work.
- `--deep`: `gemini-4-neon-xhigh`. Hard problems where more reasoning is worth the quota.
- Carbon (`--model gemini-4-carbon-high`) is NOT the default: on the 16/12 bench it scored like Neon and spent 2.7× the reasoning tokens.

```bash
# Quick question
bash "${CLAUDE_SKILL_DIR}/scripts/gemini-ask.sh" --fast "What's the default BLE MTU size on iOS?"

# Deep analysis
bash "${CLAUDE_SKILL_DIR}/scripts/gemini-ask.sh" --deep "Analyze this entire module for architectural issues: $(cat src/ble/)"

# Fast review
bash "${CLAUDE_SKILL_DIR}/scripts/gemini-review.sh" --fast --uncommitted
```

## Structured Output

Use `--structured` to get JSON output for machine-readable results. This is essential for cross-model chaining — when output from Gemini will be compared with or fed to Codex.

```bash
bash "${CLAUDE_SKILL_DIR}/scripts/gemini-ask.sh" --structured "Review this function for bugs: $(cat src/utils.ts)"
```

Output schema: `{ findings[], summary, model }` — each finding has `id`, `severity`, `category`, `file`, `line`, `title`, `detail`, `recommendation`, `confidence`.

## Session Strategy

- Start a fresh session for new questions, isolated tasks, or one-shot consultations.
- Use `--resume latest` when the user says to continue, iterate on, or follow up the most recent Gemini conversation.
- Use `--resume <index>` when the user refers to a specific past session or when multiple ongoing threads make `latest` ambiguous.
- If the continuation target is ambiguous, ask one short clarifying question.

## Review Defaults

- No target specified → `--uncommitted`.
- User refers to a specific commit → `--commit`.
- User refers to branch or PR changes against a base → `--base`.
- If the review target is ambiguous and the wrong target would be misleading, ask one short clarifying question.

## Multi-Agent Routing Guide

Grounded on the bench of 16/12/2026 (`~/llm/ollama-bench`, `dev-bench`, `~/llm/break-bench`; effort high, same regime as Opus 5.5 and GPT-6 Sol on 23/9). Preliminary: one judge so far on the generalist tasks.

| Task Type | Use Gemini? | Why (bench) |
|-----------|-------------|-------------|
| Evolving a module through many requirements without breaking earlier ones | **Yes, Neon** | break-bench 24/24, best measured (Sol 23, Opus 5.5 19). Costs far more reasoning tokens |
| Second, independent implementation of a hard function | **Yes, Neon** | dev-bench 98.3 (Opus 99.7, Sol 99.5): a real alternative to compare against |
| Very large context (whole repo, long logs, big docs) | **Yes** | 1M context |
| Multimodal (screenshots, video, mockups) | **Yes** | native multimodal |
| Grounded search, platform quirks | **Yes** | |
| Code review, triage of findings, bug hunting on a diff | **No** | T1 code review: Neon 60, Carbon 62 vs Opus 78, Sol 75. Neon's first P0 was the known overstated trap. Code panels stay Codex + Kimi (global CLAUDE.md) |
| Judging between two outputs / LLM-judge | **No** | unreliable as judge (Gemini 3.1 kappa 0.629); not re-measured for Gemini 4 |

## Using /gemini inside a Duetto duet

Duetto pairs Claude Code and Codex. Gemini is NOT a member of the duet: either agent may consult it one-shot, for the "Yes" rows above only.

**When.** One agent decides it needs Neon for one of: a long chain of changes to one module, an independent second implementation to compare, reading something too large for its own context, or images. Never to review the other agent's work, to settle a disagreement between the two agents, or to decide anything the human should decide.

**How.**
1. Say it first, in your answer to the other agent: what you are asking Neon and why. The other agent should not ask the same thing in parallel.
2. Call it from the project folder, one-shot, asking for the result inline:
   `bash ~/.claude/skills/gemini/scripts/gemini-ask.sh "<task>. Answer inline with code/diff; do not write files."`
   (Codex: same command from its shell.)
3. Neon does not edit files. The agent that asked applies what it keeps, inside the file ownership agreed on the board.
4. Report back to the other agent with the source marked ("Neon proposes ..."). Neon's output counts as unverified until tests or the gate pass, like any other suggestion.
5. If the pair agrees on a standing rule ("Neon writes the second implementation of X"), put it on the board.

**Quota.** Neon runs on Andrea's Google AI Pro quota, shared by all Gemini 4 models: a 5-hour window, plus a weekly cap. On 16/12 heavy bench use emptied the window in about 50 minutes. A few consultations per duet, not a loop. On `RESOURCE_EXHAUSTED` / "quota reached", do not retry: continue without Neon and tell the other agent.

## Multi-Agent Collaboration

When Claude delegates work to Gemini as part of a broader multi-model workflow:

### One-Shot Consultation
For a focused question where Claude needs Gemini's perspective once:

```bash
bash "${CLAUDE_SKILL_DIR}/scripts/gemini-ask.sh" --plan "<specific question with full context>"
```

Use `--plan` to ensure Gemini only analyzes and does not modify files. Include all necessary context in the prompt — Gemini does not share Claude's conversation history.

### Cross-Model Session Tracking
For tasks involving both Codex and Gemini, use the shared tracker to link sessions:

```bash
# Create a shared thread
bash "${CLAUDE_SKILL_DIR}/scripts/cross-model-tracker.sh" new "auth-redesign"

# Link Gemini session
bash "${CLAUDE_SKILL_DIR}/scripts/cross-model-tracker.sh" link "auth-redesign" gemini "latest"

# Log a turn summary after each model interaction
bash "${CLAUDE_SKILL_DIR}/scripts/cross-model-tracker.sh" log "auth-redesign" gemini "Validated JWT rotation approach, flagged iOS background refresh limits"

# Export context for injection into the next model's prompt
context=$(bash "${CLAUDE_SKILL_DIR}/scripts/cross-model-tracker.sh" export "auth-redesign")
```

### Debate Mode
For thorough analysis with automatic cross-model critique:

```bash
GEMINI_SKILL_DIR="${CLAUDE_SKILL_DIR}" \
bash "${CLAUDE_SKILL_DIR}/scripts/debate.sh" \
  --topic "Should we use WebSockets or SSE for real-time BLE data streaming?" \
  --first gemini \
  --rounds 1 \
  --deep \
  --output-dir /tmp/debate-ble-streaming
```

The debate script automates: Model A responds → Model B critiques → Model A addresses critique. Multiple rounds are supported. After the debate, read all round files and synthesize: consensus points, divergences, unique insights, and corrected errors.

### Providing Context to Gemini
Gemini cannot see Claude's conversation. When delegating, always embed the relevant context directly in the prompt:
- For code analysis: include the file contents or a diff inline.
- For architecture questions: summarize the current design and constraints.
- For follow-ups on a previous Gemini session: use `--resume` so Gemini has its own prior context.

### Interpreting Results
After receiving Gemini's response:
1. Summarize the key findings and attribute them to Gemini.
2. Preserve concrete details: file paths, line references, specific recommendations.
3. If Gemini's analysis conflicts with Claude's own, present both perspectives and let the user decide.
4. If Gemini's output will be forwarded to another model (e.g., Codex), extract the actionable parts cleanly.

## Environment Variables

- `GEMINI_BACKEND`: Backend selection — `auto` (default, prefer agy), `agy` (force Antigravity CLI), or `gemini` (force legacy CLI, needed only for session listing).
- `GEMINI_AGY_MODEL`: Default agy model when no flag is given (default `gemini-4-neon-high`).
- `GEMINI_SKILL_MODEL`: Model override. On agy: an id from `agy models`, or `flash` / `pro` (mapped to Hydrogen High / Neon XHigh). On gemini: CLI aliases `pro`, `flash`, `flash-lite`.
- `GEMINI_SKILL_APPROVAL`: Override the default approval policy.

## Worker Mode (for /coordinate and multi-agent orchestration)

When invoked as a worker by a coordinator skill, use `--worker --scratchpad <dir>`:

```bash
bash "/Users/administrator/.claude/skills/gemini/scripts/gemini-ask.sh" --worker --scratchpad /tmp/robottino-scratchpad/session-123 --deep --plan "Analyze the auth module architecture"
```

Worker mode behavior:
- Output is written to `{scratchpad}/workers/gemini.md` (with frontmatter metadata) and `gemini.json` (raw)
- `--structured` is forced on automatically (JSON findings schema)
- No interactive output — all goes to scratchpad files
- The coordinator reads the scratchpad to synthesize findings across workers

## Notes

- The wrappers live inside this skill, so the skill remains portable and independent from `gemini_mcp`.
- Optional environment variables and detailed wrapper documentation are in [references/gemini-cli.md](references/gemini-cli.md).
- For advanced Gemini CLI features, run `gemini <command>` directly: `gemini extensions list`, `gemini skills list`, `gemini hooks list`.
