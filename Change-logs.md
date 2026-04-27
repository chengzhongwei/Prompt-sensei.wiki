# Prompt Sensei Local Release Changelog Review

This file is a local review note for Chengzhong. It is intentionally not committed.

## v0.1.0 beta

Focus: make the project presentable as an open-source beta.

- Tightened the README so the repo was easier to scan and star.
- Added and refined the Chinese README for sharing on Chinese developer platforms.
- Clarified the positioning around Prompt Sensei as a local-first prompt coach.
- Updated the skill instructions and examples so observe/report behavior matched actual usage.
- Kept privacy expectations prominent: local metadata, no raw prompt storage by default.

Review note:
- This release made the project understandable to first-time readers.
- It was still mostly Claude Code centered and relied heavily on the host agent following the skill instructions.

## v0.2.0

Focus: improve-first adoption release.

- Replaced the public review/score path with `/prompt-sensei improve`.
- Kept the command set small: observe, stop, improve, report, update, clear, help.
- Reworked the README around the first five minutes of use.
- Added copyable before/after examples for common coding-agent prompts.
- Updated docs and examples to emphasize that Prompt Sensei teaches better prompting, not just grading.
- Improved Codex positioning through natural-language invocation examples.
- Added project contributor guidance in `CLAUDE.md` so docs and examples stay in sync.

Review note:
- This release made the product promise clearer: bad prompts are early-stage prompts that can be improved.
- The biggest remaining risk was reliability in non-Claude-Code environments and after multi-step host-agent work.

## v0.3.0

Focus: guided lookback and Codex setup reliability.

- Added `/prompt-sensei lookback` for selected Claude Code and Codex history.
- Added local session discovery for Claude Code and Codex history files.
- Added guided one-question-at-a-time lookback flow:
  - visible session picker
  - analysis format selection
  - prompt-count selection
  - separate consent before reading history
- Added redaction before showing prompt history to the active AI agent.
- Added optional markdown lookback reports under `~/.prompt-sensei/reports/`.
- Updated `/prompt-sensei clear` to remove saved lookback reports.
- Filtered low-signal lookback prompts:
  - slash-command wrappers
  - yes/no confirmations
  - numeric menu selections
  - reply-only test prompts
  - context-resume summaries
- Added skipped-grading guidance:
  - `[[Sensei: skipped grading for low-signal prompt]]`
- Added `npm run init` for direct local initialization.
- Made interactive `npm run observe` print a clear explanation instead of looking silent or broken.
- Clarified Claude Code vs Codex behavior:
  - `/prompt-sensei observe` is a host skill command
  - `observe.js --init` only creates local consent/session records
  - Codex users should ask in natural language, such as `Use prompt-sensei observe mode.`
- Expanded privacy docs for lookback consent, redaction, and saved reports.

Validation performed:
- `npm run build`
- `git diff --check`
- `node dist/scripts/lookback.js --help`
- `npm run observe`
- Fresh Codex install smoke test
- Lookback low-signal filtering smoke test

Review note:
- This release turns lookback into the main next adoption feature.
- It also fixes a real install/setup confusion for Codex and other non-slash-command hosts.
- Before a future v1.0.0, the most important remaining work is automated tests around history parsing, redaction, update/install behavior, and host-specific documentation.

