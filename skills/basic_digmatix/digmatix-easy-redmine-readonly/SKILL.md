---
name: digmatix-easy-redmine-readonly
description: Use when querying carelt.digmatix.com Easy Redmine in pilot mode with strict GET-only access, safe API-key handling, and bounded read queries.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [digmatix, basic_digmatix, baseline, easy-redmine, redmine, readonly, api]
    related_skills: [digmatix-microsoft-workspace, hermes-agent]
---

# Digmatix Easy Redmine Read-Only

## Overview

This skill defines a safe, repeatable way to query Easy Redmine at:
- `https://carelt.digmatix.com`

It is **read-only by design**.
Hermes can observe and summarize data, but must not mutate state.

## What this skill guarantees

- Only `GET` requests are allowed.
- API key is read only from environment variable `EASY_REDMINE_API_KEY`.
- API key is never shown in chat/output.
- Calls are bounded (`limit`, filters, pagination awareness).
- Response handling is explicit (`401` vs `403` etc.).
- Every action session ends with a one-line safety recap.

## When to use

Use when user asks to:
- verify Easy Redmine connectivity/auth,
- list/read projects, issues, time entries, versions, groups,
- run read-only search,
- summarize Redmine records.

Do **not** use when user asks to:
- create/update/delete issues,
- log time,
- upload/remove attachments,
- change project settings.

For write requests, refuse execution and provide user-runnable curl example.

## Hard rules

1. Target host must be `carelt.digmatix.com`.
2. HTTP verb must be `GET`.
3. Use `.json` endpoints.
4. Send headers:
   - `X-Redmine-API-Key: $EASY_REDMINE_API_KEY`
   - `Accept: application/json`
5. Never use query-string auth (`?key=`).
6. Never request unbounded lists.

## Session start checklist (required)

1. Check env key exists (without exposing value):
   ```bash
   if [ -n "$EASY_REDMINE_API_KEY" ]; then echo "present"; else echo "missing"; fi
   ```
2. If missing: stop and ask user to set it in Hermes `.env` and restart.
3. Sanity check first:
   ```bash
   curl -sS -H "X-Redmine-API-Key: $EASY_REDMINE_API_KEY" -H "Accept: application/json" \
     "https://carelt.digmatix.com/users/current.json"
   ```
4. If TLS chain validation fails in this client, mention once and proceed with approved host-scoped fallback:
   ```bash
   curl -k -sS -H "X-Redmine-API-Key: $EASY_REDMINE_API_KEY" -H "Accept: application/json" \
     "https://carelt.digmatix.com/users/current.json"
   ```

## Common read endpoints

- `GET /users/current.json`
- `GET /projects.json?limit=100`
- `GET /projects/{id_or_identifier}.json?include=trackers,issue_categories,enabled_modules`
- `GET /projects/{id}/memberships.json`
- `GET /projects/{id}/documents.json`
- `GET /issues.json?project_id={id}&status_id=open&limit=100`
- `GET /issues/{id}.json?include=journals,attachments,relations,children,watchers`
- `GET /time_entries.json?user_id=me&from=YYYY-MM-DD&to=YYYY-MM-DD&limit=100`
- `GET /time_entries/{id}.json`
- `GET /users.json` (may return 403)
- `GET /users/{id}.json`
- `GET /groups.json`
- `GET /projects/{id}/versions.json`
- `GET /versions/{id}.json`
- `GET /search.json?q=<term>&limit=25`
- `GET /attachments/{id}.json` (metadata only)

If endpoint is unknown, inspect:
- `https://carelt.digmatix.com/easy_swagger.yml`

Do not guess endpoint names.

## Status handling

- `200` success
- `401` auth failure (missing/invalid key)
- `403` permission denied for this resource
- `404` not found or not visible
- `406` wrong format (usually missing `.json`)
- `422` malformed query
- `429` rate limited → wait 30s, retry once, then stop

Important diagnostic rule:
- `401` = authentication issue
- `403` = authorization/permission issue

## Pilot constraints

- Operate only on user-designated sandbox/test project(s).
- If sandbox project is not specified, ask before exploring.
- Keep output minimal and confidentiality-aware.

## Reporting line (required)

End action sessions with:

`Calls made: N GETs across projects X, Y. No writes.`

## Verification checklist

- [ ] Only GET requests used
- [ ] Host remained `carelt.digmatix.com`
- [ ] Header auth used, not query-string key
- [ ] API key never exposed
- [ ] `users/current.json` was checked first
- [ ] Queries were bounded (`limit`/filters)
- [ ] Final recap line confirms “No writes.”
