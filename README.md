# autonuke

`autonuke` is a report-only pre-review skill based on recurring review patterns from `gonuke`. It is intended to catch actionable issues before a pull request reaches human review.

The project targets the open Agent Skills format and currently supports:

- Codex, invoked as `$autonuke`
- Claude Code, invoked as `/autonuke`

The shared workflow is in `SKILL.md`. Product-specific installation only tells each agent where to discover that same skill.

## Status

This repository is an early MVP. It has not yet completed matched Codex and Claude evaluation. Review runs must remain read-only.

## Prerequisites

- Git
- Codex and/or Claude Code
- A stable local clone of this repository

Keep the clone in a stable location. Moving it later will break the symbolic links below.

## Install

Run the commands from the root of this cloned repository. They intentionally refuse to replace an existing path named `autonuke`; inspect or remove an old installation yourself before retrying.

### Windows with WSL 2 and Ubuntu

Use these instructions when Codex and Claude Code run **inside WSL**, not as native Windows programs.

```bash
test -f SKILL.md || { echo "Run this from the autonuke repository root."; exit 1; }
mkdir -p "$HOME/.agents/skills" "$HOME/.claude/skills"
{ test ! -e "$HOME/.agents/skills/autonuke" && test ! -L "$HOME/.agents/skills/autonuke"; } || { echo "Codex path already exists."; exit 1; }
{ test ! -e "$HOME/.claude/skills/autonuke" && test ! -L "$HOME/.claude/skills/autonuke"; } || { echo "Claude path already exists."; exit 1; }
ln -s "$(pwd)" "$HOME/.agents/skills/autonuke"
ln -s "$(pwd)" "$HOME/.claude/skills/autonuke"
```

Keeping both the checkout and the target repositories in the WSL filesystem (for example, under `/home/<user>/`) generally gives better Git and filesystem behavior than placing them under `/mnt/c/`.

### Ubuntu or another Ubuntu-based Linux distribution

```bash
test -f SKILL.md || { echo "Run this from the autonuke repository root."; exit 1; }
mkdir -p "$HOME/.agents/skills" "$HOME/.claude/skills"
{ test ! -e "$HOME/.agents/skills/autonuke" && test ! -L "$HOME/.agents/skills/autonuke"; } || { echo "Codex path already exists."; exit 1; }
{ test ! -e "$HOME/.claude/skills/autonuke" && test ! -L "$HOME/.claude/skills/autonuke"; } || { echo "Claude path already exists."; exit 1; }
ln -s "$(pwd)" "$HOME/.agents/skills/autonuke"
ln -s "$(pwd)" "$HOME/.claude/skills/autonuke"
```

### macOS

In Terminal:

```bash
test -f SKILL.md || { echo "Run this from the autonuke repository root."; exit 1; }
mkdir -p "$HOME/.agents/skills" "$HOME/.claude/skills"
{ test ! -e "$HOME/.agents/skills/autonuke" && test ! -L "$HOME/.agents/skills/autonuke"; } || { echo "Codex path already exists."; exit 1; }
{ test ! -e "$HOME/.claude/skills/autonuke" && test ! -L "$HOME/.claude/skills/autonuke"; } || { echo "Claude path already exists."; exit 1; }
ln -s "$(pwd)" "$HOME/.agents/skills/autonuke"
ln -s "$(pwd)" "$HOME/.claude/skills/autonuke"
```

Restart an agent if the newly installed skill does not appear immediately.

## Verify installation

```bash
test -f "$HOME/.agents/skills/autonuke/SKILL.md" && echo "Codex skill found"
test -f "$HOME/.claude/skills/autonuke/SKILL.md" && echo "Claude skill found"
```

Then start each agent inside a small Git repository and invoke:

```text
$autonuke review the current branch against main
```

in Codex, or:

```text
/autonuke review the current branch against main
```

in Claude Code.

## Update

Pull changes in the original checkout. Both symbolic links continue to use that checkout:

```bash
git pull --ff-only
```

## Uninstall

First verify that each path is a symbolic link:

```bash
ls -ld "$HOME/.agents/skills/autonuke" "$HOME/.claude/skills/autonuke"
```

If both entries show symbolic-link targets, remove only the links:

```bash
unlink "$HOME/.agents/skills/autonuke"
unlink "$HOME/.claude/skills/autonuke"
```

Removing the links does not remove the Git checkout.

## Repository layout

```text
autonuke/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
├── references/
│   └── advisor-review-guide.md
└── docs/
    └── portability-review.md
```

The advisor guide was initially copied from the autonuke development experiment's `style_guide_opus.md`. It is being migrated through explicit, individually reviewed changes rather than rewritten wholesale.
