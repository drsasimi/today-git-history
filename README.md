# today-git-history

[한국어](./README.ko.md)

`today-git-history` is a small CLI tool that scans multiple Git repositories under a root directory and summarizes what you did today.

It can report three signals for each active repository:

- commits authored today
- files touched today in the current worktree, only when `--show-touched-files` is provided
- current uncommitted changes, only when `--show-uncommitted` is provided

## Requirements

- macOS or another environment with Bash and Git
- local Git repositories under a shared root directory

The current implementation uses `stat -f`, which is the macOS flavor.

## Usage

```bash
./bin/today-git-history /path/to/your/repos
```

By default, the command shows only commits authored today.

You can also override the date or author identity:

```bash
./bin/today-git-history /path/to/your/repos \
  --date 2026-04-08 \
  --author-email you@example.com \
  --author-name "Your Name"
```

To skip a repository or a whole directory subtree, add `--exclude`. You can repeat it more than once.

```bash
./bin/today-git-history /path/to/your/repos \
  --exclude /path/to/your/repos/work-journal \
  --exclude /path/to/your/repos/archive
```

To include the full list of current uncommitted changes, add `--show-uncommitted`.

```bash
./bin/today-git-history /path/to/your/repos --show-uncommitted
```

To include files touched today in the current worktree, add `--show-touched-files`.

```bash
./bin/today-git-history /path/to/your/repos --show-touched-files
```

## Output

The command prints a Markdown-friendly report like this:

```text
# Git Activity Summary for 2026-04-08
## example-repo [feature/example]
Today commits
- 1234abc Example commit
```

## Notes

- commit detection prefers repo-level `user.email`, then global `user.email`
- excluded paths match either an exact repository path or any repository under that directory
- touched files are based on current uncommitted file mtimes for the selected date
- touched files are hidden by default and shown only with `--show-touched-files`
- the full uncommitted change list is hidden by default and shown only with `--show-uncommitted`
- repositories with no visible activity are omitted from the report
