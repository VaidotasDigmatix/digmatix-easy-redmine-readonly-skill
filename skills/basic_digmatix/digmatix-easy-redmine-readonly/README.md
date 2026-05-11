# Digmatix Easy Redmine Read-Only Skill

Simple baseline skill for safe Easy Redmine API reads in Hermes.

## What it does

- Connects to `https://carelt.digmatix.com`
- Uses your personal API key from `EASY_REDMINE_API_KEY`
- Allows **GET requests only**
- Blocks write operations by policy
- Uses bounded list queries (with limits/filters)
- Gives clear status-code troubleshooting (`401` vs `403`)

## Why this exists

In pilot mode, we want reliable read access without risk of accidental changes.
This skill standardizes that behavior across Digmatix Hermes instances.

## Per-user setup

Each user must add their own API key to Hermes secrets:

```dotenv
EASY_REDMINE_API_KEY=your_personal_redmine_key
```

Then restart Hermes/gateway.

## First test command

```bash
curl -sS -H "X-Redmine-API-Key: $EASY_REDMINE_API_KEY" -H "Accept: application/json" \
  "https://carelt.digmatix.com/users/current.json"
```

Expected:
- `200` → auth works
- `401` → key missing/invalid
- `403` on other endpoints → key works but lacks permission for that resource

## Files

- `SKILL.md` — full policy and runbook for Hermes
- `README.md` — quick human guide
