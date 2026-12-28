# DVC Pipeline Migration: Impact on ~/.rc/dvc and dvc-utils

## Problem

The NJDOT crashes project has migrated from individual `.dvc` files to `dvc.yaml` pipeline stages for tracking generated artifacts. This breaks existing DVC helper tools that assume all tracked files have corresponding `.dvc` files.

## What Changed

### Before (`.dvc` file tracking)
```
njdot/data/crashes.parquet      ← Generated file
njdot/data/crashes.parquet.dvc  ← DVC tracking file with MD5 hash
```

**Tool behavior:**
- `git-diff-dvc.sh`: Reads `.dvc` file, extracts MD5, fetches from cache
- `git-textconv-dvc.sh`: Same approach
- `dvc-diff`: Parses `.dvc` files at different commits, compares hashes

### After (`dvc.yaml` pipeline tracking)
```
dvc.yaml                        ← Pipeline definition
dvc.lock                        ← Lockfile with MD5 hashes (replaces .dvc files)
njdot/data/crashes.parquet      ← Generated file (no .dvc file!)
```

**Problem:** Tools look for `crashes.parquet.dvc` but it doesn't exist!

## Root Cause

All tools in `~/.rc/dvc/` and `~/c/dvc-utils/` follow this pattern:

1. Given path `foo/bar.txt`
2. Look for `foo/bar.txt.dvc`
3. Parse YAML to get MD5 hash
4. Use hash to fetch from `.dvc/cache/`

With pipeline tracking, step 2 fails because there's no `.dvc` file.

## Solution: Support Both Formats

Tools need to check both locations for MD5 hashes:

### 1. Try `.dvc` file (legacy format)
```bash
dvc_file="${file}.dvc"
if [ -f "$dvc_file" ]; then
    md5=$(yq -r '.outs[0].md5' "$dvc_file")
fi
```

### 2. Fall back to `dvc.lock` (pipeline format)
```bash
if [ -z "$md5" ] && [ -f "dvc.lock" ]; then
    # Find which stage outputs this file
    stage=$(yq -r ".stages | to_entries[] | select(.value.outs[]?.path == \"$file\") | .key" dvc.lock)
    if [ -n "$stage" ]; then
        # Extract MD5 from that stage's outputs
        md5=$(yq -r ".stages[\"$stage\"].outs[] | select(.path == \"$file\") | .md5" dvc.lock)
    fi
fi
```

### Example: Updated git-textconv-dvc.sh
```bash
#!/bin/bash
# Convert DVC-tracked file to content for git diff

file="$1"

# Try .dvc file first (legacy)
dvc_file="${file}.dvc"
if [ -f "$dvc_file" ]; then
    md5=$(yq -r '.outs[0].md5' "$dvc_file")
else
    # Try dvc.lock (pipeline)
    if [ -f "dvc.lock" ]; then
        # Find stage that outputs this file
        stage=$(yq -r ".stages | to_entries[] | select(.value.outs[]?.path == \"$file\") | .key" dvc.lock)
        if [ -n "$stage" ]; then
            md5=$(yq -r ".stages[\"$stage\"].outs[] | select(.path == \"$file\") | .md5" dvc.lock)
        fi
    fi
fi

if [ -z "$md5" ]; then
    echo "Error: Could not find MD5 for $file in .dvc file or dvc.lock" >&2
    exit 1
fi

# Rest of script unchanged: fetch from cache using MD5
cache_file=".dvc/cache/files/md5/${md5:0:2}/${md5:2}"
if [ -f "$cache_file" ]; then
    cat "$cache_file"
else
    echo "Error: Cache file not found for $file (md5=$md5)" >&2
    exit 1
fi
```

## Files That Need Updates

### ~/.rc/dvc/ scripts
1. **git-diff-dvc.sh** - Used by `git diff` for DVC files
2. **git-textconv-dvc.sh** - Used by `git show` for DVC files
3. **git-show-dvc.sh** (if exists) - Similar pattern

### ~/c/dvc-utils/ package
1. **dvc-diff CLI** - Main entry point
2. **Hash extraction logic** - Core function that reads `.dvc` files
3. **Tests** - Add test cases for `dvc.lock` format

## Testing Strategy

### 1. Create test fixtures
```bash
cd ~/c/dvc-utils/tests/fixtures/

# Legacy format (.dvc file)
mkdir legacy/
echo "md5: abc123" > legacy/test.txt.dvc

# Pipeline format (dvc.lock)
mkdir pipeline/
cat > pipeline/dvc.lock <<EOF
schema: '2.0'
stages:
  generate_test:
    cmd: echo test
    outs:
      - path: test.txt
        md5: abc123
        size: 1024
EOF
```

### 2. Test both formats
```bash
# Should work with .dvc file
dvc-diff legacy/test.txt

# Should work with dvc.lock
cd pipeline/
dvc-diff test.txt
```

### 3. Test git integration
```bash
# Add pipeline-tracked file to .gitattributes
echo "*.parquet diff=dvc" >> .gitattributes

# Verify diff/show work
git diff HEAD^ -- crashes.parquet
git show HEAD:crashes.parquet | head
```

## Implementation Priorities

### Phase 1: Core Functionality (High Priority)
- [x] Update hash extraction to support both formats
- [ ] Update `git-textconv-dvc.sh` (most frequently used)
- [ ] Update `git-diff-dvc.sh`
- [ ] Test with real NJDOT pipeline

### Phase 2: Edge Cases (Medium Priority)
- [ ] Handle missing `dvc.lock` gracefully
- [ ] Handle stages with multiple outputs
- [ ] Support directory outputs (`.dir` files)

### Phase 3: Polish (Low Priority)
- [ ] Add `--format` flag to force `.dvc` or `dvc.lock` lookup
- [ ] Improve error messages
- [ ] Add migration guide to README

## Migration Path for Projects

Projects migrating from `.dvc` files to `dvc.yaml` pipelines should:

1. **Keep old `.dvc` files in git history** (use `git rm`, not `rm -f`)
2. **Create `dvc.lock`** by running `dvc repro` (generates lock file)
3. **Verify hashes match** between old `.dvc` and new `dvc.lock`:
   ```bash
   # Old hash from .dvc file
   old_hash=$(yq -r '.outs[0].md5' file.dvc)

   # New hash from dvc.lock
   new_hash=$(yq -r '.stages.stage_name.outs[] | select(.path == "file") | .md5' dvc.lock)

   # Should be identical
   [ "$old_hash" = "$new_hash" ] && echo "✓ Hashes match"
   ```
4. **Update .gitattributes** (no changes needed - same `diff=dvc` configuration)
5. **Test tools** on a few files before full migration

## References

- [DVC Pipeline Documentation](https://dvc.org/doc/user-guide/pipelines)
- [dvc.lock Format](https://dvc.org/doc/user-guide/project-structure/dvcyaml-files)
- [NJDOT Migration Example](https://github.com/neighbor-ryan/crashes/tree/23)

## Example dvc.lock Structure

```yaml
schema: '2.0'
stages:
  combined_crashes:
    cmd: env -u PYTHONPATH njdot compute pqt -t crashes
    deps:
      - path: njdot/data/2023/NewJersey2023Accidents.pqt
        md5: 6e058a16f38835041df9d14485150f57
        size: 12345
    outs:
      - path: njdot/data/crashes.parquet
        md5: 4d56ec989865608563225eb8f84cef74
        size: 123456789
      - path: njdot/data/crash_pk_mappings.parquet
        md5: abc123def456
        size: 9876543
```

**Key differences from `.dvc` files:**
- Nested under `stages.<stage_name>.outs[]` instead of top-level `outs[]`
- Includes `deps[]` section (not in `.dvc` files)
- Single file contains all pipeline stages (not one file per output)
- Must match stage name to output path (not just filename → .dvc file)

## Helper Function: Extract MD5

```bash
# Function to get MD5 for any DVC-tracked file
get_dvc_md5() {
    local file="$1"
    local md5=""

    # Try .dvc file
    if [ -f "${file}.dvc" ]; then
        md5=$(yq -r '.outs[0].md5' "${file}.dvc" 2>/dev/null)
    fi

    # Try dvc.lock
    if [ -z "$md5" ] && [ -f "dvc.lock" ]; then
        local stage
        stage=$(yq -r ".stages | to_entries[] | select(.value.outs[]?.path == \"$file\") | .key" dvc.lock 2>/dev/null)
        if [ -n "$stage" ]; then
            md5=$(yq -r ".stages[\"$stage\"].outs[] | select(.path == \"$file\") | .md5" dvc.lock 2>/dev/null)
        fi
    fi

    echo "$md5"
}

# Usage
md5=$(get_dvc_md5 "njdot/data/crashes.parquet")
echo "MD5: $md5"
```

## Notes

- Tools should prefer `.dvc` files when both exist (backward compatibility)
- Error messages should suggest which format was expected/found
- Consider caching `dvc.lock` parse results (file can be large with many stages)
- `yq` is required for YAML parsing (or use Python/Ruby/etc.)
