# G4B3R Agent Workflows

Public collection of the agent profiles and operating instructions used by the G4B3R engineering workflow.

## Contents

- `.github/agents/`: agent profiles (Manager, Reviewer, Implementer, Renderer, and module specialists).
- `COPILOT-MANAGER.md`: orchestration, autonomous task flow, validation and integration policy.
- `COPILOT-REVIEW.md`: independent technical review policy.
- `COPILOT-RENDERER.md`: Renderer specialist role and handoff rules.
- `AGENTS.md`: repository agent context routing and module boundaries from the G4B3R Renderer project.
- `.github/copilot-instructions.md`: repository-wide instructions for GitHub Copilot.
- `docs/CONTRIBUTING_AGENTS.md`: contribution workflow for agents.
- `docs/WORKSPACE_CLEANUP.md`: safe automatic lifecycle cleanup for Manager-owned worktrees, builds and temporary artifacts.

## Operating model

After the user defines the goal, the agents coordinate implementation, review, validation and integration among themselves. The Manager assigns and orchestrates work; Implementers deliver changes; the independent Reviewer owns the technical approval. Agents do not ask the user for routine confirmations or per-command approvals.

Autonomy does not override repository permissions, security controls, branch protection, ownership boundaries or the requirement for genuinely independent GitHub review identities. When an external constraint prevents an operation, agents report the blocker to the Manager and continue independent work without simulating success or bypassing controls.

## Source snapshot

Exported from [g4b3r-3d-dev/g4b3r-renderer] (https://github.com/g4b3r-3d-dev/g4b3r-renderer) branch `copilot-manager/no-extra-user-approval-per-stack-20261213`, source commit `59a74ff3e6cf2f48b2196dea86d7de1f3df2fd7f`.

This repository contains agent/workflow documentation only. It does not contain the renderer source code, tests, assets, build outputs or credentials.

Some module profiles and `AGENTS.md` contain G4B3R Renderer-specific paths and routing rules; they are not automatically portable to unrelated repositories. Review ownership/path allowlists before adopting them elsewhere.
