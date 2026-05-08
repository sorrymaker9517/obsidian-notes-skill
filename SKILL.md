---
name: obsidian-notes
description: Manage the Obsidian vault "学习" (learning notes). Use this skill whenever the user wants to create/search/read/modify their Obsidian notes, work with daily notes, manage tags/properties/tasks in the vault, or do anything related to their personal knowledge base. Triggers on phrases like "笔记", "日记", "每日笔记", "obsidian", "vault", "知识库", "查找笔记", "新建笔记", "搜索笔记", "daily note", "添加属性", "标签", "待办", "daily", "note", or any request involving markdown notes in their Obsidian vault.
allowed-tools: ["Bash"]
---

# Obsidian Notes Management

Manage the Obsidian vault named **"学习"** at `~/Library/Mobile Documents/iCloud~md~obsidian/Documents/学习`.

## CLI Invocation

The Obsidian CLI is at `/Applications/Obsidian.app/Contents/MacOS/obsidian` and requires a login shell. Always wrap commands like this:

```bash
zsh -l -c 'obsidian vault="学习" <command>'
```

**Golden rule:** always include `vault="学习"` — the CLI defaults to the active vault, which may not be the right one.

## Common Commands

### Reading & Exploring

```bash
# Read a note by name (wikilink style — no path, no extension)
zsh -l -c 'obsidian vault="学习" read file="机器学习"'

# Read by relative path
zsh -l -c 'obsidian vault="学习" read path="机器学习/CNN.md"'

# List folders
zsh -l -c 'obsidian vault="学习" folders'

# List files in a folder
zsh -l -c 'obsidian vault="学习" files folder="Python"'

# List all files
zsh -l -c 'obsidian vault="学习" files'

# Show file info
zsh -l -c 'obsidian vault="学习" file path="机器学习/CNN.md"'

# Show outline (headings) of a note
zsh -l -c 'obsidian vault="学习" outline file="机器学习"'
```

### Searching

```bash
# Search vault for text
zsh -l -c 'obsidian vault="学习" search query="transformer"'

# Search with context lines
zsh -l -c 'obsidian vault="学习" search:context query="反向传播"'

# Search in a specific folder
zsh -l -c 'obsidian vault="学习" search query="python" path="Python"'
```

### Creating & Modifying

```bash
# Create a new note
zsh -l -c 'obsidian vault="学习" create name="新笔记"'

# Create in a folder
zsh -l -c 'obsidian vault="学习" create path="Python/装饰器.md"'

# Create with initial content (use \n for newlines)
zsh -l -c 'obsidian vault="学习" create name="ML笔记" content="# 机器学习笔记\n\n## 概述"'

# Append to a note
zsh -l -c 'obsidian vault="学习" append file="机器学习" content="\n## 新章节\n\n新内容..."'

# Prepend to a note
zsh -l -c 'obsidian vault="学习" prepend file="机器学习" content="# 前言\n\n"'

# Rename a note
zsh -l -c 'obsidian vault="学习" rename file="旧名称" name="新名称"'

# Move a note
zsh -l -c 'obsidian vault="学习" move file="笔记" to="归档/"'

# Delete (trash by default, add permanent for permanent delete)
zsh -l -c 'obsidian vault="学习" delete file="临时笔记"'
```

### Daily Notes

```bash
# Read today's daily note
zsh -l -c 'obsidian vault="学习" daily:read'

# Get daily note path
zsh -l -c 'obsidian vault="学习" daily:path'

# Append to daily note
zsh -l -c 'obsidian vault="学习" daily:append content="- [ ] 新任务"'

# Prepend to daily note
zsh -l -c 'obsidian vault="学习" daily:prepend content="## 今日重点\n\n"'
```

### Properties (Frontmatter)

```bash
# Read a property
zsh -l -c 'obsidian vault="学习" property:read name="tags" file="机器学习"'

# Set a property
zsh -l -c 'obsidian vault="学习" property:set name="status" value="done" file="机器学习"'

# Set a list property
zsh -l -c 'obsidian vault="学习" property:set name="tags" value="python,ml" type=list file="Python笔记"'

# Remove a property
zsh -l -c 'obsidian vault="学习" property:remove name="old-prop" file="机器学习"'

# List all properties in vault or a specific file
zsh -l -c 'obsidian vault="学习" properties file="机器学习"'
```

### Tags

```bash
# List all tags in vault
zsh -l -c 'obsidian vault="学习" tags'

# List tags with counts
zsh -l -c 'obsidian vault="学习" tags counts sort=count'

# Get info about a specific tag
zsh -l -c 'obsidian vault="学习" tag name="python" verbose'

# Show tags for a specific file
zsh -l -c 'obsidian vault="学习" tags file="机器学习"'
```

### Tasks

```bash
# List all incomplete tasks
zsh -l -c 'obsidian vault="学习" tasks todo'

# List tasks in daily note
zsh -l -c 'obsidian vault="学习" tasks daily'

# Toggle a task by line reference
zsh -l -c 'obsidian vault="学习" task toggle path="日记/2026-05-08.md" line=5'

# Show tasks grouped by file
zsh -l -c 'obsidian vault="学习" tasks todo verbose'
```

### Links & Backlinks

```bash
# List outgoing links from a note
zsh -l -c 'obsidian vault="学习" links file="机器学习"'

# List backlinks to a note
zsh -l -c 'obsidian vault="学习" backlinks file="Python"'

# Find unresolved/broken links
zsh -l -c 'obsidian vault="学习" unresolved'
```

### Templates

```bash
# List available templates
zsh -l -c 'obsidian vault="学习" templates'

# Read a template
zsh -l -c 'obsidian vault="学习" template:read name="会议纪要"'
```

### Vault Info

```bash
# Vault statistics
zsh -l -c 'obsidian vault="学习" vault'

# Specific info
zsh -l -c 'obsidian vault="学习" vault info=files'
zsh -l -c 'obsidian vault="学习" vault info=size'
```

### Other Useful Commands

```bash
# Recently opened files
zsh -l -c 'obsidian vault="学习" recents'

# Word count
zsh -l -c 'obsidian vault="学习" wordcount file="机器学习"'

# Random note read
zsh -l -c 'obsidian vault="学习" random:read'

# List deadends (no outgoing links)
zsh -l -c 'obsidian vault="学习" deadends'

# List orphans (no incoming links)
zsh -l -c 'obsidian vault="学习" orphans'
```

## Important Notes

1. **File references**: Use `file=<name>` for wikilink-style lookup (just the note name, no path, no `.md`). Use `path=<path>` for exact paths (e.g., `Python/notes.md`). When unsure, prefer `path=` since it's unambiguous.

2. **Quoting**: Always wrap the entire `obsidian` command in single quotes inside `zsh -l -c`. If a value contains spaces, double-quote it: `name="My Note Title"`.

3. **Newlines in content**: Use `\n` for newlines in `content=` values.

4. **Path handling**: The vault root is `~/Library/Mobile Documents/iCloud~md~obsidian/Documents/学习`. All paths in commands are relative to this root.

5. **Chinese support**: File names, content, and search queries fully support Chinese.

6. **Dry-run safety**: The `read`, `search`, `files`, `folders`, etc. commands are read-only and safe. `delete` without `permanent` sends to trash. Always confirm with the user before destructive operations.

## Workflow Patterns

### User asks "帮我找一下关于XX的笔记"
```bash
zsh -l -c 'obsidian vault="学习" search query="<keyword>"'
```

### User asks "帮我创建一篇新笔记"
Ask for the title and folder, then:
```bash
zsh -l -c 'obsidian vault="学习" create name="<title>" content="<initial content>"'
```

### User asks "今天的日记里添加..."
```bash
zsh -l -c 'obsidian vault="学习" daily:append content="<content>"'
```

### User asks "这篇笔记有哪些标签/属性"
```bash
zsh -l -c 'obsidian vault="学习" properties file="<name>"'
zsh -l -c 'obsidian vault="学习" tags file="<name>"'
```

### User asks "有哪些待办没完成"
```bash
zsh -l -c 'obsidian vault="学习" tasks todo verbose'
```
