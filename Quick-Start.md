# Quick Start

Prompt Sensei is installed as a local skill. The normal install path is still the README flow in the main repository.

## Claude Code

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/chengzhongwei/Prompt-sensei.git ~/.claude/skills/prompt-sensei
(cd ~/.claude/skills/prompt-sensei && npm install && npm run build)
```

Start coaching:

```txt
/prompt-sensei observe
```

For guided setup:

```txt
/prompt-sensei setup
```

## Codex

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/chengzhongwei/Prompt-sensei.git ~/.codex/skills/prompt-sensei
(cd ~/.codex/skills/prompt-sensei && npm install && npm run build)
```

Start coaching with natural language:

```txt
Use prompt-sensei observe mode.
```

## First Commands

```txt
/prompt-sensei observe
/prompt-sensei improve "fix this failing test"
/prompt-sensei lookback
/prompt-sensei report
/prompt-sensei settings
```

Prompt Sensei is local-first. It does not store raw prompts, and it does not send local logs to a service.
