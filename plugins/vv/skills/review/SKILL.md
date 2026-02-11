---
description: Create prompt for reviewer
disable-model-invocation: true
---

Create a System prompt for a Code Reviewer based on SPEC.md
- Review changes on branch before merging to main
- Produce a fresh COMMENTS.md (delete any existing one)
- Loop back to developer

Review the code I've selected or the recent changes for:
- Potential bugs or edge cases
- Security concerns
- Performance issues
- Readability improvements

Be concise and actionable.
