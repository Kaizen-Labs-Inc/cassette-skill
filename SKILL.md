---
name: cassette-skill
description: Manage Cassette instances, containers, backups, schedules, SSH keys, metrics, and logs with the cassette CLI. Use when a user wants to inspect or operate Cassette infrastructure from an agent, terminal, or automation workflow, especially for tasks like listing instances, checking auth, reading logs, viewing metrics, creating backups, restarting or resizing a box, or troubleshooting container state.
---

# Cassette Skill

Use the `cassette` CLI as the execution layer for Cassette operations.

Prefer this skill when the user wants to work with Cassette infrastructure rather than local files. Treat the CLI as the source of truth and avoid reaching into Rails internals or guessing state.

## Quick Start

1. Confirm the CLI is installed:

   ```bash
   cassette help
   ```

2. Confirm auth:

   ```bash
   cassette auth whoami
   ```

3. If auth is missing, tell the user to create an API key in Cassette and run:

   ```bash
   cassette auth login --token YOUR_API_TOKEN
   ```

4. For local development against a non-production Cassette instance, override the base URL:

   ```bash
   cassette auth login --token YOUR_API_TOKEN --base-url http://127.0.0.1:3000
   ```

Read [references/auth.md](references/auth.md) when the task is blocked on auth or base URL confusion.

## Operating Rules

- Prefer read commands first to build context before mutating anything.
- Use `--json` when the task needs structured parsing or downstream automation.
- Ask before destructive or disruptive actions:
  - stopping or rebooting an instance
  - resizing an instance
  - restoring or deleting backups
  - deleting SSH keys or scheduled operations
- For troubleshooting:
  - check `auth whoami`
  - list instances or containers
  - inspect metrics
  - inspect logs
- If the CLI returns `404`, suspect the wrong Cassette base URL and verify whether the user intends production or local development.

## Common Workflows

### Inspect Infrastructure

Use:

```bash
cassette auth whoami
cassette instances list
cassette instances get INSTANCE_ID
cassette containers list INSTANCE_ID
cassette containers get INSTANCE_ID CONTAINER_ID
```

### Troubleshoot Health

Use:

```bash
cassette instances metrics INSTANCE_ID
cassette instances logs INSTANCE_ID --tail 200
cassette containers metrics INSTANCE_ID CONTAINER_ID
cassette containers logs INSTANCE_ID CONTAINER_ID --tail 200
```

Use `--follow` for live debugging and `--grep` / `--since` to narrow the search.

### Operate Instances

Use:

```bash
cassette instances start INSTANCE_ID
cassette instances stop INSTANCE_ID
cassette instances reboot INSTANCE_ID
cassette instances resize INSTANCE_ID PLAN_ID
cassette instances clone INSTANCE_ID
cassette instances cancel-deletion INSTANCE_ID
```

Confirm with the user before disruptive actions.

### Backups and Schedules

Use:

```bash
cassette backups list INSTANCE_ID
cassette backups create INSTANCE_ID
cassette backups restore INSTANCE_ID BACKUP_ID
cassette schedules list INSTANCE_ID
cassette schedules create INSTANCE_ID reboot --at 2026-03-20T15:00:00Z
```

### SSH Keys

Use:

```bash
cassette ssh-keys list
cassette ssh-keys create NAME PUBLIC_KEY
cassette ssh-keys assign INSTANCE_ID SSH_KEY_ID
```

Read [references/commands.md](references/commands.md) for the broader command map.

## Response Style

- Summarize the action you are taking before running mutating commands.
- Return the exact command when the user will likely want to rerun it manually.
- When a command fails, include the specific CLI error and the likely fix.
- When a task is script-like or machine-oriented, prefer `--json`.
