---
name: rules
description: Display currently installed Claude Code rules. Use when the user wants to see what rules are active or check their rule configuration.
allowed-tools:
  - Bash
---

# Rules Viewer

Display currently installed Claude Code rules with content previews.

## When Invoked

Show a formatted display of:

1. **Installed Rules** - All rules in `~/.claude/rules/`
2. **Content Preview** - First few lines of each rule for quick reference

## Implementation

Execute this command to gather information:

```bash
# List all installed rules
ls ~/.claude/rules/*.md 2>/dev/null
```

## Display Format

Present the information in a clean, scannable format:

```
📋 Claude Code Rules (~/.claude/rules/)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📄 coding-style.md
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# Coding Style
- Only comment non-obvious business logic
- No emojis in code
...

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📄 performance.md
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# Performance
Model selection strategy...
...
```

## Content Preview

For each rule found, show:
- The filename
- First 3-5 lines of content
- Horizontal rule separator for readability

## Error Handling

If no rules are found:
- Show "No rules installed"
- Explain that rules can be added to `~/.claude/rules/`

## Usage Example

When user invokes `/rules`, execute the bash command to list rules and present each with a content preview.
