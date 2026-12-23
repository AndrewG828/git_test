---
name: verify
description: Check a change in this Git practice repo. Use before calling any change done.
---

# Verify

There is nothing to build, run or test: the repo is two text files.

```bash
cat README.md hello_world.txt
git diff main --stat
```

Done when the files read as intended and the diff lists only the files you meant to change.
