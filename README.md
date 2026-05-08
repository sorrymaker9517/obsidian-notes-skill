# Obsidian Notes Skill

A Claude Code skill for managing an Obsidian vault via the built-in Obsidian CLI.

## What It Does

Enables Claude to directly operate on your Obsidian vault — search, create, read, and modify notes; manage frontmatter properties, tags, and tasks; work with daily notes; and navigate links and backlinks.

## Requirements

- Obsidian app installed (macOS)
- The Obsidian CLI at `/Applications/Obsidian.app/Contents/MacOS/obsidian`
- Vault configured in Obsidian's vault list

## Installation

```bash
cp -r obsidian-notes ~/.claude/skills/
```

## Usage

Just ask Claude naturally — the skill triggers automatically:

- "帮我找一下关于机器学习的笔记"
- "今天的日记里加一个待办"
- "给这篇笔记添加标签"
- "搜索包含 transformer 的笔记"
- "创建一篇新笔记"

## Supported Operations

| Category | Commands |
|---|---|
| Read & Explore | `read`, `files`, `folders`, `outline`, `file` |
| Search | `search`, `search:context` |
| Create & Modify | `create`, `append`, `prepend`, `rename`, `move`, `delete` |
| Daily Notes | `daily:read`, `daily:append`, `daily:prepend`, `daily:path` |
| Properties | `properties`, `property:read`, `property:set`, `property:remove` |
| Tags | `tags`, `tag` |
| Tasks | `tasks`, `task` |
| Links | `links`, `backlinks`, `unresolved` |
