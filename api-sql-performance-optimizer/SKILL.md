---
name: api-sql-performance-optimizer
description: Analyze and optimize slow Java/Spring APIs and MyBatis/MySQL SQL. Use when the user provides a method fully qualified name, Controller/Service entrypoint, Mapper interface or XML path, Arthas trace output, SQL log, EXPLAIN result, PageHelper pagination issue, slow join/union query, or asks Codex to improve interface performance, SQL performance, count SQL, dynamic joins, indexes, or N+1 query behavior.
---

# API SQL Performance Optimizer

## Overview

Use this skill to diagnose and optimize slow Java API endpoints and MyBatis/MySQL queries with minimal, verifiable changes. Prefer evidence from code, Arthas trace output, SQL logs, actual SQL, and EXPLAIN over guesses.

## Hard Rules

- Start with the user's concrete input: method fully qualified name, Mapper path, XML path, Arthas trace, SQL log, or EXPLAIN. Do not ask for details that can be found by searching the repository.
- Prefer SQL investigation first unless the trace clearly shows non-SQL Java code is dominant.
- Keep changes surgical. Do not refactor unrelated code, rename DTOs, or alter query semantics for style reasons.
- Preserve result consistency after every SQL split: row count, duplicate behavior, ordering, pagination semantics, null handling, and one-to-many expansion must match the original intent.
- Do not add indexes blindly. Base index advice on actual predicates, join keys, ordering, grouping, cardinality clues, existing indexes, and EXPLAIN.
- If mysql-mcp is unavailable or cannot reach the database, ask the user for EXPLAIN output and provide executable EXPLAIN SQL.
- Report verification boundaries honestly. If data, trace, database access, or tests are missing, say what remains unverified.

## Input Handling

Recognize these inputs and proceed accordingly:

- Method fully qualified name: locate the method, call chain, Mapper calls, request DTO, response DTO, pagination, and downstream services.
- Mapper interface or XML path: locate mapped statements, parameter objects, result maps, callers, pagination wrapper, and related count queries.
- Arthas trace output: parse the largest elapsed-time nodes, repeated calls, SQL executor nodes, loops, and non-SQL hotspots.
- SQL log or raw SQL: locate the owning Mapper when possible, then analyze SQL structure and execution path.
- EXPLAIN output: interpret join order, access type, possible/key indexes, rows, filtered, Extra, filesort, temporary tables, and derived tables.

Ask only the smallest missing question set, usually:

- "What is the slow method fully qualified name or Mapper path?"
- "Do you have Arthas trace, SQL log, or EXPLAIN output?"
- "Is the goal to reduce whole API latency or a specific SQL?"

## Workflow

### 1. Locate The Slow Point

- Search the repository for the entrypoint or Mapper statement. Use `rg` first.
- Follow Controller -> Service -> Mapper calls when the input is an API method.
- For Mapper input, inspect both Java interface and XML, including `resultMap`, dynamic SQL fragments, and callers.
- From Arthas trace, rank elapsed time by node and repeated call count. Treat many medium-cost repeated SQL calls as a likely N+1 issue.
- Separate likely categories: slow SQL, expensive count SQL, N+1 queries, Java loop/computation, remote calls, serialization/export, or mixed causes.

### 2. Inspect SQL Shape

For each slow SQL, check:

- `union all`, derived tables, nested selects, or large subqueries.
- Many `join`s, especially optional dimension/tag/extension tables.
- Join conditions that can multiply rows or change pagination behavior.
- Functions on indexed columns, such as `date_format(create_time)`, `ifnull(column)`, `lower(column)`, or arithmetic in predicates.
- Implicit type conversions, such as numeric params compared to varchar columns.
- `select *` or many columns that are not required by the caller.
- `order by`, `group by`, `distinct`, temporary tables, and filesort.
- PageHelper or another pagination framework generating the original complex SQL as count SQL.
- Dynamic SQL conditions that could omit unnecessary joins when filters are absent.

### 3. Choose The Optimization

Prefer the smallest optimization that explains the observed cost:

- Split large join-list queries into: query main IDs/page first, batch-load detail tables by IDs, assemble by ID in Java.
- Use small result sets to drive large table lookups. Prefer primary IDs or selective indexed keys as the bridge.
- Convert N+1 Mapper calls into batch queries with `IN` lists and maps.
- Make joins dynamic in MyBatis when the joined table is only needed for optional filters such as tags, category, extension fields, or user-selected dimensions.
- Keep PageHelper for page slicing when useful, but disable auto-count with the local equivalent of `startPage(..., false)` and add a lighter custom count query.
- Remove display-only joins from count SQL. Keep only joins and predicates that affect which main rows qualify.
- Move repeated date, money, string, or object construction out of loops when trace evidence shows Java-side cost.
- Avoid function-wrapped indexed columns by moving conversion to parameters or rewriting ranges, for example replace date formatting predicates with `[startTime, endTime)` ranges.
- For exports or huge result sets, use batching, streaming, or cursor-style fetching instead of loading all rows at once.
- For complex statistics, consider pre-aggregation or async materialization when query-time joins cannot meet latency targets.

### 4. Guard Result Consistency

Before editing or recommending changes, explicitly identify consistency risks:

- Pagination before vs after one-to-many joins.
- Duplicate rows from tag/detail tables.
- Left join null-preserving behavior.
- Sorting by fields from optional joined tables.
- Aggregation, group-by, distinct, and union ordering semantics.
- Permission, tenant, delete-flag, status, and time-range filters that must remain in both list and count queries.
- DTO fields formerly supplied by joins that now need batch backfill.

If equivalence is uncertain, create or request comparison evidence: old SQL vs new SQL row counts, ID sets, sorted IDs, or representative fixtures.

### 5. Explain And Index

- Capture the final SQL actually executed after dynamic SQL and pagination parameters are applied.
- Use mysql-mcp for `EXPLAIN` or `EXPLAIN ANALYZE` when available.
- If mysql-mcp is unavailable, give the user executable SQL:

```sql
EXPLAIN
<paste the final SQL with concrete parameters>;
```

- Inspect existing indexes before recommending new ones when schema access is available.
- Prefer composite indexes matching equality filters first, then range filters, then join/order fields when useful.
- Avoid proposing duplicate or near-duplicate indexes.
- Mention write/storage cost for every new or widened index.
- If a better composite index replaces redundant single-column indexes, say which existing indexes may become candidates for removal, but do not remove them without evidence.

### 6. Implement Surgically

When the user asks for implementation:

- Edit only the Mapper XML/interface, service method, DTO, or test files required by the chosen optimization.
- Preserve existing coding style, naming, null handling, and pagination conventions.
- Add helper methods only when they reduce real repeated logic or make batch assembly clear.
- Clean up only imports, variables, or methods made unused by your own changes.
- Do not apply migrations or index DDL automatically unless the user asks. Provide SQL in the response or a repo-local migration only when that matches project practice.

## Verification

Use the strongest verification available:

- Unit or integration tests for result consistency.
- Old-vs-new SQL comparison for row count, ID set, ordering, and representative DTO fields.
- EXPLAIN before/after for access type, key usage, rows, filtered, temporary/filesort, and join order.
- Arthas trace or SQL logs before/after for elapsed time and repeated call count.
- Compile targeted modules when code changed.

If verification is partial, state exactly what passed and what still needs real data, EXPLAIN, or runtime tracing.

## Response Format

Return concise, evidence-first results:

- **定位结论**: slow point, evidence, and confidence.
- **优化方案**: SQL split, dynamic join, count optimization, index advice, or Java-side change.
- **一致性风险**: what could change and how it is guarded.
- **执行结果**: files changed or exact SQL/DDL proposed.
- **验证方式**: commands, EXPLAIN findings, trace/log comparison, and test results.
- **无法验证项**: missing DB access, missing trace, missing EXPLAIN, missing seed data, or unrelated test failures.

## Common Patterns

- **Heavy list query**: Query page of main IDs first, batch-load dimension/detail/tag data, assemble by ID while preserving order.
- **PageHelper slow count**: Disable automatic count, add a custom count that only includes filters affecting main-row membership.
- **Optional tag/category filter**: Include tag/category joins only when the filter exists; otherwise omit the join and load display names separately if needed.
- **N+1 Mapper calls**: Replace looped single-row calls with one batch Mapper method and a map keyed by main ID.
- **Function on indexed column**: Rewrite predicates to compare raw columns against precomputed parameters.
- **One-to-many join with pagination**: Page main rows first, then batch-fetch children to avoid row multiplication changing page contents.
