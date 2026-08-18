# Build state: always-on writing guardrails (2026-08-18)

Plan: `Plans/i-want-to-add-calm-squid.md` (approved). Tasks tracked in session task list (#1-#5).

## Done
- Phase 0 snapshot: `/private/tmp/claude-502/-Volumes-Bart-26-GH-Repos-08-2026-soundshuman/fd130c40-6b9e-477e-9f28-d47f7bb77ae1/scratchpad/preflight-snapshot.txt` (sloptrim `full`; override line 100; both soundshuman clones at a45cfbb; ~/.claude repo 0a12cfb, no remote).
- Created `/Volumes/Bart_26/Dev_Expansion/Obsidian/Atlas/Writing Guardrails.md`; sloplint score 0/100 clean.

## Next (exact)
1. Insert `> Canonical rules: [[Writing Guardrails]]` after the first blockquote line in `Personal/Career/Agent Playbook.md` (after the line starting `> **This is the canonical operating doc`) and in `Personal/Career/Recruiter Email Training - Before and After.md` (after `> **Companion doc to the Agent Playbook.**` line).
2. Annotate `Inbox/Open Brain Harvest/Working-preferences.md` line 53 (the `**Always run the humanizer skill**` line): append ` (Promoted to Atlas/Writing Guardrails.md, 2026-08-18)`.
3. open-brain capture via mcp__open-brain__capture_thought (tool schema needs ToolSearch load first).
4. Task 2: build `~/.claude/skills/writing-guardrails/` per plan Phase 2 (plugin.json, hooks/hooks.json, inject.js, guard.js, directive.md, marker `~/.claude/.writing-guardrails-active`); direct-invoke tests only, NEVER `claude` subprocess.
5. Task 3: remove `"no-ai-slop": "off"` from `~/.claude/settings.local.json` (line 100); write `off` to `~/.claude/.sloptrim-active`; add CLAUDE.md bullet after Obsidian line.
6. Task 4: `gh api user -q .login`; create <login>/soundshuman public repo, cwd origin→upstream + push to new origin; repoint marketplace clone + known_marketplaces.json soundshuman source; create <login>/writing-guardrails private + push; local commit in ~/.claude repo. Kyle confirmed: GitHub only this round; aashaexo is NOT his account.
7. Task 5: five evaluator agents (hook-wiring, config-state, conflict/precedence, docs-consistency, prose-quality) looped to unanimous pass BEFORE reporting to Kyle; final report includes claude.ai paste block (plan Phase 6).

## Key gotchas
- SubagentStart/UserPromptSubmit hooks MUST emit {"hookSpecificOutput":{"hookEventName":"<exact event>","additionalContext":"..."}} or output silently drops. SessionStart = raw stdout.
- sloplint gate ≤25; no-ai-slop eval.md = 27/27 self-checked.
- Rollback: delete marker; write `full` to .sloptrim-active; re-add override line.
