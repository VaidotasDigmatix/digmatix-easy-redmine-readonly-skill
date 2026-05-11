# Digmatix Easy Redmine Read-Only Skill

Standalone repository for the Digmatix baseline Hermes skill:

- `skills/basic_digmatix/digmatix-easy-redmine-readonly`

## Purpose

Provide a safe, reusable Easy Redmine API workflow for Hermes with:

- strict GET-only policy (read-only)
- `EASY_REDMINE_API_KEY` secret handling
- bounded queries (`limit`, filters)
- clear response diagnostics (`401` vs `403`)

## Install into Hermes

Option 1 (copy directly):

```bash
mkdir -p ~/.hermes/skills/basic_digmatix
cp -r skills/basic_digmatix/digmatix-easy-redmine-readonly ~/.hermes/skills/basic_digmatix/
```

Option 2 (sync as baseline source):

Use this repo as part of your baseline bootstrap/sync process.

## Contents

- `skills/basic_digmatix/digmatix-easy-redmine-readonly/SKILL.md`
- `skills/basic_digmatix/digmatix-easy-redmine-readonly/README.md`
