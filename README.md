# Rules Viewer

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that displays currently installed rules.

---

## Overview

Claude Code rules in `~/.claude/rules/` provide persistent instructions that guide Claude's behavior across sessions. This skill gives you a quick way to see what rules you have installed and preview their contents.

## Installation

Copy the skill to your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/rules
cp SKILL.md ~/.claude/skills/rules/SKILL.md
```

## Usage

Invoke the skill in Claude Code:

```
/rules
```

## Output Example

```
📋 Claude Code Rules (~/.claude/rules/)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📄 coding-style.md
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# Coding Style
- Only comment non-obvious business logic
- No emojis in code

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📄 performance.md
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# Performance
Model selection strategy...
```

## License

MIT
