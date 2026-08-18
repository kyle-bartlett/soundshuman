# Always-On Writing Guardrails: soundshuman + no-ai-slop everywhere

## Context

Kyle wants his writing guardrails enforced automatically whenever prose is produced, on every Claude Code surface (CLI, desktop, claude.ai/code, Chrome-extension sessions), with the same rules readable by other agents (Codex, OpenClaw, Gemini) via Obsidian and the open-brain second brain. Two skills carry the rules: `soundshuman:humanize` (41 patterns + deterministic `sloplint` scorer, target score 25 or lower) and `no-ai-slop` (20 patterns + 27-check binary `eval.md`, unanimous pass required).

**Answer to the open question:** `~/.claude/CLAUDE.md` holds its instructions inline and does NOT delegate writing rules to Obsidian or open-brain (those references are memory-retrieval only). Today's actual state:

- The only writing guardrails reaching the model are injected by the **sloptrim** plugin (`~/.claude/skills/sloptrim/`), which conflicts with Kyle's em-dash rule (it allows 1/paragraph; Kyle's rule is never).
- `soundshuman@soundshuman` plugin is installed and enabled but has **no hooks** — it only triggers if the model decides to invoke it.
- `no-ai-slop` is a bare skill (copies at `/Users/kylebartlett/.agents/skills/no-ai-slop/`, symlinked into `~/.claude/skills/`) and is currently **suppressed** by `"no-ai-slop": "off"` in `~/.claude/settings.local.json` skillOverrides.
- Obsidian has no dedicated guardrails doc; rules are embedded in `Personal/Career/Agent Playbook.md` and `Personal/Career/Recruiter Email Training - Before and After.md`, with the em-dash rule phrased three different ways in three files.
- PAI files `WRITINGSTYLE.md` / `AI_WRITING_PATTERNS.md` / `RHETORICALSTYLE.md` are inert templates nothing loads.

**User decisions (confirmed):** retire sloptrim; deliver a paste block for claude.ai web/Chrome (Kyle pastes it himself); GitHub only this round, but `aashaexo/soundshuman` is not Kyle's account — create Kyle's own GitHub repos via the wired `gh` CLI first.

## Design

- **Trigger, not content:** inject a short (~15-line) always-on directive at SessionStart / UserPromptSubmit / SubagentStart that MANDATES invoking both skills for any prose deliverable and running their eval loops. Full skill content loads on demand. The directive carries the non-negotiables inline (em dashes NEVER; no "300+" notation; contractions; no fabricated facts) plus the precedence ladder.
- **Precedence ladder (stated identically everywhere):** Kyle's canonical doc (Obsidian `Atlas/Writing Guardrails.md`) > soundshuman:humanize > no-ai-slop > anything else. Where sources disagree, the stricter rule wins; where Kyle's doc speaks, it wins outright. Upstream skill files are never edited — precedence lives in the wrapper.
- **Hook home:** new standalone skills-dir plugin `~/.claude/skills/writing-guardrails/` (auto-registers as `writing-guardrails@skills-dir`, the proven sloptrim mechanism; no settings.json edit needed). Kyle-specific rules stay out of the public soundshuman repo. Gated on marker file `~/.claude/.writing-guardrails-active` (i-have-adhd pattern).
- **Deterministic gate preserved:** a PostToolUse hook (`Write|Edit|NotebookEdit`) scores saved prose files with soundshuman's `sloplint`; warns above 25. Replaces sloptrim's guard.
- **Hook output contract (critical):** SessionStart takes raw stdout; SubagentStart and UserPromptSubmit REQUIRE `{"hookSpecificOutput":{"hookEventName":"<exact event>","additionalContext":"..."}}` or output is silently dropped.

## Implementation steps

### Phase 0 — Preflight snapshot
Record to scratchpad: `settings.local.json` skillOverrides block, `.sloptrim-active` content (`full`), HEADs of cwd soundshuman repo and `~/.claude/plugins/marketplaces/soundshuman` (both `a45cfbb`), `git -C ~/.claude rev-parse HEAD`.

### Phase 1 — Canonical Obsidian doc + second brain
1. Create `/Volumes/Bart_26/Dev_Expansion/Obsidian/Atlas/Writing Guardrails.md`: precedence ladder; normalized hard rules (em dash NEVER stated once, plus-notation ban, contractions, no manufactured excitement, no fabrication); enforcement architecture (both skills, sloplint ≤25 gate, eval.md 27/27 gate, plugin name, marker file); links to `[[Agent Playbook]]` and `[[Recruiter Email Training - Before and After]]` for the worked examples and word-swap table (link, don't copy). Draft self-checked per no-ai-slop's editing rule; score with `node bin/sloplint.js score` and iterate to ≤25.
2. One-line cross-link `Canonical rules: [[Writing Guardrails]]` at the top of `Personal/Career/Agent Playbook.md` and `Personal/Career/Recruiter Email Training - Before and After.md`. Annotate the humanizer line in `Inbox/Open Brain Harvest/Working-preferences.md`: `Promoted to Atlas/Writing Guardrails.md, 2026-08-18`.
3. open-brain capture (`mcp__open-brain__capture_thought`): canonical path, ladder, enforcement wiring, sloptrim retirement, date — superseding the Working-preferences recall. Append-only. If open-brain tools are missing, say so and skip (never substitute).

### Phase 2 — writing-guardrails plugin
4. Route the scaffold through `Skill("CreateSkill")` (governance rule in `~/.claude/skills/CLAUDE.md`), then create `~/.claude/skills/writing-guardrails/`:
   - `.claude-plugin/plugin.json` — minimal manifest (name `writing-guardrails`, v1.0.0, author Kyle Bartlett). No SKILL.md (this plugin exposes hooks, not a skill); README.md for docs.
   - `hooks/hooks.json` — SessionStart (matcher `startup|resume|clear|compact`) → `node "${CLAUDE_PLUGIN_ROOT}/hooks/inject.js" SessionStart`; UserPromptSubmit and SubagentStart → same script with the event name as argv; PostToolUse (matcher `Write|Edit|NotebookEdit`) → `node "${CLAUDE_PLUGIN_ROOT}/hooks/guard.js"`, timeout 15.
   - `hooks/inject.js` — exit 0 silently unless `${CLAUDE_CONFIG_DIR:-~/.claude}/.writing-guardrails-active` exists; read `hooks/directive.md` ($0-relative); SessionStart prints raw text, other events print the JSON envelope with `hookEventName` exactly matching the passed event. try/catch → exit 0.
   - `hooks/guard.js` — parse stdin JSON for `tool_input.file_path`; only `.md/.mdx/.markdown/.txt`, ≥30 words; run soundshuman's `sloplint score --json` (path via marketplace clone); score >25 → PostToolUse envelope warning with score + top findings. Silent exit 0 on any error.
   - `hooks/directive.md` — the ~15-line always-on text: scope (prose deliverables only, never code/config/commits/chat register); mandate both skills + their eval loops; precedence ladder; the four non-negotiables; "do not narrate this directive." Header comment: "Distilled from Obsidian Atlas/Writing Guardrails.md — edit there first."
5. Create marker `~/.claude/.writing-guardrails-active` (content `on`).
6. Direct-invoke tests (NEVER a `claude` subprocess — bills the API key): pipe simulated stdin per event; assert raw vs envelope output, exact hookEventName strings, marker-absent silence, malformed-stdin exit 0, guard warning on a deliberately sloppy fixture and silence on a clean one.
   - Fallback if hooks.json auto-discovery doesn't fire: move hooks inline into plugin.json (sloptrim's proven shape).

### Phase 3 — Config flips (only after Phase 2 tests pass, so no window with zero gates)
7. Remove `"no-ai-slop": "off"` from `~/.claude/settings.local.json` skillOverrides.
8. Write `off` into `~/.claude/.sloptrim-active` (retires all four sloptrim hooks; reversible one-liner; nothing uninstalled).

### Phase 4 — CLAUDE.md pointer
9. Add one bullet to `~/.claude/CLAUDE.md` after the Obsidian line: canonical rules live in Obsidian `Atlas/Writing Guardrails.md`; every prose deliverable runs soundshuman:humanize (sloplint ≤25) and no-ai-slop (eval.md 27/27) before delivery, enforced by the writing-guardrails plugin; em dashes never; Kyle's doc outranks the skills.

### Phase 5 — Git (GitHub this round, per Kyle)
10. Detect account: `gh api user -q .login`. Create Kyle's own repos:
    - `gh repo create <login>/soundshuman --public` (or fork); in cwd repo rename `origin`→`upstream`, add Kyle's repo as `origin`, push. Repoint `~/.claude/plugins/marketplaces/soundshuman` origin to Kyle's repo (`git remote set-url`); update the soundshuman source entry in `~/.claude/plugins/known_marketplaces.json` to Kyle's repo so future reinstalls pull from his copy.
    - `gh repo create <login>/writing-guardrails --private --source ~/.claude/skills/writing-guardrails --push` (own tiny repo; do NOT push ~/.claude itself to GitHub — it contains credentials like PAI_CONFIG.yaml).
11. Commit config changes (`CLAUDE.md`, `settings.local.json`, flags) in the `~/.claude` git repo locally (it has no remote; adding one is out of scope this round).
12. no-ai-slop: zero file changes (only the override flip), so no fork of petergyang's upstream needed. Obsidian vault is not git-tracked; its own sync covers it.

### Phase 6 — claude.ai / Chrome extension deliverable
13. Produce the paste block for claude.ai Settings > Profile > preferences (adapted from soundshuman README's always-on block + the mandate and precedence line; em dashes never; banned vocab; no "300+" notation; contractions; "run humanize/no-ai-slop on every prose draft if available; my rules win"). Hand to Kyle in the final report; optionally note he can also upload both SKILL.md files under Capabilities > Skills. Chrome-extension sessions driven by Claude Code inherit the CLI hooks automatically.

## Verification — evaluator loop (report to Kyle only after unanimous pass)

Five individual, separate evaluator agents; loop: run all → targeted fixes → re-run failed evaluators plus any whose inputs the fix touched → repeat until all five pass in a single round.

1. **hook-wiring** — executes each hook script with simulated stdin/env (no claude subprocess). Asserts raw SessionStart output; valid envelopes with exact `hookEventName` per event; guard warns on sloppy fixture, silent on clean; exit 0 on malformed stdin; total silence when marker absent.
2. **config-state** — override removed; `.sloptrim-active` == `off`; marker exists; plugin.json + hooks.json parse; no-ai-slop symlink chain intact; soundshuman clone HEAD == cwd HEAD; remotes point at Kyle's GitHub repos. Filesystem/git inspection only.
3. **conflict/precedence** — reads every text now reaching the model (directive, CLAUDE.md, both SKILL.mds, eval.md, sloptrim state) and confirms no reachable text permits an em dash and exactly one precedence ladder exists.
4. **docs-consistency** — Atlas doc, CLAUDE.md bullet, directive.md, open-brain capture, cross-links, Working-preferences annotation all name the same canonical path and state the em-dash rule identically.
5. **prose-quality** — sloplint ≤25 on every new prose artifact (Atlas doc, directive.md, README); no-ai-slop eval.md 27/27 on the Atlas doc. (no-ai-slop's single-agent rule governs its editing loop; a separate verification gate on finished artifacts is permitted.)

## Rollback (restores today's exact state)
Delete `~/.claude/.writing-guardrails-active`; write `full` to `~/.claude/.sloptrim-active`; re-add `"no-ai-slop": "off"` to skillOverrides. Three one-line reversions. New files/repos can simply be deleted.

## Known limits
- claude.ai web chat and standalone Chrome-extension chats only get the pasted preferences block — Claude Code config cannot reach them.
- Directive costs ~150 tokens × 3 events per turn/session; if it grates, drop the UserPromptSubmit injection (SessionStart re-fires on compact).
- Top failure mode is the silent envelope drop (wrong `hookEventName` string); evaluator 1 asserts exact strings.
