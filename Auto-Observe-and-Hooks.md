# Auto Observe and Hooks

Auto observe is optional. The manual path is always:

```txt
/prompt-sensei observe
```

Claude Code users can enable auto observe with:

```txt
/prompt-sensei setup
```

or from the installed skill directory:

```bash
npm run setup-hooks -- auto-observe user
```

## What Auto Observe Does

Prompt Sensei uses Claude Code hooks to make observe mode quieter and more reliable:

- `SessionStart` asks Claude Code to silently activate Prompt Sensei observe mode.
- `UserPromptSubmit` records hash-only prompt metadata after consent.
- `Stop` records the final Sensei score line after a response, without a visible Bash call.
- `PreCompact` leaves a continuity marker when a session is compacted.

These hooks stay quiet unless auto observe is enabled and observe consent has been granted.

## Codex

Codex does not use Claude Code hooks. Use natural language instead:

```txt
Use prompt-sensei observe mode.
```

## When to Use Manual Observe

Use manual observe if you prefer explicit control, are testing behavior, or are using a host that does not support Claude Code hooks.
