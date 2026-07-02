# AI Development Policy

AI tools (Claude Code, GitHub Copilot, ChatGPT) may:
- Generate code, tests, and documentation
- Draft PR descriptions, commit messages, and Issue bodies
- Suggest refactors and improvements
- Run analysis workflows (extractors, scorer)
- Decompose Epics into sub-issues and draft task descriptions

AI tools must not:
- Approve or merge Pull Requests
- Access production secrets or credentials
- Deploy to production
- Make decisions that require partner alignment — apply `needs-putte-sync` instead
- Promote development/ artifacts to architecture/ or operations/ without dispatching
  the `aura-drop-graduation-gate` reviewer

Human approval is required at every merge gate.
