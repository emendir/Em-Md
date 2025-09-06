# Change Links Tool

The **Change Links Tool** is part of the Em-Md toolbox.  
It rewrites links and embedded media references in Markdown files to ensure that they are consistent across a project.

## Overview

Markdown projects often contain a mixture of relative paths (`../images/foo.png`) and absolute paths (`/images/foo.png`).  
This tool normalizes those paths according to the chosen mode:

- `to-absolute`  
  Converts **relative paths** into **absolute paths**, relative to the project root.
- `to-relative`  
  Converts **absolute paths** (that point to existing files within the project) into **relative paths**, relative to the file’s directory.

## Supported Syntax

The tool recognizes and rewrites paths in:

- Inline links: `[title](path/to/file.md)`
- Inline images: `![alt text](assets/image.png)`
- Reference-style links:  
```markdown
  [label]: assets/image.png "optional title"
```

* HTML embeds: `<a href>`, `<img src>`, `<video src>`, `<audio src>`, `<source src>`

Paths inside fenced code blocks and inline code spans are **not** rewritten.

## Usage

The CLI command is installed as:

```bash
em-md-change-links [OPTIONS]
```

### Common Options

* `--root PATH`
  Project root directory (all absolute paths are resolved relative to this root).

* `--glob PATTERN`
  File glob to match Markdown files (default: `**/*.md`).
  Can be repeated.

* `--ignore PATTERN`
  Glob pattern(s) to exclude from processing.

* `--mode {to-absolute,to-relative}`
  Direction of path rewriting. Default: `to-absolute`.

* `--write`
  Apply changes to files in place. Without this flag, the tool only reports changes.

* `--backup`
  Create `.bak` backup files when rewriting in place.

* `--print-changes`
  Print a unified diff showing the changes.

* `--url-base URL`
  When used with `to-absolute`, prefix absolute paths with a URL base instead of `/`.

* `--file-urls`
  When used with `to-absolute`, output `file:///…` URLs instead of `/root/paths`.

### Examples

Convert all relative links to absolute, preview only:

```bash
em-md-change-links --root . --glob "docs/**/*.md" --mode to-absolute --print-changes
```

Rewrite in place, keeping backups:

```bash
em-md-change-links --root . --glob "**/*.md" --mode to-absolute --write --backup
```

Convert absolute links back to relative (in-place, no backups):

```bash
em-md-change-links --root . --glob "**/*.md" --mode to-relative --write
```

## Notes

* Only paths that exist inside the project root are converted in `to-relative` mode.
* Links outside the project root, external URLs, and anchors (`#fragment`) are left untouched.
* Code blocks and inline code are skipped to avoid unintended rewrites.

