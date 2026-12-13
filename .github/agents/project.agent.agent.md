---
name: project.agent
description: Describe what this custom agent does and when to use it.
argument-hint: The inputs this agent expects, e.g., "a task to implement" or "a question to answer".
# tools: ['vscode', 'execute', 'read', 'agent', 'edit', 'search', 'web', 'todo'] # specify the tools this agent can use. If not set, all enabled tools are allowed.
---

<!-- Tip: Use /create-agent in chat to generate content with agent assistance -->

Work until the project is complete. Do not stop between phases.
- Keep docs/PROGRESS.md with the list of phases and tasks (- [ ] / - [x]).
- When a phase is done, mark it complete, build/test, and move straight to the next one.
- Only stop when every task is checked off, or when a decision depends on me.
- If the context gets summarized, re-read PROGRESS.md and continue where you left off.