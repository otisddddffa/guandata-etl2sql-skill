# guandata-etl2sql-skill

## Purpose
Convert Guandata ETL flow metadata (`/api/etl/{id}/edit -> response.actions`) into:
- Standard SQL
- Optimized SQL
- Source summary (`etl_id`, inputs, outputs)

This skill is designed for the workflow:
`Input ETL ID -> Fetch ETL JSON -> Generate SQL`.

## When To Use
Use this skill when the user asks to:
- Generate SQL from a Guandata ETL ID
- Compare standard SQL vs optimized SQL
- Diagnose ETL metadata parse issues
- Validate whether ETL metadata is truncated or complete

## Inputs
- `base_url` (default: `https://demo.guandata.com`)
- `etl_id` (required)
- `token` (optional; prefer browser logged-in session/cookie first)

## Primary Data Source
- `GET /api/etl/{etl_id}/edit`
- Preferred field: `response.actions` (array)
- Fallback field: `response.meta` (stringified JSON)

## Output Contract
- `standard_sql`: Generated from full operator chain
- `optimized_sql`: Removes no-op wrappers and trivial output wrappers
- `source_json`: `{ etl_id, parse_mode, inputs, outputs }`

## Rules
1. Prefer `response.actions` over `response.meta`.
2. If `actions` is missing, parse `meta` as JSON string.
3. If parse fails, attempt partial recovery by extracting complete objects from array-like text.
4. Keep SQL deterministic (stable CTE naming, stable operator ordering).
5. Mark unsupported operators as TODO comments, but do not fail the full conversion.

## Operator Handling
- Implemented:
  - `INPUT_DATASET`
  - `JOIN_DATA`
  - `FILTER_ROWS`
  - `CALCULATOR`
  - `SELECT_COLUMNS`
  - `GROUP_BY`
  - `APPEND_ROWS` (`UNION ALL`)
  - `OUTPUT_DATASET`
- Pass-through / TODO:
  - `SQL_SCRIPT`
  - `SINGLE_VALUE_MAPPER`
  - Other unknown operator types

## Optimization Notes
- Remove no-op wrapper nodes where safe.
- Deduplicate repeated `IS NOT NULL` constraints in filter clauses.
- Skip redundant final output wrapper in optimized SQL.
- If optimized SQL equals standard SQL, report:
  - `optimized_changed = false`
  - "Current flow is already compact; optimized SQL matches standard SQL."

## UX Guidance
- Keep UI minimal:
  - ETL ID input
  - Generate SQL button
  - Generate Optimized SQL button
  - Copy SQL button
  - Two result tabs only (`2SQL`, `Optimized SQL`)
- Hide low-level config fields unless debugging mode is explicitly enabled.

