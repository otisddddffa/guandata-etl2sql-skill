# guandata-etl2sql-skill

Convert Guandata ETL metadata into SQL with an ID-first workflow:

1. Input ETL ID
2. Fetch `/api/etl/{id}/edit`
3. Parse `response.actions`
4. Generate standard SQL and optimized SQL

## Files
- `SKILL.md`: Skill definition and behavior contract.

## Install (Codex Skills)
Copy this folder to your local skills directory:

- Windows: `C:\Users\<you>\.codex\skills\guandata-etl2sql-skill`
- macOS/Linux: `~/.codex/skills/guandata-etl2sql-skill`

## Notes
- Prefer `response.actions` over `response.meta`.
- Keep tokens/passwords out of repository files.
- This repository is intended to be shared across the team.

