# BORN Skills

A collection of AI agent skills for Claude Code and Codex.

## Available skills

| Skill | Purpose |
| --- | --- |
| [BORN Smart Workflow](skills/born-smart-workflow/SKILL.md) | Scope tasks, load only relevant context, minimize unnecessary changes, verify results and preserve durable project knowledge. |

## Installation

Clone the repository:

```bash
git clone https://github.com/BornWeb3/born-skills.git
cd born-skills
```

For Claude Code:

```bash
mkdir -p ~/.claude/skills/born-smart-workflow
cp skills/born-smart-workflow/SKILL.md ~/.claude/skills/born-smart-workflow/SKILL.md
```

For Codex:

```bash
mkdir -p ~/.agents/skills/born-smart-workflow
cp skills/born-smart-workflow/SKILL.md ~/.agents/skills/born-smart-workflow/SKILL.md
```

Start a new session and ask the agent to use `born-smart-workflow` for your task.

## About

The skill is written in Ukrainian and uses the SKILL.md format. It is designed to reduce unnecessary work and context consumption without skipping necessary correctness, security or quality checks. Actual token savings depend on the task and have not yet been benchmarked.

No project-specific credentials or private project context are included.
