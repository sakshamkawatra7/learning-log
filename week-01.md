# Week 1 – Python basics & SQL (21–27 Dec 2026)

## 2026-12-21 (Mon) – Week 1, Step 1
Studied: SQLBolt lessons 1–3 (unwell, so CS50P lecture 0 moved to Tue)

Key idea in my own words: SELECT decides which columns I get back; WHERE decides which rows I get back. Together they let me pull exactly the slice of a table I need.

### How tables are organised
- A table represents one type of thing (an entity), e.g. `Movies`.
- Each row is one instance of it (one movie).
- Each column is a property every instance has (title, director, year).

### SELECT – choosing columns
- `SELECT title, director FROM Movies;` → only those two columns, for every row.
- `SELECT * FROM Movies;` → every column. Useful for a first look at a table.

### WHERE – filtering rows
- Keeps only the rows where the condition is true:
  `SELECT title FROM Movies WHERE year > 2005;`
- Combine conditions with `AND` (both must be true) and `OR` (either can be true):
  `WHERE year > 2005 AND director = 'Pete Docter'`

### Operators for numbers
- `=`, `!=`, `<`, `<=`, `>`, `>=` – standard comparisons.
- `BETWEEN 2000 AND 2010` – a range, inclusive of both ends. `NOT BETWEEN` excludes the range.
- `IN (2001, 2003, 2008)` – matches any value in the list. `NOT IN` matches none of them.

### Operators for text
- `=` exact match, `!=` or `<>` not equal – both case sensitive.
- `LIKE` / `NOT LIKE` – case insensitive in SQLite (not in PostgreSQL, which uses `ILIKE` for that).
- Wildcards, which only work with LIKE / NOT LIKE:
  - `%` = zero or more characters: `WHERE title LIKE 'Toy Story%'` matches all Toy Story films.
  - `_` = exactly one character: `WHERE title LIKE 'Ca_s'` matches "Cars".
- Text values must be in quotes: `'Pixar'`, not `Pixar`.

Code: -
Stuck on / question: How do LIKE and case sensitivity differ in PostgreSQL?
SQL/DSA: SQLBolt lessons 1–3 done

## 2026-12-22 (Tue) – Week 1, Step 1
Studied: SQLBolt lesson 4 and the review lesson (Simple SELECT Queries)
Recall: remembered lessons 1–3 well; forgot AND/OR, BETWEEN being inclusive, wildcards needing LIKE, and quotes for text.

Key idea in my own words: After filtering rows, I can clean up and control the result: remove duplicates, sort it, and return only a page of it.

### DISTINCT – removing duplicates
- `SELECT DISTINCT director FROM Movies;` → each director appears once, even if they made several films.

### ORDER BY – sorting
- `ORDER BY year ASC` sorts lowest to highest (ASC is the default, so it can be left out).
- `ORDER BY year DESC` sorts highest to lowest.
- Text sorts alphabetically: `ORDER BY title ASC`.

### LIMIT and OFFSET – returning part of the result
- `LIMIT 5` → return at most 5 rows.
- `OFFSET 5` → skip the first 5 rows before returning.
- Together they work like pages on a website: `LIMIT 5 OFFSET 5` gives rows 6–10.
- LIMIT and OFFSET are applied last, after filtering and sorting.

### Putting it together
SELECT DISTINCT director FROM Movies
ORDER BY director ASC
LIMIT 5 OFFSET 5;
→ the 6th to 10th directors, alphabetically, each listed once.

Code: -
Stuck on / question: In what exact order does SQL run each part of a query (FROM, WHERE, SELECT, ORDER BY, LIMIT)?
SQL/DSA: SQLBolt lesson 4 + review done
