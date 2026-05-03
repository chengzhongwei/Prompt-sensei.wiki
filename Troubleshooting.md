# Troubleshooting

## Sensei Feedback Does Not Appear

Check whether observe mode is active:

```txt
/prompt-sensei settings
```

Then restart observe mode:

```txt
/prompt-sensei observe
```

For Claude Code auto-start, start a fresh session after enabling hooks. Existing sessions may not receive new `SessionStart` context.

## Auto Observe Is Noisy

Auto observe should be silent at startup. If the assistant announces setup, checks settings visibly, or runs setup scripts before answering, update to the latest main branch and rebuild:

```bash
cd ~/.claude/skills/prompt-sensei
git pull
npm install
npm run build
```

## Report Has Fewer Prompts Than Expected

Prompt Sensei skips only truly low-signal inputs, such as one-word acknowledgements, numeric menu choices, slash-command-only wrappers, explicit just-reply tests, and context-resume summaries.

Short factual questions should still be scored.

## Local Logs

The main local log is:

```txt
~/.prompt-sensei/events.jsonl
```

Reports are generated from local events. Saved lookback reports, when enabled, live under:

```txt
~/.prompt-sensei/reports/
```

## Reset Local Data

```txt
/prompt-sensei clear
```

Use the advanced clear options only when you intentionally want to reset consent and settings too.
