# AgentDoctor

A local diagnostic tool for AI coding workspaces.

Multiple coding agents using Git worktrees and dev servers can cause port conflicts, missing configuration, orphaned processes, duplicate dependencies and excessive disk usage. AgentDoctor identifies the affected workspace, explains the issue and suggests a safe fix.

## MVP

A read-only CLI for Windows and WSL, starting with Git and Node.js projects.

- Detect worktrees, their disk usage and Git status.
- Find dev servers, port conflicts and potentially orphaned processes.
- Flag missing configuration without exposing secret values.
- Identify uncommitted or unmerged changes before suggesting cleanup.
- Generate a clear report with evidence, confidence and suggested next steps.

Example: `agentdoctor scan`

## Differentiation

A cross-agent troubleshooting tool, not another coding agent, orchestrator or general disk cleaner. The first version will not automatically delete files, stop processes or modify configuration.

## Validation

Interview developers with broken workspaces, test the scanner on real setups, and aim for five repeat users before building a desktop interface.

## Status

Concept stage; implementation has not started.