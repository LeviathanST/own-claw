# Errors Log

Command failures, exceptions, and unexpected behavior.

---


## [ERR-20260304-001] git_root_confusion

**Logged**: 2026-03-04T16:32:00Z
**Priority**: medium
**Status**: pending
**Area**: config

### Summary
Incorrectly initialized a new Git repo in ~/workspace/ instead of using the existing root repo at ~/.openclaw/.

### Error
```
git init /home/leviathanst/.openclaw/workspace/
```
User corrected: "i removed the .git in workspace, you created it? Dont, we're tracking from the root of .openclaw"

### Context
- Attempted to initialize version control for the project.
- Failed to verify if a parent directory was already a Git repository.

### Suggested Fix
Always run `git rev-parse --show-toplevel` or check parent directories for `.git` before initializing a new repository in a subfolder.

### Metadata
- Reproducible: yes
- Related Files: .gitignore, AGENTS.md
- See Also: LRN-20260304-001

---
