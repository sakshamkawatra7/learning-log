# Week 1 – Python basics (21–27 Dec 2026)

## 2026-12-21 (Mon) – Week 1, Step 1
Studied: SQLBolt lessons 1–3 (unwell, so CS50P lecture 0 moved to Tue)
Key idea in my own words: SELECT picks which columns I want from a table; WHERE filters which rows I get back. Numbers use comparison operators, BETWEEN and IN; text uses =, LIKE and wildcards.
Learned:
- `SELECT col1, col2 FROM table;` and `SELECT * FROM table;` (all columns)
- `WHERE` with `AND` / `OR` to combine conditions
- Numbers: `=`, `!=`, `<`, `<=`, `>`, `>=`, `BETWEEN … AND …` (inclusive), `NOT BETWEEN`, `IN (…)`, `NOT IN (…)`
- Text: `=` and `!=`/`<>` (case sensitive), `LIKE` / `NOT LIKE` (case insensitive in SQLite), `%` = zero or more chars, `_` = exactly one char; text needs quotes
Code: -
Stuck on / question: How do LIKE and case sensitivity differ in PostgreSQL?
SQL/DSA: SQLBolt lessons 1–3 done
