# Privacy and Local Data

Prompt Sensei is local-first. Its local scripts do not send prompt text, scores, reports, or local event data to a service.

## Stored Files

Prompt Sensei stores local data under:

```txt
~/.prompt-sensei/
```

Common files:

- `events.jsonl` stores local observation events.
- `settings.json` stores local settings and scoped consent.
- `config.json` is kept for legacy consent compatibility.
- `reports/` stores optional saved lookback reports.

## Raw Prompts

Raw prompts are not stored.

When redacted prompt previews are enabled, Prompt Sensei stores only redacted previews. Lookback may read selected local history after separate consent, then redacts prompts before analysis.

## Consent

Prompt Sensei asks again when the data access scope expands. Examples include moving from one selected session to all sessions, metadata-only to redacted prompt analysis, or temporary report to saved Markdown report.

## Delete Data

Use:

```txt
/prompt-sensei clear
```

For full local reset, use the advanced clear command documented in the repository docs.
