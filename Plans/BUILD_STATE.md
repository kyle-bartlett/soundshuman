# Build state: always-on writing guardrails — COMPLETE (2026-08-18)

Plan: `Plans/i-want-to-add-calm-squid.md` (approved, executed, verified).

## Shipped
- Canonical doc: `/Volumes/Bart_26/Dev_Expansion/Obsidian/Atlas/Writing Guardrails.md` (sloplint 0/100; "18 patterns" count corrected per evaluator).
- Cross-links added: Agent Playbook.md:10, Recruiter Email Training:10, Working-preferences.md:53 annotation. open-brain capture stored (supersedes 3/25 recall).
- Plugin `writing-guardrails@skills-dir` at `~/.claude/skills/writing-guardrails/`: hooks.json + inject.cjs (SessionStart raw / UserPromptSubmit one-liner / SubagentStart full directive, JSON envelopes) + guard.cjs (sloplint gate >25 on Write|Edit|NotebookEdit) + directive.md. Scripts are .cjs because ~/.claude/package.json is "type":"module".
- Marker on: `~/.claude/.writing-guardrails-active`. sloptrim retired: `~/.claude/.sloptrim-active` = `off`. skillOverrides `"no-ai-slop": "off"` removed. CLAUDE.md bullet added.
- Git: cwd repo origin → github.com/kyle-bartlett/soundshuman (public, pushed; upstream = aashaexo); marketplace clone repointed + fast-forwarded (e26c6be); known_marketplaces.json source → kyle-bartlett/soundshuman; github.com/kyle-bartlett/writing-guardrails (private, pushed); ~/.claude commit c8bf373 (local, repo has no remote).

## Verification (all satisfied)
- config-state evaluator: 11/11 PASS.
- docs-consistency evaluator: 8/8 PASS (open-brain capture confirmed).
- prose-quality evaluator: NOT SATISFIED → fixed ("20"→"18" patterns; "Do not"→"Don't" in directive) → re-verified SATISFIED, 27/27.
- hook-wiring: 14/14 direct-invoke suite + 3/3 post-edit spot checks (raw SessionStart; exact-name envelopes; guard warns 72/100 on sloppy fixture, silent on clean/malformed/non-prose).
- conflicts: sloptrim's 4 hooks verified silent at mode off; zero em dashes in reachable wrapper texts; single precedence ladder.

## Rollback
`rm ~/.claude/.writing-guardrails-active`; `echo full > ~/.claude/.sloptrim-active`; re-add `"no-ai-slop": "off"` to skillOverrides.

## Notes
- New hooks activate at next session start (or /reload-plugins). Current session still shows old sloptrim context; that stops next session.
- claude.ai web + standalone Chrome extension need the paste block in claude.ai Settings > Profile preferences (delivered in final report).
