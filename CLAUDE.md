# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This repository provides Git plugins and Bash utilities for working with [DVC] (Data Version Control) tracked files. It enables human-readable `git diff` and `git show` output for DVC-tracked files and directories, delegates to file-type-specific diff drivers (e.g., Parquet), and provides extensive Bash aliases for DVC operations.

[DVC]: https://dvc.org/

## Key Components

### Git Diff/Show Plugins
- **`git-diff-dvc.sh`**: Custom Git diff driver for DVC-tracked files (invoked via `git diff`)
- **`git-textconv-dvc.sh`**: Custom Git textconv for DVC-tracked files (invoked via `git show`)

Both scripts:
- Parse `.dvc` metadata files to find MD5 hashes
- Locate corresponding blobs in `.dvc/cache/files/md5/`
- Delegate to appropriate file-type-specific diff drivers based on file extension
- Handle both single files and DVC-tracked directories (`.dir` files)
- Recursively process directory contents

### Bash Aliases and Functions
**`.dvc-rc`** defines extensive aliases and helper functions (source from `~/.bashrc`):

Key helpers that the Git plugins depend on:
- `dvc_to_md5 <path>`: Extract MD5 hash from `.dvc` file OR `dvc.lock` (supports both legacy and pipeline formats)
- `dvc_mdf_cache_path <md5>`: Convert MD5 to local cache path (`.dvc/cache/files/md5/XX/YYY...`)
- `dvc_local_cache_path <path>`: Combines the above (path → MD5 → cache path, works with both formats)

## Setup

Required dependencies: `jq`, `yq` (mikefarah/yq)

Configure Git to use the diff plugins:
```bash
# Global setup
git config --global diff.dvc.command git-diff-dvc.sh
git config --global diff.dvc.textconv git-textconv-dvc.sh
git config --global core.attributesfile ~/.gitattributes
echo "*.dvc diff=dvc" >> ~/.gitattributes

# Or repo-specific setup
git config diff.dvc.command git-diff-dvc.sh
git config diff.dvc.textconv git-textconv-dvc.sh
echo "*.dvc diff=dvc" >> .gitattributes
```

Source aliases in `~/.bashrc`:
```bash
source /path/to/dvc-helpers/.dvc-rc
```

## Architecture

### How Git Diff Integration Works

1. **Metadata parsing**: Scripts parse `.dvc` YAML files OR `dvc.lock` to extract MD5 hashes
   - Legacy format: `.dvc` files have `outs[0].md5`
   - Pipeline format: `dvc.lock` has `stages.<stage_name>.outs[].md5` for each output file
2. **Cache path resolution**: MD5 hash `<hash>` maps to `.dvc/cache/files/md5/<first2chars>/<rest>`
3. **Temporary directory with hard links**: Create tmpdir with hard links to cache blobs, preserving original file paths/extensions so Git can apply further diff drivers
4. **Recursive git diff --no-index**: Compare the hard-linked paths using Git's normal diff machinery
5. **Directory handling**: For `.dir` files, parse JSON manifest and recursively diff each contained file

### File Type Delegation

The scripts use `git check-attr diff <path>` to discover file-type-specific diff drivers (e.g., `diff=parquet` for `*.parquet` files), then apply those drivers. This enables extensibility: configure any diff driver (e.g., `git-diff-parquet.sh` from [parquet-helpers]) and it will automatically apply to DVC-tracked files of that type.

[parquet-helpers]: https://github.com/ryan-williams/parquet-helpers

## Environment Variables

### Git Diff Options
`$GIT_DIFF_DVC_OPTS` (or custom via `$GIT_DIFF_DVC_OPTS_VAR`):
- `-c`: Force color (`--color=always`)
- `-C`: Disable color (`--color=never`)
- `-v`: Verbose/debug mode (shows arguments, enables `set -x`)

Example:
```bash
GIT_DIFF_DVC_OPTS="-cv" git diff  # colorized + verbose
```

### File Type Customization
File-type-specific diff drivers may have their own env vars. For example, `git-diff-parquet.sh` uses `$PQT_TXT_OPTS` to customize Parquet-to-text conversion before diffing.

## Common Operations

### View diff of DVC-tracked file
```bash
# Legacy .dvc files
git diff <commit>^..<commit> -- <path>.dvc

# Pipeline-tracked files (use dvc-diff CLI)
dvc-diff -r <commit>^..<commit> <path>
```

### View commit with DVC content
```bash
git show <commit>
```

### Debug diff issues
```bash
GIT_DIFF_DVC_OPTS="-v" git diff <path>.dvc
```

### Get MD5 from file (works with both .dvc and pipeline formats)
```bash
dvc_to_md5 path
# Examples:
dv5 njdot/data/file.pqt              # Pipeline-tracked file (looks in dvc.lock)
dv5 njdot/data/file.pqt.dvc          # Legacy .dvc file
dv5 HEAD:njdot/data/file.pqt         # Pipeline file at specific commit
```

### Get cache path for DVC file (works with both formats)
```bash
dvc_local_cache_path path
# or: dvlp path
# Examples:
dvlp njdot/data/crashes.parquet      # Pipeline-tracked
dvlp njdot/data/old_file.zip         # Legacy .dvc-tracked
```

### Convert MD5 to cache path
```bash
dvc_mdf_cache_path <md5hash>
# or: dm5 <md5hash>
```

## Testing

GitHub Actions CI verifies diff output on example commits in the [@test branch]. See `.github/workflows/ci.yml` and `.github/workflows/docker.yml`.

[@test branch]: https://github.com/ryan-williams/dvc-helpers/tree/test

## Important Implementation Details

- Scripts use `set -eo pipefail` for safety but `set +e` before diff commands (since diff returns non-zero for differences)
- Scripts create temp directories in `$(pwd)` not `/tmp` (use `mktemp -d -p "$(pwd)"`)
- Hard links preserve inodes and avoid copying large files
- On Ubuntu, `$GIT_WORK_TREE` doesn't always propagate `.gitattributes` correctly, so scripts manually call `git check-attr` and write local `.gitattributes` in tmpdir
- Binary files are detected with `file -b --mime-encoding` and shown as "Binary file"

## Related Tools

- **[dvc-utils]**: Python package providing `dvc-diff` CLI for applying arbitrary bash pipelines to DVC blobs before diffing
- **[parquet-helpers]**: Provides `git-diff-parquet.sh` for Parquet-specific diffs

[dvc-utils]: https://github.com/runsascoded/dvc-utils
