# Cassette Commands

## Auth

```bash
cassette auth login --token YOUR_API_TOKEN
cassette auth logout
cassette auth whoami
```

## Instances

```bash
cassette instances list
cassette instances get INSTANCE_ID
cassette instances create PLAN_ID REGION_ID IMAGE_ID --name NAME
cassette instances rename INSTANCE_ID NAME
cassette instances start INSTANCE_ID
cassette instances stop INSTANCE_ID
cassette instances reboot INSTANCE_ID
cassette instances clone INSTANCE_ID
cassette instances cancel-deletion INSTANCE_ID
cassette instances resize INSTANCE_ID PLAN_ID
```

## Metrics and Logs

```bash
cassette instances metrics INSTANCE_ID
cassette instances logs INSTANCE_ID --tail 200
cassette instances logs INSTANCE_ID --since 10m --grep error
cassette instances logs INSTANCE_ID --follow
```

## Containers

```bash
cassette containers list INSTANCE_ID
cassette containers get INSTANCE_ID CONTAINER_ID
cassette containers metrics INSTANCE_ID CONTAINER_ID
cassette containers logs INSTANCE_ID CONTAINER_ID --tail 200
```

## Backups

```bash
cassette backups list INSTANCE_ID
cassette backups get INSTANCE_ID BACKUP_ID
cassette backups create INSTANCE_ID
cassette backups restore INSTANCE_ID BACKUP_ID
cassette backups delete INSTANCE_ID BACKUP_ID
```

## Schedules

```bash
cassette schedules list INSTANCE_ID
cassette schedules create INSTANCE_ID reboot --at 2026-03-20T15:00:00Z
cassette schedules cancel INSTANCE_ID SCHEDULE_ID
```

## SSH Keys

```bash
cassette ssh-keys list
cassette ssh-keys create NAME PUBLIC_KEY
cassette ssh-keys delete SSH_KEY_ID
cassette ssh-keys assign INSTANCE_ID SSH_KEY_ID
cassette ssh-keys unassign INSTANCE_ID ASSIGNMENT_ID
```

## Structured Output

Prefer `--json` for automation or when the command output needs to be parsed.
