# [CS186] Lectures + Notes

# Lecture 1 - Introduction & SQL I (1/21)

## 1) What the lecture covers

The deck (Alvin Cheung, Natacha Crooks, Fall 2026) introduces (1) the relational model and (2) SQL basics, with an assigned reading of R & G (Ramakrishnan & Gehrke) Chapter 5.

---

## 2) Core relational terminology (how to talk about relational databases)

### Database

A database is defined as a set of named relations (i.e., a collection of tables, each with a name). The slides illustrate this with an example relation containing columns like ssn, first, last, and several rows of data.

### Relation (Table): schema vs. instance

A relation (a table) has:

- A schema: the description/metadata (attribute names + types).
- An instance: the actual set of tuples (rows) currently stored that satisfy that schema.

### Attribute (Column / Field)

An attribute is a column (also called a field). The slides show first: text with example values (wei, apurva, sara) to emphasize that an attribute is a vertical “column” of values, one per tuple.

### Tuple (Record / Row)

A tuple is a row (also called a record). The deck visually labels an example row like 543219876 sara manning as a tuple.

### Cardinality

Cardinality is the number of tuples (rows) in a relation. In the example table with three people, the cardinality is 3.

### Quick recap of synonyms

The deck explicitly maps common synonyms:

- columns = attributes = fields
- rows = tuples = records

    and reiterates cardinality as the count of tuples.

---

## 3) What makes something a “relational table” (key properties)

The deck lists several important properties/constraints that define relations in the relational model:

1. Fixed schema
    - Attribute names are unique.
    - Attribute types are atomic (primitive).
1. Tables are NOT ordered
    - A relation is not a spreadsheet where row order “means something.”
1. Set or multiset (“bag”) semantics
    - Relations are often treated as sets, but many real SQL systems behave like bags (allowing duplicates unless you remove them).
1. Flatness (no nesting)
    - Tables are FLAT: no nested attributes inside a cell.
1. Physical data independence
    - A relation does not prescribe how it is stored on disk.
    - This separation of logical definition from physical implementation is called physical data independence.

---

## 4) How tables might be stored (implementation examples) and why it shouldn’t matter logically

Using a company table (cname, country, no_employees, for_profit) as an example, the deck asks “How would you store this on disk?” and shows two contrasting physical layouts:

### Row-major storage

Store each row’s values together (“array of objects”), so the disk layout goes row-by-row (e.g., GizmoWorks, USA, 20000, True, then Canon, Japan, 50000, True, etc.).

### Column-major storage

Store each column as a separate array (all company names together, all countries together, etc.). The slide shows arrays like:

- GizmoWorks Canon Hitachi HappyCam
- USA Japan Japan Canada
- True True True False
- 20000 50000 30000 500

### The point: physical data independence

Even if you change from row-major to column-major (or vice versa), the logical table definition and meaning remain unchanged—that’s physical data independence.

---

## 5) Relations aren’t the only data model

The deck briefly emphasizes that relational tables are one way to model data, but not the only one. It uses an “IG friends”/friendship example that could be represented:

- as a graph (people as nodes, friendships as edges), or
- as a relation with columns like (Person1, Person2, is_friend) and rows like Peter John 1, John Mary 0, etc.

    It notes you’ll learn the tradeoffs among different data models during the semester.

---

## 6) “Quick Check” slides (what violates relational rules)

The deck includes two “why is this not a relation?” prompts.

- Quick Check 1 shows a table that looks like it’s trying to follow a schema (num, street, zip), but the listed data appears not to form consistent full tuples (e.g., one line has 22 High Street without an accompanying zip on that same tuple line, and then 76425 appears separately), which violates the idea that each tuple must match the schema with one value per attribute.
- Quick Check 2 shows a schema with a duplicated attribute name (num appears twice), which violates the “unique attribute names” requirement of a proper relational schema.

(These are intentionally left as student checks; the slides present the questions rather than written answers.)

---

## 7) First Normal Form (1NF): “relations must be flat”

A major rule the deck highlights is First Normal Form:

- All relations must be flat, i.e., in 1NF.

### Example of breaking 1NF (nested attribute)

The slides consider adding “products manufactured by each company.” They show a problematic design where the Company table includes a products attribute that itself contains a nested table/list of product rows—this is labeled Non-1NF!

### Fix: split into separate relations

To restore 1NF, the deck separates the data into:

- a Company relation (company-level attributes), and
- a Products relation with columns like (pname, price, category, manufacturer) so each product is a row and references its manufacturer by a regular (atomic) attribute. The slide states: “Now it’s in 1NF.”

---

## 8) SQL background: where it came from, and what it is (pros/cons + structure)

### Roots

SQL was:

- developed at IBM Research in the 1970s (System R project),
- competing with Berkeley’s Quel,
- commercialized/popularized in the 1980s,
- with IBM’s DB2 product line, though IBM was beaten to market by Oracle.

### Pros and cons (as framed by the deck)

- Declarative: you say what you want, not how to compute it.
- Widely implemented, but systems vary in efficiency and completeness.
- Constrained: not targeted at Turing-complete tasks.
- General-purpose and feature-rich due to many years of added features, and extensible (callouts to other languages/data sources).

### SQL sublanguages: DDL vs DML

SQL is presented as two sublanguages:

- DDL (Data Definition Language): define/modify schema.
- DML (Data Manipulation Language): query/manipulate data.

The deck stresses a core database idea: you write queries “intuitively” (declaratively), and the RDBMS is responsible for efficient evaluation. Importantly, the algorithm choice must not change the query answer (logical equivalence).

---

## 9) Running example database: Sailors / Boats / Reserves

The deck uses a classic three-table example:

- Sailors(sid, sname, rating, age) with sample rows like (1, Fred, 7, 22), (2, Jim, 2, 39), (3, Nancy, 8, 27).
- Boats(bid, bname, color) with rows like (101, Nina, red), (102, Pinta, blue), (103, Santa Maria, red).
- Reserves(sid, bid, day) with rows like (1, 102, 9/12/2015) and (2, 102, 9/13/2015).

---

## 10) SQL DDL (creating tables, primary keys, foreign keys)

### Creating tables (basic CREATE TABLE)

The deck shows creating Sailors with column names and types:

CREATE TABLE Sailors (sid INTEGER, sname CHAR(20), rating INTEGER, age FLOAT)

### Primary keys

Then it adds a PRIMARY KEY:

- PRIMARY KEY (sid) for Sailors.

And explains what primary keys mean:

- Provide a unique “lookup key” for the relation,
- No duplicate values allowed,
- Can be composite (multiple columns), e.g., (firstname, lastname) as an example.

### Creating Boats

Boats is created similarly with bid as its primary key.

### Creating Reserves with a composite primary key

Reserves is created with:

- columns (sid, bid, day DATE), and
- a composite primary key: PRIMARY KEY (sid, bid, day) (meaning the combination of these must be unique).

### Foreign keys

The deck then adds referential integrity constraints so that:

- Reserves.sid references Sailors and
- Reserves.bid references Boats.

It explains key foreign key ideas:

- A foreign key references another table via that table’s primary key,
- The foreign key column doesn’t need to have the same name as the referenced primary key.

---

## 11) SQL DML basics (single-table querying)

### Example: filter rows with WHERE

To find all 27-year-old sailors:

- SELECT *
- FROM Sailors AS S
- WHERE S.age = 27;

To output only specific columns (names and rating), you replace the SELECT * with SELECT S.sname, S.rating.

### The basic single-table query template

The deck summarizes the simplified single-table form as:

SELECT [DISTINCT] <column expression list> FROM <single table> [WHERE <predicate>]

Semantics in this simplified setting:

- Take all tuples satisfying the WHERE predicate.
- Output the expressions in the SELECT list.
- Each expression can be a column reference or an arithmetic expression over columns.

---

## 12) DISTINCT and aliases

The deck gives a canonical example:

SELECT DISTINCT S.name, S.gpa FROM students [AS] S WHERE S.dept = 'CS'

Key points:

- Returns unique (name, GPA) pairs from matching tuples.
- DISTINCT removes duplicate output rows before returning results.
- S is an alias for students, simplifying references.

---

## 13) ORDER BY (sorting results) and computed output columns

### Basic ordering and output-column naming

Example:

SELECT S.name, S.gpa, S.age*2 AS a2 ... ORDER BY S.gpa, S.name, a2;

Important details:

- ORDER BY specifies sorted output.
- Sorting is numeric for number-like types, but lexicographic otherwise (the slide explicitly warns about non-numeric types).
- You must order by columns that appear in the output; using AS a2 names a computed expression so it can be referenced.

### Ascending vs descending

By default ordering is ascending, but you can override per column:

ORDER BY S.gpa DESC, S.name ASC, a2;

---

## 14) LIMIT (restrict number of output rows)

Example (typically paired with ordering):

... ORDER BY ... LIMIT 3;

Key points:

- Produces only the first N output rows.
- Usually used with ORDER BY; otherwise output is non-deterministic.
- Without ORDER BY, it’s “not a pure declarative construct” because the returned rows can depend on the query processing algorithm.

---

## 15) Aggregates (AVG, SUM, COUNT, MAX, MIN, …)

Example:

SELECT AVG(S.gpa) FROM Students S WHERE S.dept = 'CS'

Aggregate semantics emphasized:

- Before output, compute a summary (aggregate) of an arithmetic expression.
- Produces one row of output (here, one column).
- Other aggregates named: SUM, COUNT, MAX, MIN (and others).

---

## 16) GROUP BY (aggregates per group)

Canonical example:

SELECT AVG(S.gpa), S.dept FROM Students S GROUP BY S.dept

Key ideas:

- GROUP BY partitions the table into groups with the same values on the grouping column(s).
- Produces one aggregate result per group.
- Output cardinality = number of distinct group values.
- Critical rule: only grouping columns or aggregated values can appear in the SELECT list.

---

## 17) GROUP BY gotchas (ambiguity) + SQLite warning

The deck spends multiple slides warning that you must be careful with grouping:

### The “Purchase” example

A Purchase(Product, Price, Quantity) table includes multiple rows per product (e.g., multiple Bagel rows, multiple Banana rows with different prices/quantities).

A correct grouped query:

SELECT product, max(quantity) FROM Purchase GROUP BY product

returns one row per product, like:

- Bagel → 20
- Banana → 50

### The ambiguous (and logically invalid) query

The deck then shows:

SELECT product, quantity FROM Purchase GROUP BY product and asks “what does this mean?”

Because there are multiple quantity values per product, the quantity output is not well-defined (the slides illustrate Banana leading to “??”).

### The rule + SQLite caveat

The deck restates the rule explicitly: everything in SELECT must be either a GROUP-BY attribute or an aggregate.

It then warns that SQLite allows the invalid query anyway, and concludes: don’t trust everything SQLite does.

---

## 18) HAVING (filtering groups after aggregation)

Example:

SELECT AVG(S.gpa), S.dept FROM Students S GROUP BY S.dept HAVING COUNT(*) > 2

Key takeaways:

- HAVING filters groups (not individual rows).
- It is applied after grouping and aggregation, so it can refer to things that could appear in SELECT (aggregates or group-by columns).
- HAVING can only be used in aggregate queries, and it is optional.

---

## 19) Full single-table SQL DML form (as summarized by the deck)

The deck provides the overall “general single-table query” grammar as:

SELECT [DISTINCT] <column expression list> FROM <single table> [WHERE <predicate>] [GROUP BY <column list> [HAVING <predicate>]] [ORDER BY <column list>] [LIMIT <integer>];

---

## 20) Final wrap-up points

The concluding slide emphasizes:

- There are many query languages for the relational model; this class focuses on SQL.
- Modern SQL extends the pure set-based relational model with “extra goodies,” including handling of duplicate rows (bags) and non-atomic types.
- There are typically many ways to write a query, and the DBMS will figure out an efficient execution strategy regardless of how it’s written (consistent with the declarative nature of SQL).

If you want, paste your course’s homework prompt (or tell me what your instructor emphasized), and I can turn this into a study guide with practice questions that match the exact slides.

# Lecture 2 - SQL II (1/26)

## 1) What this deck is about (title, timing, outline)

- The presentation is titled “SQL II”, focused on Joins and Composing Queries, by Alvin Cheung and Natacha Crooks (Spring 2026), with reading R & G Chapter 5.
- The outline is:
    - single-table queries (review),
    - joins,
    - NULLs,
    - composing queries together.

---

## 2) Review: the single-table SQL “shape”

The deck restates the “general” single-table DML skeleton:

SELECT [DISTINCT] ... FROM ... [WHERE ...] [GROUP BY ... [HAVING ...]] [ORDER BY ...] [LIMIT ...];

### Conceptual order of evaluation (important mental model)

The slides emphasize the conceptual order (not necessarily how the DB executes it), and temporarily ignore ORDER BY / LIMIT as “presentation” features.

They then walk through what each clause conceptually does:

- FROM: iterate over tuples from the table.
- WHERE: filter tuples that don’t satisfy the predicate.
- GROUP BY: form groups and compute aggregates per group.
- HAVING: filter out groups that don’t satisfy the predicate.
- SELECT [DISTINCT]: project the requested columns/expressions and (if DISTINCT) remove duplicates.

A key “gotcha” they explicitly call out:

- Which aggregates are “necessary”?

    Answer: all aggregates referenced in either HAVING or SELECT.

And they remind you:

- This is conceptual—real execution may differ but must yield the same result.
- SQL is declarative (you specify what, not how).

### Worked example putting the clauses together

They give an example query and narrate it clause-by-clause:

```sql
SELECT S.dept, AVG(S.gpa), COUNT(*)
FROM Students AS S
WHERE S.state = 'CA'
GROUP BY S.dept
HAVING MAX(S.gpa) >= 2
ORDER BY S.dept;
```

Explanation:

- Start from all Students tuples (FROM),
- keep only those from CA (WHERE),
- group by department and compute MAX, AVG, COUNT (GROUP BY),
- keep only departments whose max GPA ≥ 2 (HAVING),
- output only dept + avg GPA + count (SELECT),
- order by dept (ORDER BY).

---

## 3) Moving to multi-table queries: joins via cross products + filtering

### General multi-table query form

They extend the template to allow multiple tables in the FROM clause.

### Conceptual evaluation for multi-table FROM: cross (Cartesian) product

They revert to “good old SELECT-FROM-WHERE” (ignoring GROUP BY/HAVING momentarily), and state:

- Conceptually, a multi-table query forms a new relation equal to the cross product of the tables in FROM.
- This is “likely a really bad way” to evaluate it physically, and they’ll discuss better ways later.

They illustrate the Cartesian product with example Sailors and Reserves tables, showing that the FROM clause pairs each Sailors row with each Reserves row (concatenating columns), producing many combined rows.

### Turning cross product into a meaningful join: add a join predicate

Example: “Find sailors who’ve reserved a boat”:

```sql
SELECT S.sid, S.sname, R.bid
FROM Sailors AS S, Reserves AS R
WHERE S.sid = R.sid;
```

The deck shows that after enforcing S.sid = R.sid, the output becomes pairs like (Popeye, 102), (Popeye, 101), (OliveOyl, 102), etc.

---

## 4) Aliases: for tables and columns (and why you need them)

### Table aliases / range variables

They first show referencing fully qualified column names like:

```sql
SELECT Sailors.sid, sname, bid
FROM Sailors, Reserves
WHERE Sailors.sid = Reserves.sid;
```

Then explain that relation (range) variables help disambiguate shared column names and make queries shorter. You can rename relations; AS is optional in the FROM.

### Column aliases (renaming output attributes)

They show output renaming with AS:

```sql
SELECT S.sid AS sailorid, sname AS sailorname, bid AS boatid
FROM Sailors AS S, Reserves AS R
WHERE S.sid = R.sid;
```

### Self-joins (same table appears twice)

They demonstrate “More Aliases: Self-Joins,” using two copies of Sailors (x and y) to produce pairs of sailors where one is older:

```sql
SELECT x.sname AS sname1, x.age AS age1,
       y.sname AS sname2, y.age AS age2
FROM Sailors AS x, Sailors AS y
WHERE x.age > y.age;
```

Key points they list:

- This is a query over pairs of sailors.
- Aliases in FROM are needed when you use the same table multiple times.

    They also show example output pairs (e.g., OliveOyl older than Popeye, etc.).

---

## 5) Expressions in SQL: arithmetic, string matching, and boolean logic

### Arithmetic expressions (in SELECT and WHERE)

They show arithmetic in SELECT (e.g., age-5, 2*age) and also a join-like comparison using arithmetic:

- Use = (not ==) for equality comparisons, but SQLite may allow == anyway (and they warn: don’t trust everything SQLite does).

### String comparisons: LIKE vs regex

They compare two styles:

- Old-school SQL LIKE:
    - _ = any single char
    - % = zero or more chars
    - Example: names starting with “B_…” using LIKE 'B_%'.
- Regex-style matching using ~ (with . and *), noting it can match anywhere in the string and could return names like Bob and McBob.

    But they add a portability note: SQLite does not support ~.

### Boolean connectives in WHERE

Example: sids of sailors who reserved a red OR green boat, combining conditions with AND and parentheses with OR.

They include the example Boats/Reserves data to illustrate how the predicate picks matching reservations.

---

## 6) Join variants: INNER, NATURAL, OUTER (LEFT/RIGHT/FULL)

### Syntax overview

They present join syntax variants:

... FROM table_name [INNER | NATURAL | {LEFT|RIGHT|FULL} OUTER] JOIN table_name ON <qualification_list> WHERE ...

Key comments:

- INNER is the default
- It’s equivalent to what you’ve already done (comma join + WHERE), and is mainly shown to contrast with NATURAL and OUTER joins.

### Inner vs “comma join” vs Natural join: all equivalent (in their example)

They show three versions that are all equivalent for “sailors who reserved a boat” (plus an age filter):

1. Comma join + WHERE
2. INNER JOIN ... ON ...
3. NATURAL JOIN

They emphasize:

- All 3 are equivalent in this case.
- NATURAL means: automatically do an equi-join on identically named attributes (e.g., sid in both tables).

### LEFT OUTER JOIN (preserve left table’s unmatched rows)

They define LEFT OUTER JOIN as:

- returns all matched rows, and also keeps unmatched rows from the left table,
- filling missing right-side fields with NULL (“think of it as N/A for now”).

Example query:

```sql
SELECT s.sid, s.sname, r.bid
FROM Sailors s LEFT OUTER JOIN Reserves r
ON s.sid = r.sid;
```

They note: if there’s no match for a sailor, then r.bid is NULL (they specifically mention outputs like (3, Garfield, NULL) and (4, Bob, NULL)).

### RIGHT OUTER JOIN (preserve right table’s unmatched rows)

RIGHT OUTER JOIN is the symmetric idea:

- keep all rows from the right table, with NULLs for missing left-side fields.

### FULL OUTER JOIN (preserve both sides’ unmatched rows)

FULL OUTER JOIN:

- keeps all rows from both sides (matched or unmatched),
- if no match, the other side’s fields become NULL.

Portability note:

- SQLite doesn’t support RIGHT or FULL OUTER JOIN (and they repeat the “don’t trust everything SQLite does” lesson).

(There’s also a visual “Different Types of SQL JOINs” slide illustrating INNER vs LEFT vs RIGHT vs FULL using overlap diagrams.)

---

## 7) NULL values: what they mean and why they complicate things

### What NULL represents

They explain:

- Any data type can have a NULL value.
- NULL indicates a value is present but unknown, or inapplicable.
- NULL also naturally appears from outer joins.
- NULL complicates:
    - selection predicates (WHERE),
    - aggregation.

### NULL in WHERE: comparisons don’t behave like you expect

They show a Sailors table where Popeye has rating = NULL, then ask about:

- WHERE rating > 8
- WHERE rating <= 8

They argue Popeye shouldn’t appear in either, because NULL isn’t comparable in the usual true/false way.

Then they show the “funky” case:

```sql
WHERE rating > 8 OR rating <= 8;
```

Even though this looks like a tautology, Popeye still won’t be output—because each comparison involving NULL evaluates to “unknown,” and “unknown OR unknown” is still “unknown” in SQL’s logic.

To force inclusion, they show using IS NULL:

```sql
WHERE rating > 8 OR rating <= 8 OR rating IS NULL;
```

### Three-valued logic (True / False / Unknown)

They introduce three-valued logic (“I don’t know” for NULL) and provide truth tables for AND, OR, and NOT, emphasizing:

- NULL behaves like an Unknown truth value.

### NULL and aggregation

General rule:

- NULL column values are ignored by aggregate functions.

They clarify with examples:

- SUM(rating) sums only non-NULL ratings
- AVG(rating) averages only non-NULL ratings
- COUNT(rating) counts rows with non-NULL ratings
- COUNT(*) counts all rows, including those with NULL ratings.

### NULL summary slide (key rules)

They summarize:

- NULL op x (and x op NULL) yields NULL
- WHERE NULL: tuple does not get output
- Boolean connectives use 3-valued logic
- Aggregates ignore NULL-valued inputs

---

## 8) Announcements + “how to succeed” slide

The deck includes a logistics block:

- OH and discussions start this week
- exam prep starts next week
- Proj 0 released (due 1/30) — code setup — mandatory
- Proj 1 released (due 2/2) — write SQL queries in SQLite on a baseball dataset — relevant resources: lectures 1–2 + discussion 1
- midterm dates posted; final date not confirmed until week 11.

Then a “6 steps plan™”:

1. go to lectures
2. go to discussion and read notes/optional readings
3. do vitamins/projects
4. go to exam prep
5. go to lost sections
6. attend OHs for follow-up questions

---

## 9) Sets vs bags (multisets): why SQL needs both

### Definitions and why it matters

They define:

- Set: no duplicates
- Bag / multiset: duplicates allowed

    They note SQL uses bag semantics (relations can contain duplicate tuples), which affects how you “add/subtract” results across relations.

### Set-semantics operators (default UNION/INTERSECT/EXCEPT)

They list:

- A UNION B: distinct tuples in A or B
- A INTERSECT B: distinct tuples in both
- A EXCEPT B: distinct tuples in A but not B

They also explicitly set up a question: if a relation has duplicates (like Reserves), what happens if you do:

```sql
(SELECT * FROM Reserves)
UNION
(SELECT * FROM Reserves)
```

—pointing out that relations aren’t sets when duplicates exist.

### “ALL”: bag-semantics operators

They introduce ALL variants and explain bag behavior with cardinalities:

- UNION ALL: sum of multiplicities (counts add).
- INTERSECT ALL: min of multiplicities (counts take the minimum).
- EXCEPT ALL: difference of multiplicities (counts subtract).

### Summary rule + schema constraint

They summarize:

- UNION / INTERSECT / EXCEPT = set-based (deduplicate)
- UNION ALL / INTERSECT ALL / EXCEPT ALL = bag-based (track multiplicity)
- For these operations to apply correctly, the schemas of A and B must be the same.

---

## 10) Query composition: nesting, views, and CTEs

They transition from combining query results via set/bag operators to combining queries by nesting them.

### Nested queries: IN and NOT IN

Example: names of sailors who reserved boat 102:

```sql
SELECT S.sname
FROM Sailors S
WHERE S.sid IN (
  SELECT R.sid
  FROM Reserves R
  WHERE R.bid = 102
);
```

Key interpretation:

- The subquery result is treated as a (multi)set.
- IN checks membership of each outer tuple’s S.sid in that set.

Similarly, NOT IN for those who have not reserved a boat (example boat 103).

### Correlated subqueries: EXISTS

They show EXISTS and explain correlation:

- You can test whether a nested query returns any rows with EXISTS.
- If the nested query references outer-query attributes, it’s correlated and is conceptually recomputed for each outer tuple.

### Set-comparison operators: ANY / ALL (and SQLite portability warning)

They introduce op ANY and op ALL as additional forms, e.g. rating greater than some Popeye rating using > ANY (...).

But: SQLite doesn’t support ANY/ALL, repeating the “don’t trust everything SQLite does” portability warning.

### Views: named queries

They introduce:

```sql
CREATE VIEW view_name AS select_statement;
```

Uses they list:

- convenience/simpler development,
- often for security (present different views based on role),
- views aren’t necessarily stored as separate on-disk tables (not “materialized”), though materialized views also exist.

Example view counting reservations for red boats:

```sql
CREATE VIEW Redcount AS
SELECT B.bid, COUNT(*) AS scount
FROM Boats B, Reserves R
WHERE R.bid=B.bid AND B.color='red'
GROUP BY B.bid;
```

Then they query the view like a table (e.g., SELECT * FROM Redcount WHERE scount < 10;).

### CTEs (WITH): “view on the fly”

They present WITH as a common table expression syntax—essentially a temporary view:

```sql
WITH Redcount(bid, scount) AS (
  SELECT B.bid, COUNT(*)
  FROM Boats B, Reserves R
  WHERE R.bid = B.bid AND B.color = 'red'
  GROUP BY B.bid
)
SELECT * FROM Redcount
WHERE scount < 10;
```

They also show cascading multiple named subqueries inside one WITH (define Redcount, then define UnpopularReds based on it, then select from UnpopularReds).

---

## 11) “Real world” context + final summary

They close with a motivation section:

- SQL remains one of the most used and highly popular languages in industry.
- It’s so popular it has many dialects (and they reference US Bureau of Labor Statistics data).

Final summary slide:

- “You’ve now seen SQL—you are armed”
- SQL is declarative: say what you want, not how
- The class won’t cover building applications/data pipelines with SQL (they point to Data 100/101)
- They will cover translating SQL to algorithms and executing it—work of the RDBMS implementer
- This will be explored in projects 2–5.

---

If you want, I can also turn this deck into a study checklist (joins vs outer joins vs NULL logic vs set/bag ops vs subqueries/views/CTEs) and include a few practice prompts in the same Sailors/Boats/Reserves style.

# Lecture 3 - Disk, Buffers, and Files (1/28)

## 1) What the deck is trying to teach

The deck frames the course as focusing on building a DBMS (rather than building SQL-based apps or pipelines), and points students interested in the latter toward Data 101.

---

## 2) DBMS architecture: layered system view

A major theme is that DBMSs are organized in layers, where each layer abstracts the layer below to manage complexity while supporting performance assumptions.

### 2.1 SQL Client (top of the stack)

The deck opens by asking: How is a SQL query executed? and shows the SQL client sitting “above” the DBMS.

### 2.2 Parsing & Optimization layer

Purpose:

- Parse, check, and verify SQL, then
- translate it into an efficient relational query plan.

    A sample query is shown to illustrate that this layer reasons about SELECT/FROM/WHERE/GROUP BY structure.

### 2.3 Relational Operators layer

Purpose: execute the query plan by operating on records and files. The deck illustrates this with operators like heap scans, indexed scans, indexed joins, and group-by.

### 2.4 Files and Index Management layer

Purpose: organize tables and records as groups of pages in a logical file.

### 2.5 Buffer Management layer

Purpose: provide the illusion of operating in memory—i.e., make it seem like data is “in RAM” even though it lives on disk and must be brought in/out in pages.

### 2.6 Disk Space Management layer (lowest DBMS layer above the OS/filesystem)

Purpose: translate page requests into physical bytes on one or more devices.

### 2.7 Concurrency control & recovery (cross-cutting)

The deck flags concurrency control and recovery as two cross-cutting issues related to storage and memory management (i.e., they interact with multiple layers, not just one box).

---

## 3) Storage media: why disks shape DBMS design

### 3.1 Spinning disks and the basic disk API

The slides stress that many database systems were originally designed for magnetic “spinning” disks, with major implications:

- The disk interface is basically:
    - READ: transfer a “page” from disk → RAM
    - WRITE: transfer a “page” from RAM → disk
- These are very slow, so you must “plan carefully.”

    (They also emphasize “no random reads/writes” in this simplified model of disk behavior.)

### 3.2 Storage hierarchy (fast/small ↔ slow/big)

They show a classic hierarchy (registers → caches → RAM → SSD → disk) to emphasize that “currently used data” is typically kept in small/fast memory, while disk is large/slow.

### 3.3 Anatomy of a disk (why seeks hurt)

A disk has spinning platters, an arm assembly moving heads across tracks, and the set of tracks aligned under heads forms a cylinder.

An “analogy” slide (record player image) reinforces the “moving head + spinning medium” mental model.

### 3.4 What determines I/O time for a disk page

Time to read/write a disk block is broken into:

- seek time (move head to the right track): ~2–3ms avg
- rotational delay (wait for desired block to rotate under head): ~0–4ms at 15000 RPM
- transfer time (actually move bytes): ~0.25ms per 64KB page

    Key takeaway: reduce I/O cost by reducing seek + rotational delay.

### 3.5 Flash/SSD differences

SSDs are organized into “cells” (NAND) and allow random reads/writes, but with asymmetry:

- fine-grain reads (4–8KB)
- coarse-grain writes (1–2MB).

    They give indicative throughput numbers:

- 4KB random reads ~500MB/s (fast/predictable)
- 4KB random writes ~120MB/s (slower / “write is not!”)

    They attribute write difficulty to limited erase cycles (2k–3k before failure) and the need for wear leveling.

    They also state the class will mostly focus on spinning disks, and point elsewhere (EECS151) for more SSD detail.

---

## 4) Disk Space Management (DSM): the DBMS’s lowest storage layer

### 4.1 Purpose and responsibilities

Disk Space Management is presented as the lowest DBMS layer managing disk space, responsible for:

- mapping pages → disk locations
- loading pages from disk → memory
- saving pages back to disk and ensuring writes

    Higher layers ask it to:

- read/write a page
- allocate/de-allocate logical pages

### 4.2 Terminology: blocks vs pages

- Block = unit of transfer for disk I/O.
- They note “64KB–128KB is a good number today,” while the book uses 4KB.
- Page is a common synonym for “block,” though some texts use “page” to mean a RAM chunk.

    For this course, block and page are treated as synonyms.

### 4.3 Block-level storage principles (performance mindset)

Because the unit is a block/page of bytes, the design goal is to:

- read/write large sequential chunks,
- exploit the fact that “next” disk block is fastest,
- “amortize” seek delays (HDD) and write costs (SSD) by doing more useful work per I/O,
- predict future access patterns:
    - cache popular blocks,
    - prefetch likely-to-be-accessed blocks,
    - buffer writes to sequential blocks.

### 4.4 API abstraction: requesting pages, sequential scans, and nextPage()

They show pseudocode for scanning a table’s pages:

- page = getFirstPage("Sailors")
- process page, then call page.nextPage() until done.

    Key conceptual points:

- Physical details are hidden from upper layers.
- Upper layers may “safely” assume nextPage is fast.
- So sequential runs of pages are quick to scan (the system should make that assumption true as much as possible).

### 4.5 One implementation approach: build DSM over the OS filesystem

They describe implementing DSM “over the filesystem”:

- work with the OS to allocate one large “contiguous” file on an empty disk,
- assume sequential/nearby byte access is fast,
- note most filesystems already optimize layout for sequential access,
- and mention a DBMS “file” may span multiple filesystem files and even multiple disks/machines.

    A diagram then shows DSM mapping logical page requests onto big files spread across multiple file systems/disks.

### 4.6 DSM summary slide

DSM provides:

- an API to read/write pages,
- pages are the block-level unit of bytes on disk,
- it provides nextPage locality while abstracting filesystem/device details.

---

## 5) Disk representations inside a DBMS: files → pages → records

The deck shifts from “how to read/write pages” to “how DB tables are laid out.”

### 5.1 DB “file” abstraction for a table

For a single table:

- a DB FILE is a collection of pages, each page contains a collection of records.

    Higher layers want an API that supports:

- Reads:
    - fetch a particular record by record id
        - record id encodes a pointer: (pageID, location-on-page)
    - scan all records (optionally with conditions)
- Updates:
    - insert/delete/modify record

        And this abstraction can span multiple OS files or machines.

### 5.2 Many possible file organizations (preview)

They list common file structures:

- Unordered heap files (records placed arbitrarily)
- Clustered heap files (records/pages grouped meaningfully)
- Sorted files (strict sort order)
- Index files (B+ trees, linear hashing, etc.) that may contain records or pointers.

    They say they’ll focus on unordered heap files for now.

---

## 6) Unordered heap files: what they are and what you must track

### 6.1 Definition and key bookkeeping needs

Unordered heap file:

- records stored in no particular order (not the CS170 heap data structure),
- as the file grows/shrinks, pages are allocated/deallocated,
- to support record-level operations, the system must track:
    - which pages belong to the file,
    - free space on each page,
    - records on a page.

### 6.2 “Take 1”: heap file as a linked list (and why it’s bad)

They propose a naive design:

- one special header page,
- header page location stored in the catalog,
- each data page contains two “pointers” plus free space and data.

    Problem: to insert (e.g., “a 20 byte record”), you may have to traverse many pages just to find one with enough free space—costly in I/Os.

### 6.3 “Take 2”: a page directory (more realistic)

Improved design:

- a directory made of (possibly multiple) header pages.
- each directory entry stores:
    - a pointer to a data page
    - the number of free bytes on that page.

        Why it’s better:

- header pages are accessed often, so likely cached,
- one header page read reveals free space info for many pages,
- so finding a page for insertion requires far fewer page loads than a linked list.

    They mention further possible optimizations:

- compressing header pages,
- sorting directory entries by free space, etc., but with “diminishing returns.”

### 6.4 Heap-file summary

They summarize:

- table is encoded as a file (collection of pages),
- a page directory gives page locations and free space.

---

## 7) Page layout: how records live inside a page

A new section begins (“PAGE LAYOUT”).

### 7.1 Visual note: memory/disk is linear, slides show it as rectangles

They remind that data is stored in linear order (in memory or on disk), but diagrams “wrap” it into a rectangle for readability.

### 7.2 Page header metadata

A page typically has a header that may store metadata such as:

- number of records,
- free space,
- maybe next/last pointers to other pages,
- bitmaps, slot tables (to be motivated later).

### 7.3 Design choices the DBMS must make

They present options:

- record length: fixed vs variable
- layout: packed vs unpacked

    And two core questions:

- How do we identify each record?
- How do we add/delete records?

---

## 8) Fixed-length records, packed: simple but painful for deletes

### 8.1 Packed layout and record identification

If records are fixed-length and packed densely:

- record id can be (pageId, record number in page),
- you can compute byte offset quickly:
    - offset = header + (record size) × (n − 1)

        Insert is easy: “just append.”

### 8.2 The delete problem: holes → reorganization → record id changes

They walk through deleting “(Page 2, Record 3)”:

- deletion creates free space “in the middle,” so you “need to reorg.”

    A key consequence:

- after reorganization/compaction, record numbers shift;
- the record id of “(Page 2, Record 4)” might need to become “(Page 2, Record 3).”
- thus record ids need updating, which can be expensive if those ids are referenced elsewhere (e.g., in other files).

---

## 9) Fixed-length records, unpacked: bitmap slots avoid reorg

### 9.1 Bitmap slots and stable IDs

In an unpacked design:

- a bitmap denotes which “slots” contain records,
- record id becomes (pageId, slotId),
- insert: find the first empty slot in the bitmap.

### 9.2 Delete is cheap and doesn’t disturb others

Delete: simply clear the bit.

- No reorganization needed,
- small overhead of the bitmap, but it can be compact.

---

## 10) Variable-length records: why packed is even worse, and the “slotted page” solution

### 10.1 Motivation: variable-length + unpacked raises new questions

They argue packed isn’t great (even for fixed-length), so consider variable-length records in an unpacked world:

- How do we know where each record begins (map record id → location)?
- What happens on insert/delete?

### 10.2 Step 1: move metadata to a footer

They first propose relocating metadata to a footer, hinting it will become handy.

### 10.3 Slotted page structure (core idea)

They introduce the slotted page:

- a slot directory in the footer,
- a free space pointer,
- for each slot: the length and a pointer to the beginning of the record,
- slots are filled from the end,
- record ID = location in slot table (counting from the right).

### 10.4 Delete in a slotted page (keeps other record IDs stable)

To delete (Page 2, Record 4):

- set the 4th slot directory pointer to null,
- this doesn’t affect pointers to other records:
    - no internal reorg required for correctness,
    - no updating of external pointers (stable record IDs).

### 10.5 Insert in a slotted page (multi-step process)

They break insertion into explicit steps:

1. place the record in the page’s free space
2. create a pointer/length pair in the next open slot in the slot directory
3. update the free space pointer

Then they ask about fragmentation: inserts/deletes can leave scattered free space.

Resolution: periodically reorganize (pack) data on the page to defragment.

### 10.6 Slotted page summary + why it’s used broadly

They conclude:

- DBMSs typically use slotted pages,
- good for both variable- and fixed-length records,
- and even fixed-length records benefit because they often contain NULL fields, which can be “squashed” (store only non-NULL values and indicate presence with flags), avoiding storing full attribute widths unnecessarily—though if you truly have only non-NULL fixed fields, a pure fixed-length format can still be worth it.

---

## 11) Record formats: how a single record is laid out internally

A final section zooms into the bytes inside each record.

### 11.1 Goals

After discussing how records fit into pages, they ask how to store each record:

- goal 1: fast access to fields
- goal 2: keep records compact
- easy case: fixed-length fields
- interesting case: variable-length fields

### 11.2 Fixed-length field record format

- Finding the i’th field is fast: do it by arithmetic (offset calculation).
- Compactness:
    - if all fields are not-null, there isn’t a “good way” to compact further,
    - otherwise you can borrow variable-length techniques (coming next).

### 11.3 Variable-length field record format: why naive ideas are bad

They discuss two naive approaches:

1. Padding to a max size (turn variable into fixed):
    - either reserve space for the largest possible string (wasteful), or
    - constantly rearrange when a string grows (inefficient).
1. Delimiters (like commas):
    - hard to find fields efficiently,
    - and what if strings themselves contain commas?

They show “wasted space” examples for padded storage.

### 11.4 The standard solution: a record header

Solution: introduce a record header that enables:

- easy access to fields,
- near-compact storage (modulo header overhead),
- and it can also squash fixed-length schemas with many NULLs (store presence/offset info instead of full null-filled fields).

    They illustrate a record split into a header plus variable-length field data.

### 11.5 Big-picture “overview of representations”

They summarize the whole chain:

- a table → records,
- records stored in pages (often slotted-page),
- pages grouped into files (with directories/metadata).

### 11.6 Files summary slide (what you should remember)

Key summary bullets:

- DBMS “file” contains pages, with records inside pages,
- heap files are unordered records organized with directories,
- page layouts:
    - fixed-length packed and unpacked,
    - variable-length records typically via slotted pages (with intra-page reorg),
- variable-length record formats allow direct access to i’th field and null values.

---

## 12) “Real world” notes

- To reduce the cost of bringing data from disk, some DBMSs are designed to be in-memory only.
- For disk-based DBMSs, slotted pages are widely used, and the slide references real systems like Postgres/MySQL page layouts.

# Lecture 4 - Cost Models and Indexes (2/2)

## 1) Where this lecture sits in the DBMS stack (and why it matters)

Early on, the deck re-shows the DBMS architecture diagram and marks the course’s current position: you’ve already covered some layers, you’ll “visit” others, and “we are here” around Files and Index Management / Disk Space Management. This frames the lecture as being about how data is physically organized and how that affects performance.

---

## 2) Quick recall: Disk Space Manager and file organizations

### 2.1 Disk Space Manager recap: the low-level API is just READ/WRITE

The slides remind you that the Disk Space Manager exposes essentially only READ and WRITE operations upward, and those are used to implement everything else:

- insert / delete / modify record
- fetch a record by a record id, where the record id is a pointer encoding (pageID, location within page)
- scan all records, possibly with conditions

### 2.2 Many file organizations exist, each good for some workloads

The deck stresses a theme of DBMS design: multiple alternatives exist and none dominates for all workloads. It highlights:

- Heap files: good when typical access is a full scan of all records
- Sorted files: best when you need results in order or you need ranges
- Clustered files & indexes: group data into blocks to enable fast lookup and efficient modifications

This motivates the core goal for the day: quantitatively compare these choices under a query workload so you can pick the best storage scheme.

---

## 3) Why “Big-O” isn’t enough: you need cost models

The lecture explicitly says:

- “Big O analysis is not good enough”
- cost differs by operation (scan vs lookup vs insert vs delete)
- this is a core DBMS idea used everywhere from “classical” DBMSs (e.g., mysql) to startups

### 3.1 Cost model overview: disciplined simplification for “big picture” estimates

They describe cost modeling as:

- aiming for big-picture estimates of data access cost
- simplifying aggressively for insight (not perfect predictions), but with discipline:
    - state assumptions clearly
    - then estimate in a principled way
- and reiterate: constants matter; you can’t pick the fastest scheme without an estimate (foundation for query optimization)

### 3.2 “Cost” as a general systems idea + DBMS cost metric

They compare “cost” notions across systems:

- OS: jobs completed per time
- compilers: runtime/memory of compiled program
- networking: packets per time
- architecture: instructions per time

    For DBMS: cost relates to query time / throughput, but because hardware differs in read/write times, they abstract it into a hardware-neutral measure: number of I/O operations (“IOs”). If you need time, multiply IOs by a hardware-dependent time per operation.

---

## 4) The simplified cost model used in this lecture (variables + assumptions)

### 4.1 Key variables

The analysis uses:

- B = number of data blocks/pages in the file
- R = number of records per block
- D = average time to read/write one disk block

The slides emphasize average-case analysis under uniform random workloads (not worst-case-only).

### 4.2 What they intentionally ignore (to keep the model simple)

For now they ignore:

- sequential vs random I/O
- prefetching and cache eviction costs
- CPU costs after data is in memory
- reading/writing header pages for heap files

They also remind: to operate on data, it must be brought into memory (and sometimes written back), and both cost I/O.

### 4.3 More workload assumptions for the “toy” analysis

They assume:

- single-record insert and delete
- equality selection finds exactly one match
- heap file inserts always append to end
- sorted files are packed/compacted after deletions (no holes) and sorted by the search key

They include an “extra challenge” slide encouraging you to question the assumptions and rework the analysis—good practice for tests and ideas.

---

## 5) Concrete running picture: heap vs sorted file

They use a small example where “records are just integers,” and show:

- a heap file with records scattered across pages (unsorted)
- a sorted file where records are in increasing order across pages

For illustration they set:

- B = 5 blocks
- R = 2 records per block
- D = 5ms per block I/O

---

## 6) Cost of core operations: scan, equality search, range search, insert, delete

The deck walks through each operation and builds formulas (in IO/time units). The key idea: heap vs sorted wins depend on the operation/workload.

### 6.1 Scan all records

A scan touches every block, regardless of heap or sorted layout.

- Pages touched: B
- Cost: B · D for both heap and sorted

This becomes the first filled-in row of their comparison table.

---

### 6.2 Equality search (exactly one matching record)

#### Heap file equality search: expected ~B/2 page reads

They illustrate “Find Record 8” in a heap file and do an average-case expectation:

- probability key is on page i: P(i)=1/B
- pages touched if it’s on page i: T(i)=i

    Expected pages touched becomes approximately B/2.

So equality search cost for heap is:

- 0.5 · B · D

#### Sorted file equality search: binary search cost

For sorted files, they use binary search:

- worst-case pages touched: log₂(B)
- then they derive an average-case expected reads expression that still simplifies to essentially log₂(B) reads (plus lower-order terms).

So equality search cost for sorted is:

- (log₂ B) · D

They summarize these as the “Equality Search Cost” row:

- heap: 0.5·B·D
- sorted: (log₂B)·D

---

### 6.3 Range search (e.g., find all records between 7 and 9)

#### Heap file range search: you still have to touch everything

They state that for a heap file, range search will always touch all blocks (because qualifying records could be anywhere).

So range search cost for heap is:

- B · D

#### Sorted file range search: find the start, then scan right

For a sorted file, they describe a two-phase idea:

1. “Find beginning of range” (binary search-ish)
2. “Scan right” across the subsequent pages containing the rest of the range

They express the total sorted range-search cost as:

- ((log₂ B) + pages) · D

    where “pages” is the number of pages covered by the returned range.

---

### 6.4 Insert (single record)

They give a concrete example “insert 4.5”.

#### Heap file insert: append to end → 2·D

Heap insert rule (by assumption): append to end of file.

They say cost = 2·D and ask “Why 2?”

The next slide answers: “Read last page, append, write. Total cost = 2·D.”

So heap insert cost:

- 2 · D

#### Sorted file insert: find location + shift data → (log₂B + B)·D

For sorted files, they break insert into parts:

1. find insertion location: cost (log₂B)·D
2. insert and shift the rest of the file. Under a simplifying assumption “half of file shifted,” they compute shifting cost as:
    - (B/2) · 2 · D = B · D

        Total sorted insert:

- (log₂B)·D + B·D = ((log₂B) + B) · D

And they record this in the insert row of the cost table:

- sorted insert: ((log₂B) + B)·D

---

### 6.5 Delete (single record)

They use “delete 4.5” as the worked example.

#### Heap file delete: find record (≈B/2) + modify page (+1)

Heap delete average case:

- find the record: about B/2 reads (from earlier equality search intuition)
- then delete record from the page
- cost = (B/2 + 1) · D, with “Why +1?” (because after finding/reading the page, you still need an additional I/O to write the modified page back in this simplified read/write accounting).

So heap delete cost:

- (0.5·B + 1) · D

#### Sorted file delete: find location + shift to keep packed → (log₂B + B)·D

For sorted files they say:

1. find location: log₂B
2. delete creates a “gap”
3. because sorted file is assumed “packed,” you read the rest into memory, shift, and write back:
    - “2 · (B/2) = B” (I/Os worth of shifting)

        Total sorted delete:

- (log₂B)·D + B·D = ((log₂B) + B) · D

And they record this in the final table.

---

## 7) Final “complete cost” comparison (what you should remember)

The deck consolidates everything into one comparison table:

- Scan all records: heap B·D ; sorted B·D
- Equality search: heap 0.5·B·D ; sorted (log₂B)·D
- Range search: heap B·D ; sorted ((log₂B)+pages)·D
- Insert: heap 2·D ; sorted ((log₂B)+B)·D
- Delete: heap (0.5·B+1)·D ; sorted ((log₂B)+B)·D

They then ask the key interpretive question: “Is one always better than the other?” (Answer implied: no—depends on workload mix.)

And the next slide transitions: “Can we do better? Indexes!”

---

![Image.png](%5BCS186%5D%20Lectures%20+%20Notes.assets/Image.png)

## 8) Motivation for indexes: faster lookups by value (but must be efficient)

A transition slide says: “Wouldn’t it be nice… if we could look things up by value? But… efficiency?” and includes a quote about looking through the entire catalog if it’s not in the index (Sears, Roebuck, 1897).

They connect indexes to data structures you’ve seen in memory (search trees, hash tables), but emphasize a DBMS needs disk-based data structures that are paginated (built out of disk pages).

---

## 9) What an index is (definition + key components)

### 9.1 Definition (high level)

An index is a data structure enabling fast lookup and modification of data entries by a search key.

### 9.2 Lookup operations supported

The slides note lookup might support different query types:

- equality
- 1-D range
- 2-D region
- etc.

### 9.3 Search key

A search key is any subset of columns in the relation, and it does not need to be unique (so you can index non-unique attributes). Examples given: (firstname) or (firstname, lastname).

### 9.4 Data entries (what’s stored in the index)

They define “data entries” as the items stored in the index and assume (for now) that each entry is a pair:

- (k, recordId)

    i.e., key value plus a pointer (recordId) to the actual record in a heap file (generalizable later).

### 9.5 Modification requirement

Indexes should also support fast insert and delete (not just lookup).

### 9.6 Many index types exist

They list several families: B+-Tree, Hash, R-Tree, GiST, … and reiterate indexes can be built on non-unique columns.

---

## 10) “Real world” connection: Postgres internals and EXPLAIN

The last section shows how these ideas appear in real systems:

- Postgres “access method” abstraction (format used to store data), alongside a snippet of Postgres source code.
- Postgres EXPLAIN output, emphasizing that query planners display a plan (seq scan, index scan, join choices, etc.) and include estimated execution cost, which is basically the planner’s guess derived from cost modeling.

---

## 11) Summary / forward look

The final slide summarizes:

- we build cost models to estimate costs of data operations
- we compared heap vs sorted file costs (and average case matters)
- indexes speed up lookups, and there are many ways to build them
- next topic: B+ trees

---

# Lecture 5 - B+ Trees (2/4)

## 1) Recap: why we want indexes (cost model motivation)

The deck begins by recalling the simple I/O cost model from the previous lecture:

- B = number of data blocks (pages)
- R = number of records per block
- D = average time to read/write one disk block

It repeats the “heap vs sorted file” cost table (in # of I/Os), highlighting the major tradeoff:

- Heap files are cheap to insert (≈2·D), but expensive for equality search (≈0.5·B·D).
- Sorted files improve equality search (≈log₂(B)·D) and range search, but inserts/deletes become expensive due to shifting (≈(log₂B + B)·D).

    This sets up the question: can we do better? → indexes.

---

## 2) Recap: what an index is, and today’s goal

The deck restates the definition:

- An index is a data structure that enables fast lookup and modification of data entries by a search key.

    It also highlights practical desiderata:

- potentially “store tuples in the index”
- support fast insert and fast delete
- indexes can be created on non-unique columns too

Today’s central question is explicitly:

- How do we design an index data structure that is I/O efficient?

---

## 3) A “simple idea” and why it’s not good enough

### 3.1 Naive approach: keep the data sorted and binary-search it

The deck proposes an intuitive plan:

1. Sort the heap file (and leave some space in pages)
2. Use binary search over the sorted file → log₂(B) pages read

But it lists key problems:

- Maintenance is painful as records are inserted/deleted: in the worst case you may need to update all B blocks (moving many records/pages).
- Binary search over pages has “fan-out of 2,” causing a deep tree → lots of I/Os.
- Searching forces you to examine entire records just to compare keys, which is wasteful.
- You’d rather search a much smaller structure containing only keys: prefer log₂(K) where K ≪ B.

(Visually, the slide uses a toy record layout to show how inserts disrupt a “nearly sorted” file and why “leave space” isn’t a full solution.)

---

## 4) Fix attempt #1: separate “key lookup pages” from data pages

To avoid sorting the whole heap file, the deck suggests:

- keep separate, compact key lookup pages, laid out sequentially
- maintain a key → recordID mapping (they flag they will revisit details later)
- no need to sort the heap file; only sort the key lookup pages
- binary search the lookup pages instead of all data pages

But two issues remain:

- You still effectively have fanout ≈ 2 (binary search), so the structure is still deep → many I/Os.
- Maintaining sorted lookup pages is still painful: worst case, you may update K pages (where K is pages storing keys).

---

## 5) Fix attempt #2: “repeat the process” → the B+ tree idea (high fanout)

The next step is: build lookup pages for the lookup pages, and then lookup pages for those, and so on—creating multiple levels.

Crucially, the deck says we should set fanout ≫ 2. That is “essentially the idea behind B+ Trees.”

They also hint that the pointers in the structure will be useful later.

---

## 6) Enter the B+ tree (formal properties and why it’s called “B+”)

The deck defines a B+ tree as a:

- dynamic tree index
- always balanced
- high fanout
- supports efficient insertion & deletion

Why the “+”?

- It’s a B-tree variant where keys and data entries (tuples) are stored separately, with tuples (or pointers to tuples) stored in leaves only.

    This layout also helps with range search.

---

## 7) How to interpret an interior node (routing by key ranges)

A key semantic rule is given for interior nodes:

- A node with entries like (..., (K_L, P_L), (K_R, P_R), ...) means:
    - All tuples with keys in the range K_L ≤ K < K_R are found in the subtree pointed to by P_L.

        This is the “routing logic” that lets you descend from root → leaf to locate keys.

---

## 8) B+ tree structural invariants (occupancy/order and why lookups are bounded)

### 8.1 Occupancy invariant (the “order” d)

The deck emphasizes that nodes must obey an occupancy invariant, which is what bounds lookup cost:

- Each interior node is full beyond a certain minimum; commonly at least half full.
- The minimum occupancy is called d, the order of the tree.
- In the pictured example, max entries = 4, so d = 2.
- Guarantee: d ≤ (# entries per node) ≤ 2d (so in the example: 2 ≤ entries ≤ 4).
- The root does not need to obey the same minimum occupancy rule.
- The same “at least half full” idea also applies to leaf nodes (d may differ, though in the example it’s the same).

### 8.2 Leaves + sibling pointers (for sequential/range access)

A second property is stated:

- Leaves need not be stored in sorted physical order (though often they are).
- Next/prev pointers help examine leaves in sequence, which becomes useful for range scans.

---

## 9) Why B+ trees scale so well (fanout and height)

The deck works through capacity examples to show how high fanout keeps the tree shallow.

### 9.1 Small example (fanout 5, max leaf entries 4)

- If max entries = 4, then fanout = 5 pointers.
- Height 1 capacity: 5 (root pointers) × 4 (leaf slots) = 20 records.
- Height 3 capacity: 5 × 5 × 5 × 4 = 5^3 × 4 = 500 records.

### 9.2 Back-of-the-envelope “realistic” scaling

They then do a “sloppy” estimate with larger pages:

- Suppose 128KB pages and ~40B per (value, pointer) pair.
- Then max entries ≈ 128KB / 40B ≈ 3000, fanout ≈ 3000+1 ≈ 3000.
- If ~2/3 full on average, average entries/fanout ≈ 2000.
- Capacity:
    - Height 1: 2000 × 2000 = 4,000,000 records
    - Height 2: 2000 × 2000 × 2000 = 8,000,000,000 records

        Core takeaway: even depth 3-ish means you can index massive numbers of records.

---

## 10) Searching the B+ tree (equality lookup + fetching data)

### 10.1 Search procedure

The search algorithm is described as:

- At each node, find the split (via binary search over the node’s keys),
- follow the pointer to the next node,
- repeat until you reach the leaf.

    They note it’s “very similar to binary trees,” except each node has many keys/pointers (high fanout).

### 10.2 Example: find key 27, then fetch the tuple via recordID

The slides walk through “Find 27” by descending root → interior → leaf and locating 27* in the leaf.

Then they show that the leaf stores key → pointer-to-record (recordID), which is used to fetch the actual record from the data pages.

---

## 11) Range search: why leaf “next” pointers matter

For “Find keys ≥ 27” (or generally values in [a, b]), the deck describes:

1. Find 27 as usual (descend the tree once),
2. Then traverse leaf pages using next pointers to scan subsequent keys.

Benefit: you don’t need to go back up the tree for each next key, which saves I/Os—this is the big range-scan win of B+ trees.

---

## 12) Insertion into a B+ tree (worked examples + key ideas)

The deck uses two insertion storylines: one where the leaf has space, and one where it doesn’t.

### 12.1 Inserting when the leaf has room (example: insert 26*)

They show:

- Find the correct leaf for 26*
- If there is room, add the entry
- Then sort the leaf page by key (maintain leaf key order)

### 12.2 Inserting when the leaf is full (example: insert 8*) → split leaf

They walk through the more important case:

- Find the correct leaf for 8*
- If there isn’t room, split the leaf
- Redistribute entries evenly across the old and new leaf
- Fix the leaf-level next/prev pointers after the split

At this stage, the slides note something is still wrong: the new leaf is effectively an “orphan” unless the parent is updated to point to it.

### 12.3 “Copy up” the middle key from the leaf to the parent

To make the new leaf reachable:

- Copy up (from the leaf) the (formerly) middle key and a pointer to the orphan leaf into the parent—this is needed for routing to that new leaf.

### 12.4 If the parent is full: split parent (recursive splits)

If copying the new separator key into the parent would overflow it:

- Parent would have 2d+1 entries (too many), so you must recursively split index nodes.
- In splitting an index node, you redistribute the rightmost d+1 keys.

If recursion causes the root to overflow:

- the deck illustrates a situation leading to “two roots” temporarily, then fixes it by creating a new root.

### 12.5 Root grows up (rare): create a new root and push up a middle key

To handle root overflow:

- Create a new root
- Push up (from an interior node) the (formerly) middle key (and associated pointer) into that new root.

    They emphasize the net effect:

- After the split, you get d keys on the left and right, so the occupancy invariant is satisfied, and the tree remains balanced.
- Creating a new root increases depth, but the slides call this rare.

### 12.6 Critical concept: “copy up” vs “push up”

The deck explicitly contrasts these two actions:

- Leaf entry is copied up (example key 5): you can’t lose the original key because all keys must be in leaves in a B+ tree.
- Index entry is pushed up (example key 17): once pushed, you don’t need the old copy for routing the same way.

---

## 13) Insert algorithm sketch (the “official” high-level steps)

They provide an algorithm outline:

1. Find the correct leaf L.
2. Put the data entry into L.
    - If L has space, done.
    - Else split L into L and new leaf L2, redistribute evenly, copy up the middle key (and pointer to L2), then insert an index entry pointing to L2 into L’s parent.

They add that insertion can recurse:

- Splitting an index node redistributes evenly but pushes up the middle key (and pointer to the new index node), contrasting with leaf splits.
- Splits “grow” the tree: first wider near the bottom; worst case add a new level with a new root.
- This is what ensures balance and gives the logarithmic guarantee.

---

## 14) Deletion (intentionally skipped) + real-world note

The deck says they will skip deletion details in lecture. In practice, they claim many systems often don’t enforce the occupancy invariant during deletion:

- “just delete leaf entries and leave space”
- if inserts arrive later, great—space is reused
- if a page becomes completely empty, it can be deleted
- parent might become underfull; they say that’s OK
- you don’t need to delete inner pages even if empty since they’re only used for lookups
- they still claim attractive guarantees in terms of log base fanout over total inserts
- textbook covers rebalancing/merging-on-delete algorithms

---

## 15) Bulk loading B+ trees (building an index from scratch)

### 15.1 Why repeated insert is inefficient for building from scratch

If you build an index on a large table by calling insert repeatedly, the deck says no, because:

- you constantly need to search from the root
- you modify random pages → poor cache efficiency
- leaves end up poorly utilized (often half-empty)

### 15.2 Smarter bulk loading procedure

They propose a better approach:

- Sort input records by key (1*, 2*, 3*, …) and note you’ll learn a good disk-based sort soon
- Fill leaf pages to a fill factor > d (example: ~¾)
- Update the parent until full, then create a new sibling and copy over half (similar to index-node split logic)
- They emphasize that the lower-left part of the tree becomes “never touched again,” and the occupancy invariant is maintained (leaves filled beyond d, internal nodes via split procedure).

### 15.3 Benefits of bulk loading (why it wins)

They list explicit benefits:

- better cache utilization than random-location insertion
- better utilization of leaf nodes → shallower tree
- leaf pages laid out more sequentially

---

## 16) Real-world connection and final summary

They briefly connect to practice via Postgres EXPLAIN, emphasizing that disk page fetches correspond to “# IOs.”

Final summary points:

- B+ tree is a powerful dynamic indexing structure
- inserts/deletes keep it height-balanced with log_F(N)-style cost (fanout F)
- high fanout means height is rarely more than 3 or 4
- higher levels often stay in cache, avoiding expensive disk I/O
- “almost always better than maintaining a sorted file”
- widely used in DBMSs
- bulk loading can be much faster than repeated inserts for building an index on a large dataset

---

# Lecture 6 - B+ Trees and Costs (2/9)

## 1) What this lecture is trying to do

The deck starts from the fact that you’ve already introduced the B+ tree, and today’s goals are to:

1. discuss different ways to organize B+ trees,
2. show how to use trees for queries, and
3. compute I/O costs for tree operations.

It explicitly “connects back” to the storage layer: previously you saw a B+ tree pointing to unordered pages in a heap file, but that’s not the only design. The lecture will vary two things:

- the B+ tree leaf nodes (the “interface” between the index and the data), and
- the heap file organization for the actual data.

---

## 2) How B+ tree leaves can store “data entries”: three alternatives

The deck says these “leaf alternatives” also apply broadly to other index types (not just B+ trees), and the textbook uses the same numbering.

### Alternative 1: By Value (store the full records in the leaves)

- Leaf pages store records directly, so there is no need to follow pointers from the index into a separate heap file.

    The slide’s picture shows leaf entries containing tuples like (2, Joe), (3, Jim), (5, Kay)… rather than record IDs.

Implication: This can make lookups fast (you land on the leaf and already have the tuple), but it can create issues if you want multiple indexes (see “replication” below).

### Alternative 2: By Reference Pairs (key → single recordId)

- For each key k, store the recordId of the matching data record as a pair:

    each leaf entry is <k, recordId>.

- They define recordId = [page id, slot id] (i.e., a direct pointer into a page + slot within that page).

    The slide depicts an index leaf storing entries like (2, [1,1]), (3, [1,2]), etc., pointing into the heap file’s pages.

This is the “we saw this previously” design: the index stores pointers, not full tuples.

### Alternative 3: By Reference List (key → list of recordIds)

- For each key k, store all matching recordIds in a list:

    each leaf entry is <k, {list of rids of matching data records}>.

- The deck says Alternative 3 is more compact than Alternative 2 in settings with many duplicates.
- But very large rid lists can span multiple blocks and require extra bookkeeping to manage that storage.
- It handles non-unique search keys directly by grouping all rids for the same key.

---

## 3) “By value” vs “by reference”: why replication is a problem

The deck points out that Alternatives 2 and 3 are both “by reference” designs.

A key motivation they give: if you want to support multiple indexes per table, you basically need by-reference, because otherwise you’d be replicating entire tuples into multiple index structures.

They ask “Why is replicating a problem?” and answer: replication makes updates more complex because you must ensure all copies stay in sync.

---

## 4) Clustered vs unclustered indexes (and why it changes performance)

Now the deck shifts from “what do leaves store?” to “how is the heap file arranged relative to the index?”

### Definitions and key idea

- By-reference indexes (Alt 2 and 3) can be either clustered or unclustered.
- They emphasize this is really a property of the heap file associated with the index.

Clustered index:

- The heap file’s records are kept mostly ordered according to the index’s search key order.
- The order does not have to be perfect; it’s framed as a performance hint.
- The deck stresses that the cost of retrieving data through an index can vary greatly depending on whether the index is clustered.

They also add an explicit note that this “clustering” has nothing to do with ML clustering (grouping nearby items in high-dimensional space / networks).

### How you build a clustered index (visual sequence)

Across multiple visualization slides, they describe the clustered construction approach:

- First sort the heap file,
- leave some free space on each block for future inserts,
- then try to respect that order “as much as possible.”

    In an unclustered index, there’s no such restriction.

The deck shows that for a range request (“want records in this key range”), clustered organization might touch fewer heap pages (example: “3 heap file pages vs. 5 pages”), whereas unclustered can be arbitrarily bad.

They also note practical drift:

- blocks at the end of the file may be needed for inserts, and
- the record order becomes “close to,” but not identical to the original sort order.

### Pros and cons of clustered indexes

Pros

- More efficient for range searches due to locality benefits like sequential disk access and prefetching.

Cons

- More expensive to maintain.
- If you don’t maintain it, after many inserts it tends to become closer to unclustered.
- Maintaining it requires periodically updating heap file order, either:
    - on the fly (more expensive per update, but good lookup performance), or
    - lazily (cheaper updates, but lookup performance can degrade).
- To reduce maintenance cost, the heap file is often only packed to about 2/3 full (or another fraction < 1) to leave room for inserts.

---

## 5) Using B+ trees for queries: what kinds of selection they support

The deck narrows focus to “traditional” selection predicates:

- Basic selection looks like <key> <op> <constant>.
- Equality selections use op =.
- Range selections use operators like <, >, <=, >=, BETWEEN.
- B+ trees support both equality and range.

    They mention other selection types (regex, spatial, etc.) but say they’ll focus on equality/range.

---

## 6) Composite search keys and lexicographic ordering (order matters!)

A major conceptual point: you can index on any ordered subset of columns, and the order matters because it determines which queries are supported.

For an ordered index (like a B+ tree), keys are ordered lexicographically by the search key columns:

- sort by the 1st column,
- break ties by the 2nd,
- then the 3rd, etc.

Example given: a table ordered by <Age, Salary> is ordered by Age first; for equal Age, by Salary.

(Their end-of-deck summary also flags “search key prefixes” as important: lexicographic ordering is what makes “prefix” queries—constraints on the first key columns—naturally index-friendly.)

---

## 7) Course logistics / announcement slide

They announce Project 2:

- you will implement your B+ tree,
- lots of skeleton code with small pieces to fill in,
- later projects are more open-ended,
- past students averaged 15–20 hours, and the due date is set to 2/19.

---

## 8) B+ tree cost model: assumptions, then operation costs

This section is explicitly about computing I/O costs for B+ tree operations.

### 8.1 Recall: baseline heap vs sorted file operation costs

The deck repeats the earlier cost table (in terms of B, R, D) and emphasizes:

- we care about the average case, and
- both reads and writes cost I/Os.

### 8.2 Index assumptions for the cost analysis

For the B+ tree cost model, they assume:

- Store data by reference (Alternative 2).
- Use a clustered index, with heap pages only 2/3 full (space reserved for insertion).
- The clustered heap file is initially sorted.
- Tree internal node fan-out F is large: a page contains many <key, pointer> pairs, on the order of O(R) where R is records per block.
- Assume a static index (no insert/update/delete during the analysis).

They also introduce variables used for index costs:

- F = average internal-node fanout,
- E = average # of data entries per leaf.

---

## 9) Cost of operations with a clustered B+ tree index

### 9.1 Scan all records (clustered heap is only 2/3 full)

They ask: “Do we need an index to scan all records?” Answer: No.

Because pages are only 2/3 full, scanning all records needs more pages than the “B pages at 100% full” baseline, giving cost:

- Scan cost = (3/2) · B · D

This becomes the “Scan all records” row for the clustered index.

---

### 9.2 Equality search (find one record with key = constant)

They break equality lookup into two steps:

1. Search the index to find the relevant page + record-id,
2. Fetch the record-id from the heap file.

Index search I/Os

- I/Os for index search = height of index + 1 = log_F(# of leaves) + 1.
- They substitute # leaves = (B·R)/E (since B·R is total records, and E entries per leaf).
- The +1 is to account for reading the root.

    They illustrate with an example: if F = 4 and BR/E = 16 leaves, the height is log_4(16)=2 but total index I/O is 3 (root → intermediate → leaf).

Heap fetch I/Os

- Looking up the record by record-id costs 1 I/O, since record-id is <page, slot #>.

Total equality lookup cost

Putting it together:

- total cost = (log_F(BR/E) + 2) · D

    And the completed table records clustered-index equality search as (log_F(BR/E) + 2)·D.

---

### 9.3 Range search (find records with keys between a and b)

They consider “Find records with keys between 3 and 7” and use three steps:

1. Search index to find the first leaf page to read,
2. Scan index leaf pages to determine which heap pages to read,
3. Read the corresponding records from the heap file.

They give I/O estimates:

- Step 1: log_F(BR/E) + 1 I/Os.
- Step 3: (3/2) * #pages, where #pages is the number of heap pages storing the records in the key range.
- Step 2: they over-approximate as also (3/2) * #pages.

They combine these and correct for double-counting the first leaf page (hence -1), simplifying to:

- Range cost = (log_F(BR/E) + 3·pages) · D

    And the table records clustered-index range search as (log_F(BR/E) + 3*pages)·D.

---

### 9.4 Insert (insert one record with key 4.5)

They use three steps:

1. Search index to find heap file page to modify
2. Read that page and modify in memory
3. Write back the modified index leaf and heap page

I/O breakdown:

- Step 1: log_F(BR/E) + 1
- Step 2: 1
- Step 3: 2 (1 for the index leaf, 1 for the heap page)

Total:

- Insert cost = (log_F(BR/E) + 4) · D

    And it appears in the final table as (log_F(BR/E)+4)*D.

---

### 9.5 Delete

The deck’s final cost table gives clustered-index delete as:

- Delete cost = (log_F(BR/E) + 4) · D

---

## 10) Big-O summary (and why it’s not the whole story)

They compress the above into Big-O forms:

- Scan: O(B) for heap, sorted, clustered index
- Equality: O(B) heap vs O(log₂B) sorted vs O(log_F B) clustered index
- Range: O(B) heap vs O(log₂B) sorted vs O(log_F B) clustered index
- Insert: O(1) heap vs O(B) sorted vs O(log_F B) clustered index
- Delete: O(B) heap/sorted vs O(log_F B) clustered index

But then they immediately emphasize: constant factors matter.

### “Constant factors matter!” slide

They propose a rule-of-thumb: on HDDs, you might do 100 sequential I/Os in the time of 1 random I/O.

So a B+ tree lookup only beats a full scan if the lookup is very selective—they suggest ideally visiting < ~1% of pages.

Two ways to make that happen:

1. Use a clustered index, so many reads become sequential/local.
2. Use an SSD, where random vs sequential reads have similar cost.

---

## 11) Real-world note

They close the “practicality loop” by noting:

- all major DBMS vendors support B+ trees (Postgres, MySQL, Oracle, SQLServer, even SQLite), and
- file systems use B+ trees to store file metadata.

---

## 12) Final summary slides (what you’re expected to retain)

The deck explicitly lists the takeaways:

### Query structure / keys

- understand composite search keys,
- lexicographic order and search key prefixes.

### Data storage / entries

- data entries alternatives:
    - Alt 1 (tuples),
    - Alt 2 (recordIds),
    - Alt 3 (lists of recordIds).
- clustered vs unclustered applies to only Alt 2 & 3 (the by-reference designs).

### Additional notes they flag for later / refinements

- variable-length key refinements,
- fill factors for variable-length keys,
- B+ tree cost model: great big-O, but don’t forget random-I/O constants,
- scans are hard to beat unless the lookup is very selective,
- indexes beyond B+ trees for more complex searches.

# Lecture 7 - Spatial Indexes (2/11)

## 1) Title and big-picture motivation: why “spatial indexes” now?

The deck opens by explaining that so far, the class has focused on B+ trees, where the search key is one column or a composite of multiple columns—and that not all queries can effectively use a B+ tree. The motivating question is: Is there an index structure where both types of queries can use?

### 1.1 The “composite key” limitation example (birthyear, weight)

One slide frames the issue with an index on people with key (birthyear, weight) and asks which queries can be sped up. The point is that B+ trees support lookups well when predicates match the lexicographic structure of the key (i.e., you can use the index well when your query constrains the prefix of the key). A query that only constrains the second attribute (e.g., only weight) generally doesn’t line up with the tree’s ordering.

---

## 2) Motivating applications of “spatial” (multi-dimensional) search

The deck motivates multi-dimensional indexing using two concrete domains.

### 2.1 Astronomy: points in (x, y) space

You have a map of stars with x,y coordinates, and you want to support:

- Equality search: does a given (x,y) contain a star?
- Range search: how many stars are inside a rectangular region?
- Nearest neighbor (NN): which star(s) are closest to a given (x,y)?

### 2.2 Graphics / games: objects in a world

In a game world with objects positioned in space, you want queries like:

- Equality-ish / collision: do two objects touch?
- Range / viewport: which objects should be rendered based on where the player is (i.e., which objects are within the screen region)?

These are examples of queries that are naturally 2D (or higher-D) and aren’t always a great match for a 1D-ordered index like a B+ tree on a composite key.

---

## 3) K-d Trees: the core structure introduced

### 3.1 What a k-d tree is

The deck introduces the k-d tree (“k-dimensional tree”):

- Invented by Jon Bentley (1975).
- Idea: build a balanced binary tree that splits across multiple dimensions.
- Contrast: a B+ tree is fundamentally about ordering/splitting along one dimension (even if the key is composite, it’s still a 1D lexicographic order).
- Goal: enable fast lookup, range queries, and especially nearest neighbor search.

---

## 4) Constructing a k-d tree (2D illustration)

To explain the idea, the deck uses 2D points.

### 4.1 Base case + recursive splitting

Construction rules:

- If there is a single point, it forms the tree.
- Otherwise, divide points in half using a line perpendicular to one axis, and recursively build k-d trees on each half.

### 4.2 How to choose the split

Two key design choices are emphasized:

- Round-robin dimensions: alternate which dimension you split on (e.g., split by x, then y, then x, …).
- Split at the median value of that dimension (the slide asks “why?”—the intended reason is to keep the tree balanced and avoid pathological skew).

### 4.3 Visual walkthrough (x1, y1, x2, y2, …)

A sequence of slides shows:

- First split by an x-threshold x1, partitioning points into left/right sets.
- Next level splits by y1 within the left region (and y3 on the right side in their example), then further by x2, y2, y4, etc.
- Each node stores an (x,y) point; the partitioning lines define rectangular regions corresponding to subtrees.

### 4.4 Optional “leaf linking” optimization

They note an optional improvement: connect leaf pages / data pages to speed up scan-all-records (similar in spirit to B+ tree leaf sibling pointers enabling sequential scans).

---

## 5) Cost table: where k-d trees fit relative to earlier structures

The deck explicitly reuses the earlier “cost of operations” comparison table and adds k-d trees as another column alongside:

- Heap files
- Sorted files
- Clustered B+ tree indexes

It restates the variable meanings:

- B: # of data blocks
- R: # of records per block
- D: average time to read/write a disk block
- F: average internal node fanout (for B+ trees)
- E: average # of data entries per leaf (for B+ trees)

For k-d trees, the later slides derive specific costs in terms of B·R (total # of records/points) rather than B+ tree fanout variables.

---

## 6) Equality search in a k-d tree (example: find node D)

### 6.1 How you search

Searching is presented as:

- Start at the root.
- Compare the target point’s coordinate in the dimension used at that node (e.g., compare D.x with split value x1).
- Follow left/right accordingly.
- Next node might split by y: compare D.y with y1, follow left/right, etc.
- Repeat until the leaf containing the target point is found.

### 6.2 Equality search cost formula (assuming “Alt 2” by-reference)

They compute the total cost as:

- Total cost = (I/Os for index search + I/Os for heap read) · D
- For the tree traversal, because it’s a binary tree, the height is roughly log₂(#points).
- With #points = B·R, they state:
    - index traversal cost ≈ log₂(B·R) + 1
    - plus 1 for the heap-file read (fetching the actual record via pointer, assuming an Alt-2 style “by reference” design)
- giving: (log₂(B·R) + 2) · D

The table is updated to include:

- k-d tree equality search: (log₂(BR) + 2) · D

---

## 7) Range search in a k-d tree (rectangle query)

### 7.1 Problem definition

They define a 2D rectangular range query:

- Find all points within r = [x_s, x_e] × [y_s, y_e].

### 7.2 Recursive range-search algorithm (branch pruning by split dimension)

They give pseudocode that prunes traversal depending on the split:

If node n is a leaf:

- output n if it lies in the rectangle.

Else, if n splits by x at value n.x:

- if x_s ≤ n.x, search left subtree
- if x_e ≥ n.x, search right subtree

Else (splits by y at n.y):

- if y_s ≤ n.y, search left subtree
- if y_e ≥ n.y, search right subtree

Start by calling search(root).

The key idea: you only traverse subtrees whose region could intersect the query rectangle.

### 7.3 Worst-case I/O cost framing with “#pages”

They then convert that traversal into an I/O estimate:

1. You search the tree to find a leaf node to read.
2. In the worst case, you might repeat that up to #pages times, where #pages is “the number of nodes (leaf pages) containing points within r.”

They state the per-traversal cost (step 1) as roughly:

- log₂(B·R) + 1 (including the leaf page access)

And one intermediate total cost expression is:

- (log₂(B·R) + 1) · #pages · D

Later, the deck refines the range formula and the cost table ends up with a simplified k-d tree range-search entry:

- (log₂(BR) + 2·#pages) · D

Interpretation: you pay a logarithmic “navigation” component plus a term proportional to how many leaf/data pages you actually must touch for the results.

---

## 8) Insert (and delete) costs for k-d trees

### 8.1 Insert procedure (high level)

For insertion, they outline three steps:

1. Search the tree to find the heap-file page to modify.
2. Read that page and modify it in memory.
3. Write back the modified tree leaf and the heap-file page.

### 8.2 Insert cost formula

They give I/O counts:

- Step 1: log₂(BR) + 1
- Step 2: 1
- Step 3: 2 (write index leaf + write heap page)

Total:

- (log₂(BR) + 4) · D

### 8.3 Delete

The deck states deletion is similar, and the final table includes:

- k-d tree delete: (log₂(BR) + 4) · D

---

## 9) Nearest neighbor (NN) search: why it’s harder, and the key algorithmic idea

### 9.1 The NN problem

Given a point P, find the closest point to it:

- P may not already exist in the DB.
- “Closest” is defined by a metric (e.g., Euclidean distance).
- Baseline approach: scan all points and compute distances.

    Then the deck asks: can we do better with k-d trees?

### 9.2 A tempting but wrong approach

They propose an initial idea:

- Traverse down to the subtree where you would have inserted P.
- Return the closest point within that subtree (example given: “E”).

    Then they state clearly: this doesn’t work, and illustrate with a red point P showing that the true nearest neighbor may lie across a split boundary.

### 9.3 Correct high-level NN strategy: descend, then backtrack with pruning

The core algorithm:

- Traverse down as usual (like search/insert path).
- Keep track of the closest point found so far (“best so far”).
- Then go back up and explore other subtrees only if they could contain a closer point.
- Stop when you can prove that remaining unexplored regions cannot contain a closer point than your current best.

### 9.4 What “pruning” looks like in the deck’s worked example

The slides walk through a sequence where the “closest” candidate updates as you explore:

- At one stage, the best is E.
- After exploring another relevant region, the best becomes F.
- Later, best becomes B.

They repeatedly justify pruning with geometric bounds like:

- If dist(P, current_best) is less than the distance from P to the boundary of a region (illustrated via a corner like (x3, y3) or (x2, y1’) on the slides), then no point inside that region can beat the current best, so you stop traversing those subtrees.

This is the essential k-d tree NN idea: you avoid scanning everything by eliminating (“pruning”) regions whose minimum possible distance to P is already worse than your current best distance.

### 9.5 Complexity notes

They summarize:

- The number of traversals is proportional to log₂(#nodes) in “nice” cases (i.e., efficient pruning).
- But in the worst case, you may traverse all nodes (degenerate/pruning fails).
- The approach generalizes to finding N-nearest neighbors.

---

## 10) Generalizing beyond 2D: other spatial index families

The deck notes:

- k-d trees can be extended to higher dimensions.
- Many variations exist, including:
    - R-tree
    - Quadtree
    - Octree
- Historically/primarily, a major use is nearest neighbor search.
- These ideas are supported in real DB systems (they list Postgres, Oracle, SQLServer).

---

## 11) “Real world” references: GIS and vector search / RAG

### 11.1 PostGIS / geospatial DB work

They mention PostGIS (GIS on top of PostgreSQL) as a widely used system with k-d-tree-like support, and show an example task like computing population in a region (West Village).

### 11.2 RAG and vector databases

They connect k-d trees to modern ML:

- RAG (Retrieval Augmented Generation) is described as a hot topic.
- Workflow shown: encode documents and queries into vectors, retrieve relevant vectors, then augment/generate with a language model.
- They label this “Vector DBMS” territory and suggest thinking of k-d trees (and other index structures) as part of the retrieval layer.

---

## 12) Final summary slide: what you should take away

The closing slide’s main points:

- k-d tree is a generic index for multi-dimensional data.
- It’s good for exact nearest neighbor search in low dimensions.
- It requires traversal (and backtracking for NN), so you must be smart about which subtrees to traverse.
- Costs are similar in spirit to B+ trees, but can be higher due to multiple dimensions.
- There are applications in deep learning; it encourages looking into vector databases and retrieval augmented generation.

# Lecture 8 - Buffer Management (2/18)

## 1) Where “buffer management” sits in the DBMS (and why you’re learning it now)

Early slides place Buffer Management in the standard DBMS stack:

- SQL client → Parsing & Optimization → Relational Operators → Files & Index Management → Buffer Management → Disk Space Management → filesystem/disk.
- The “we are here!” marker highlights that the course has already covered SQL-related layers and disk-space/files concepts, and now focuses on the RAM–disk interface that makes the DBMS fast in practice.

A companion diagram (“levels of abstraction”) shows:

- Files/Index Management above,
- Disk Space Management below,
- Buffer Management in the middle acting as the bridge between RAM and disk.

---

## 2) Core idea: the buffer manager creates the illusion that disk pages are in memory

The deck’s central goal statement is:

- Goal: “Create the illusion of addressing and modifying disk pages in memory.”

Visually:

- Disk stores pages (Page 1, Page 2, …).
- RAM contains a finite set of frames (slots).
- The buffer manager maps disk pages into RAM frames, so higher layers can treat pages like in-memory objects.

---

## 3) The buffer manager’s API relationship with the Disk Space Manager

There’s a clear picture of “Read Page” and “Write Page” arrows:

- The Disk Space Manager ultimately knows how to read/write a page to disk.
- The Buffer Manager sits above it, serving higher DBMS layers and calling the disk manager when it needs to fetch or flush pages.

---

## 4) How mapping pages into memory works (the “Page 1, then Page 2” walkthrough)

The slides animate the process of requesting pages:

1. A caller requests Read page 1.
2. The request enters the Buffer Manager.
3. The Buffer Manager (if page 1 isn’t already resident) asks the Disk Space Manager to read it from disk into a free frame.
4. Then a subsequent request Read page 2 loads page 2 into another frame.

The intent is to make you see the Buffer Manager as the component that:

- decides whether the page is already in RAM,
- decides which frame to place a new page into,
- interacts with disk only when needed.

---

## 5) Two key questions the lecture focuses on

The deck explicitly states two questions buffer management must answer:

1. Handling dirty pages
2. Page replacement

Everything else in the lecture elaborates these.

---

## 6) Q1: Dirty pages (what they are and what to do)

### 6.1 What’s a dirty page?

A page becomes “dirty” when it has been modified in RAM but those modifications have not yet been written back to disk. The slides show a “pencil mark” scribble on a page in the buffer pool to represent this.

### 6.2 How does the buffer manager know a page is dirty?

The slides propose:

- Maintain a dirty bit on each page/frame.

### 6.3 What do you do with a dirty page?

- When the buffer manager needs to evict a dirty page, it must write it back via the disk manager (so disk stays consistent with memory).

### 6.4 Advanced issues (deferred to later modules)

The deck notes two hard problems that relate to dirty pages but are handled by other DBMS components:

- Concurrent operations on a page → handled by Concurrency Control
- System crash before write-back → handled by Recovery

    They emphasize these will be covered later in the semester.

---

## 7) Buffer pool structure and metadata (what the DBMS keeps in RAM)

### 7.1 Buffer pool

- The buffer pool is a large chunk of memory allocated (“malloc’ed”) when the DBMS server boots, typically MBs to GBs.
- It is divided into fixed-size frames, each holding one disk page at a time.

### 7.2 Metadata table per frame

The slides show a metadata array (also allocated at boot time) with columns like:

- FrameId
- PageId
- Dirty?
- Pin Count

And the deck stresses:

- Keep an in-memory index (hash table) from PageId → frame, so you can quickly answer “is this page already in RAM?”

### 7.3 Pin count (who is using a page right now?)

The deck calls out:

- Pin count keeps track of which pages are in use.

Pinned pages are important for replacement, because a page that is actively being used must not be evicted.

---

## 8) What happens when a page is requested (the key algorithm)

The deck gives a concrete procedure:

1. If requested page is not in pool:
    - (a) Choose an unpinned frame (pin count = 0) for replacement.
    - (b) If that frame’s current page is dirty, write it to disk and mark it clean.
    - (c) Read the requested page into that frame.
1. Pin the requested page and return its memory address to the caller.

They add:

- If requests can be predicted (e.g., sequential scans), pages can be prefetched several at a time.
- And they pose the key practical problem: when the pool is full, you need to evict an existing page, so you need a page replacement policy.

---

## 9) Page replacement policies: goals and why they matter

The deck lists the major goals for a replacement policy:

- Correctness (never evict pinned pages, preserve semantics)
- Accuracy (evict the “right” pages to reduce cache misses)
- Speed (policy itself must be fast)
- Metadata overhead (don’t store/manage too much tracking info)

They emphasize:

- Replacement policy can massively affect number of page fetches (I/Os).
- Which policy is best depends on the access pattern.

The lecture focuses on:

- LRU, Clock (an approximation of LRU)
- MRU

---

## 10) LRU: Least Recently Used (concept + implementation costs)

### 10.1 LRU rule in the buffer manager setting

- Pinned frames are not eligible.
- Track the time each frame was last unpinned (end of its most recent use).
- Evict the frame that was least recently used.

This is tied to the standard “temporal locality” intuition: recently used pages are likely to be used again.

### 10.2 Why pure LRU can be costly

The deck states LRU is intuitive and common, but can be expensive because:

- you need to maintain ordering / find the minimum “last used” time (they mention a priority heap style idea), which adds overhead.

This motivates Clock as an approximation.

---

## 11) Clock policy: approximate LRU with a circular scan + reference bits

### 11.1 Clock state

Clock maintains:

- A clock hand pointing at the “next frame to consider”
- A per-frame reference bit (ref bit) that approximates whether the page was used “recently”

The slide’s table format becomes:

- FrameId, PageId, Dirty?, Pin Count, Ref Bit, and the current Clock Hand position.

### 11.2 How Clock chooses a victim (the page-7 walkthrough)

The deck illustrates a request like “Read page 7” and the clock hand sweeps:

1. If the current frame is pinned (pin count > 0): skip it (not eligible).
2. If the current frame is not pinned but ref bit is set:
    - clear the ref bit (give it a “second chance”)
    - skip it for now
1. If the current frame is not pinned and ref bit is unset:
    - replace it (evict this page)
    - load page 7
    - set pinned + set ref bit
    - advance clock
    - return pointer to the caller

So Clock is basically: “keep scanning until you find an unpinned page with ref bit 0; pages with ref bit 1 get one extra chance.”

### 11.3 Why Clock is used

The deck’s message is:

- Clock is cheap (no need to maintain a global total ordering like true LRU),
- Yet it behaves similarly to LRU for many workloads because it approximates “recently used.”

---

## 12) Is LRU/Clock always best? No—sequential flooding

The slides challenge the assumption that LRU/Clock always works well.

### 12.1 When LRU/Clock is strong

They explicitly say it works well for:

- repeated accesses to popular pages (“hot” pages),
- temporal locality.

### 12.2 When LRU/Clock can perform poorly: repeated sequential scans

They demonstrate “Repeated Scan (LRU)” across pages 1..7 with a limited number of frames. The key conclusion:

- Sequential scan + LRU leads to “sequential flooding”:
    - repeated sequential scan can yield 0% hit rate in the cache (pages are evicted before they’re needed again).
- They note this repeated sequential-scan pattern is common in DB workloads, and they foreshadow nested-loops join as one place it appears.

The long sequence of slides with “Cache Hits: 0, Attempts: …” is basically proving that under LRU, once you scan past the buffer capacity, you keep evicting the very pages you will soon re-read at the start of the next scan.

---

## 13) MRU: Most Recently Used (better for repeated sequential scans)

To fix sequential flooding, the deck introduces MRU:

- MRU evicts the most recently used page, which sounds counterintuitive for general caching, but is often good for sequential scans because:
    - the most recently used page (the one you just scanned) is the one you’re least likely to need again soon,
    - while earlier pages in the scan are the ones you’ll revisit first when the scan restarts.

The deck repeats the sequential scan example under MRU and shows cache hits increasing after reset:

- After the first scan, when resetting and reading Page 1 again, you get a cache hit (and the hit count climbs for pages 1,2,3,4,5,… in their walkthrough).

---

## 14) Prefetching: a complementary optimization for sequential access

The deck then proposes a performance improvement specifically for sequential scans:

- Prefetch: ask the disk space manager for a run of sequential pages.
    - Example: on request for Page 1, also ask for Pages 2–5.
- Why it helps (as stated):
    - amortize random I/O overhead on magnetic disks,
    - allow computation while I/O continues “in the background,”
    - exploit that disk and CPU can act like “parallel devices.”

---

## 15) Realistic takeaway: you often want a hybrid (and policy overhead matters)

The deck explicitly suggests:

- LRU wins for random access (hot vs cold pages),
- MRU wins for repeated sequential patterns,
- there are many “fancier” policies (Random, NRU, even neural-network-driven),
- but the cost of running the policy can itself be a problem.

So replacement policy selection is a tradeoff between:

- miss rate reduction, and
- the CPU/metadata overhead of the policy mechanism.

---

## 16) DBMS buffer cache vs OS buffer cache (why DBMSs “want control”)

The slides ask: “Can’t the OS buffer cache do all this?” and answer: DBMS (almost) always wants to manage its own buffering, often doing better than the OS for DB workloads. Reasons listed:

- Flushing dirty pages to disk in the correct order
- Specialized prefetching
- Choosing a DB-aware replacement policy
- DBMS-level thread/process scheduling decisions

In other words: DBMS access patterns and correctness constraints (recovery, concurrency, WAL ordering later in course) motivate owning the buffering decisions.

---

## 17) What real systems do (examples)

The deck closes with concrete industry references:

- Postgres uses Clock by default (they cite a Postgres buffer README path).
- MySQL/InnoDB: “Midpoint insertion LRU” with scan resistance (prevents one-time scans from wiping cache).
- Oracle: “Touch Count LRU” (emphasizes concurrency/latch reduction).
- SQL Server: Clock (“Lazy Writer”), balancing memory pressure via “Page Life Expectancy.”
- SQLite: standard LRU, chosen for simplicity/low footprint.

---

## 18) Final “summing up” and what you’re expected to be able to do

### 18.1 Buffer manager responsibilities

The summary slide states the Buffer Manager:

- Provides indirection: maps disk page IDs to RAM addresses
- Ensures each requested page is pinned in RAM so it can be safely manipulated
- Requires callers to unpin pages when done
- Tries to minimize cache misses by:
    - evicting pages unlikely to be referenced,
    - prefetching pages likely to be referenced.

### 18.2 Checklist of concepts to master (explicit on the last slide)

You should know:

- Pin counts and dirty bits
    - when they are set/unset,
    - and which layer is responsible.
- LRU, MRU, Clock
    - and be able to “run each by hand.”
- For Clock, specifically:
    - which pages are eligible for replacement (unpinned),
    - when the ref bit is set/unset,
    - why the ref bit exists (approximate recency / second chance).
- Sequential flooding
    - how it happens under LRU/Clock,
    - and why MRU behaves differently.

---

If you want, paste one of your homework/exam-style “simulate the buffer manager” traces (sequence of page requests + pool size + policy), and I’ll work it step-by-step with pin/unpin + dirty/ref-bit updates exactly in the lecture’s style.

# MIDTERM #1

![Image.png](%5BCS186%5D%20Lectures%20+%20Notes.assets/Image%20(2).png)

![Image.png](%5BCS186%5D%20Lectures%20+%20Notes.assets/Image%20(3).png)

## SQL

![Image.png](%5BCS186%5D%20Lectures%20+%20Notes.assets/Image%20(4).png)

SQL Execution Order & Join Types

![Image.png](%5BCS186%5D%20Lectures%20+%20Notes.assets/Image%20(5).png)

![Image.png](%5BCS186%5D%20Lectures%20+%20Notes.assets/Image%20(6).png)

- UNION → combines the results of two queries into one column. By default, it removes duplicate rows. If you want to keep the duplicates, you use UNION ALL. Both queries must have the same number of columns and compatible data types.
- INTERSECT → compares two queries and returns only the rows that appear in the results of both queries.
- IN → queries to search for exact keywords
- EXISTS → used in WHERE to return True if their exists a WHERE match
- COUNT → count(*) returns all rows, count(col_nam) returns all values in column NOT NULL
- ALL → all values match for any values returns True
- ANY → atleast one value match for any values returns True
- NOT → used paired with other operators (NOT EXISTS, NOT ANY, NOT ALL)

Primary Key → unique key for table

Foreign Key → connects to primary key table, does not have to be unique

Deterministic Query → every run same answer, does not work with duplicates

Correlated vs Uncorrelated → correlated means uses values from another query (a nested query inside query)

## Disks, Records, Pages, and Files

### Record Organization

![Image.png](%5BCS186%5D%20Lectures%20+%20Notes.assets/Image%20(7).png)

- Fixed Length → fast access to any fields
- Variable Length → fixed length fields before variable length fields
    - header at beginning to end of each variable length field. slower access since size of list changes

### Storing Records on Pages

![Image.png](%5BCS186%5D%20Lectures%20+%20Notes.assets/Image%20(8).png)

- Fixed Length
    - packed: record id is location on page
    - unpacked: use a bitmap to indicate which slots are free
- Variable Length
    - slot directory
        - slow count(number used + unused slots)
        - free space pointer
        - records store each beginning and end of record + size

### File Organization

- Heap File → arbitrary order
    - List Implementation
        - 1 header page containing pointers to 2 double linked list
            - linked list of full pages
            - linked list of pages with free space
        - Page Directory
            - linked list of header pages containing (free space to data pages)
- Sorted File → sorted order

![Image.png](%5BCS186%5D%20Lectures%20+%20Notes.assets/Image%20(9).png)

NULL bitmap → one bit per NULL field (name and school)

integer is 4 bytes, each char is one byte

![Image.png](%5BCS186%5D%20Lectures%20+%20Notes.assets/Image%20(10).png)

![Image.png](%5BCS186%5D%20Lectures%20+%20Notes.assets/Image%20(11).png)

- Size of one directory entry: 4 bytes (pointer) + 4 bytes (integer) = 8 bytes per entry.
- Entries per directory page: 1024 bytes (page size) / 8 bytes = 128 entries per directory page.
- Directory pages needed: We have 200 data pages, so we need 200 directory entries.
    - 200 entries / 128 entries per page = 1.5625 pages.
    - We must round up to the nearest whole page, meaning we need 2 directory pages.
- Total pages: 200 data pages + 2 directory pages = 202 pages.

![Image.png](%5BCS186%5D%20Lectures%20+%20Notes.assets/Image%20(12).png)

I/O Read + Write

- Linked List → 1 Read Header Page + 1 Read Data Page + 1 Write into Data Page = minimum 3 I/O
- Page Directory → 1 Read Header Page + 1 Read Data Page + 1 Write into Data Page + 1 Write Record Update of Change in Free Space = minimum 4 I/O

## B+ Trees

- alternative ways of storing data
- heap files are slower, have to go through all the data to find data
- d: order of the tree (height of tree minus root)
- max fanout F: max number of child pointers = 2d + 1
- height h: number of edges from root to leaf
- max number of values a tree with order d and height can hold: (2d)(2d + 1)^h

![Image.png](%5BCS186%5D%20Lectures%20+%20Notes.assets/Image%20(13).png)

### Types of B+ Trees (one dimension data)

k: the search key (a subset of the tables columns → date of birth)

- Alt 1 by value: actual data record (with key value k) (can handle duplicates)
- Alt 2 by reference: key value pairs <k rid of matching data record> (can handle duplicates, keeps all duplicates)
- Alt 3 by list of references: <k list of rids of all matching data records (can handle duplicates well uses pointers if contain duplicates)

### Clustering Overview

- Clustered: data records are stored in approximate order by key
    - data is stored in order page by page (only need to look at one record)
- Unclustered: data records are in any order, not sorted by key
    - data is stored in any page and pointed to different pages (slower bc records can be in different pages)

Alternatives/Clustering Solutions

- Height of Tree + 1 is amount of I/O then data fetch takes another I/O

### Bulk Loading

- load a bunch of information at once would take forever
- sort values and use a fill factor
    - when a leaf node is filled up to the fill factor (ex 1/2) then insert into node then copy that value upwards
    - when a inner node is filled up full, insert the next value then split and push the middle value up

## Spacial Indexes

### k-d Trees (k-dimensions data)

- Used to perform nearest neighbor and range queries over high dimensional data
- Partitions the points into separate “boxes”
- Nearest neighbor search involves searching boxes close to the query point

## Buffer Management

- Buffer Pool (RAM) → <frame#, pageid, pin_count, dirty>
    - frame# → slot in RAM
    - pageid → where the information is held
    - pin_count → how many calls
        - pin++ if in use, pin-- if done using, if pin is zero then remove from RAM
    - dirty → True/False if data in RAM has been modified
- Buffer Replacement Policies
    - LRU → removes least recently used page, assumes if page not used recently will not be used again
        - keeping track of recently used page takes a lot of time by constantly shifting pages
    - MRU → removes most recently used page if needs space
    - Clock → approximation of LRU
        - a circle of frames, rotates around if used set frame to 1, if not used set frame to 0, if rotates around and gets to 0 then remove

# MIDTERM #1 Study Guide

# 1) SQL Part 1 — Basic Queries

### Core terms

- **Table (relation)** = set of rows
- **Row (tuple)** = record
- **Column (attribute)** = field

### Query skeleton (what each clause does)

```sql
SELECT <cols>
FROM <table>
WHERE <row_predicate>
GROUP BY <cols>
HAVING <group_predicate>
ORDER BY <cols> [DESC]
LIMIT <n>;
```

### “Execution reasoning order” (for mental simulation)

- Think: clauses apply **in written order**, **except `SELECT` happens last** (useful for step-by-step reasoning).

    Practical mental order:

- `FROM` → `WHERE` → `GROUP BY` → `HAVING` → **`SELECT`** → `ORDER BY` → `LIMIT`-

### Projection & duplicates

- **Projection**: pick columns with `SELECT`.
- **Remove duplicates**: `SELECT DISTINCT ...`

### Filtering

```sql
WHERE age >= 18 AND num_dogs > 3;
```

- Boolean precedence: `NOT` > `AND` > `OR` (use parentheses to avoid ambiguity).

### NULL (high-frequency exam pitfall)

- `NULL` = unknown/missing.
- Any comparison/arithmetic with `NULL` → `NULL` (e.g., `x > 3` when `x` is NULL gives NULL).
- **Never** do `x = NULL`. Use:
    - `x IS NULL` / `x IS NOT NULL`
- `WHERE NULL` behaves like `WHERE FALSE` (row is excluded).
- Boolean short-circuit rules: expression can evaluate to `TRUE`, `FALSE`, or `NULL` depending on whether NULL matters.

### Aggregates

- Common: `SUM, AVG, MIN, MAX, COUNT`
- Aggregates ignore `NULL` **except** `COUNT(*)`
    - `COUNT(col)` counts non-NULL values in `col`
    - `COUNT(*)` counts rows

### GROUP BY / HAVING

Template:

```sql
SELECT group_col, AGG(col)
FROM T
WHERE ...        -- filters rows BEFORE groups form
GROUP BY group_col
HAVING ...;      -- filters groups AFTER grouping
```

**Legality rule:** If you use `GROUP BY`, your `SELECT` list must contain only:

- grouped columns, and/or
- aggregated expressions

    Otherwise you get an illegal/mismatched-result query.

### Ordering & limiting

- Without `ORDER BY`, row order is nondeterministic.
- `ORDER BY a, b DESC` sorts by `a`, breaks ties by `b` descending.
- `LIMIT n` returns only `n` rows (best paired with `ORDER BY`).

---

# 2) SQL Part 2 — Joins & Subqueries

### Cross join (Cartesian product)

```sql
SELECT * FROM A, B;
```

- Produces every pair of rows. Usually too big alone.

### Inner join (equijoin is the usual case)

**Two equivalent styles:**

```sql
-- “Cross join + filter”
SELECT *
FROM courses, enrollment
WHERE num = c_num;

-- Inner join
SELECT *
FROM courses INNER JOIN enrollment
ON num = c_num;
```

Inner join syntax makes join condition easier to see; logically same.

### Outer joins (NULL-fill to keep unmatched rows)

- **LEFT OUTER JOIN**: keep all rows from left table; missing right side becomes `NULL`
- **RIGHT OUTER JOIN**: keep all rows from right table
- **FULL OUTER JOIN**: keep all rows from both sides; whichever side misses gets `NULL`s

### Name conflicts + aliases

- If both tables have column `num`, you must qualify: `courses.num`, `enrollment.num`
- Aliases:

```sql
FROM courses AS c INNER JOIN enrollment AS e
ON c.num = e.num;
```

Aliases also rename output columns: `c.num AS num1`.

### Natural join (use with caution)

```sql
SELECT * FROM courses NATURAL JOIN enrollment;
```

- Automatically joins columns with same names.
- Risky: adding unrelated same-named columns changes results; often avoided.

### Subqueries: the 4 patterns you must recognize

**(1) Scalar subquery in `WHERE` (must return 1 value)**

```sql
SELECT num
FROM enrollment
WHERE students >= (SELECT AVG(students) FROM enrollment);
```

Used when you need a “global stat” (avg) to compare each row against.

**(2) Correlated subquery + `EXISTS`**

```sql
SELECT *
FROM classes
WHERE EXISTS (
  SELECT *
  FROM enrollment
  WHERE classes.num = enrollment.num
);
```

“Keep outer row if the inner query returns at least one match.”

**(3) Subquery in `FROM` (derived table)**

```sql
SELECT *
FROM (SELECT num FROM classes) AS a
WHERE num = 'CS186';
```

Build a temporary table to query.

**(4) `WITH` (common table expression)**

```sql
WITH courseEnrollment AS (
  SELECT ...
)
SELECT ...
FROM courseEnrollment
WHERE ...;
```

Readable multi-stage SQL; “name the subquery.”

---

# 3) Disks & Files — Pages, Heap Files, Sorted Files, Record Layout

### Disk vs memory (why DBMS uses pages)

- Data must be in memory to process; disk is cheaper but slow.
- Disk API:
    - `READ(page)` disk → RAM
    - `WRITE(page)` RAM → disk

### Disk I/O cost components (magnetic disks)

- seek time + rotational delay + transfer time

    SSDs: fast random reads, coarse-grained writes + wear-leveling concerns.

### Units

- **Record** = row
- **Page** = smallest disk transfer unit
- **File** = pages for one relation/table
- **RID** (RecordID) = `[page #, record # on page]`

### Heap file (unordered)

Two implementations:

**Linked list heap**

- Header page points to lists of full pages vs pages with free space.
- Data pages store free-space tracking + next/prev pointers.

**Page directory heap**

- Linked list of header pages.
- Header entries store:
    - pointer to data page
    - free space in that data page
- Data pages don’t need neighbor pointers.

**Key takeaway:** page directory often speeds inserts because you search header metadata for free space rather than walking many data pages.

### Sorted file

- Pages ordered; records sorted by key(s).
- **Search cost:** `log N` I/Os (binary search on pages), where `N = #pages`
- **Insert cost (avg):** `log N + N` I/Os (find position + shift many pages)

### Header-page I/O counting rule (exam gotcha)

- If file implementation is **not specified**: **ignore** header-page I/O.
- If implementation **is specified** (linked list vs page directory): **include** header-page I/O.

### Record formats on a page

**Fixed Length Records (FLR)**

- Packed: no gaps; delete requires shifting later records up.
- Unpacked: bitmap of slots; delete clears bit; insert finds open bit.

**Variable Length Records (VLR)**

- Use a **slot directory** (footer) with:
    - slot count
    - free space pointer
    - entries: `[record pointer, record length]`
- Delete often nulls slot entry; periodic compaction/packing.

---

# 4) B+ Trees — Indexing + Clustering + I/O Counting

### Why indexes exist

- Index = “table of contents” over a data file to speed lookup (e.g., login by username).

### B+ tree invariants (Order `d`)

- (Except root) each node has **`d ≤ entries ≤ 2d`** (leaves may dip below `d` after deletes in these notes).
- Entries in each node are **sorted**.
- Inner node with ≤ `2d` entries has ≤ `2d + 1` child pointers (**fanout**).
- Routing rule: left child keys < separator, right child keys ≥ separator.
- All leaves at same depth ⇒ always balanced; root-only tree has height 0.
- **Only leaves store data (or pointers to data); inner nodes are routing only.**

### Insert algorithm (must know split + COPY vs MOVE)

1. Find leaf `L`, insert key in sorted order.
2. If overflow (> `2d` entries), split into `L1` and `L2`:
    - Keep `d` entries in `L1`, `d+1` in `L2`.
    - If split a **leaf**: **COPY** `L2`’s first entry up to parent.
    - If split an **inner node**: **MOVE** `L2`’s first entry up to parent.
1. If parent overflows, recurse upward (only time height increases).

### Delete (simplified for these notes)

- Find leaf, delete value from leaf.
- Don’t delete inner-node keys (routing only).
- Temporary invariant violations tolerated in this simplified model.

### How leaves store “records” (Alternatives)

- **Alt 1 (By value):** leaf pages ARE data pages (records stored directly). Limits multiple indexes.
- **Alt 2 (By reference):** leaves store `(key, RecordID)` where RecordID = `[PageNum, RecordNum]`. Supports multiple indexes.
- **Alt 3 (By list of references):** leaves store `(key, list<RecordID>)` for duplicates (compact).

### Clustered vs unclustered (major performance lever)

- **Alt 1 is clustered by default** (leaves are data, sorted).
- For Alt 2/3:
    - **Unclustered:** data pages “chaos” ⇒ typically **~1 I/O per record**
    - **Clustered:** data roughly sorted on key ⇒ typically **~1 I/O per page of matching records** (caching/locality helps)

### Counting I/Os using a B+ tree (write this on your exam sheet)

General procedure:

1. Read the root-to-leaf path (index pages)
2. Read the needed data page(s)
    - For Alt 2/3, adjust expectation using clustered vs unclustered rule-of-thumb
1. Write data page(s) if modified
2. Update/write index page(s) if changed

### Bulk loading (build index from scratch efficiently)

1. Sort data on key
2. Fill leaf pages to fill factor `f` (fill factor applies to leaves)
3. Build parents with pointers; if parent overflows, split (MOVE first entry up)

Bulkloaded indexes start clustered because the underlying data is sorted by key.

---

# 5) Buffer Management — Buffer Pool + Policies (LRU/Clock/MRU)

### Where buffer manager sits

- Interface between file/index management and disk space management.

### Buffer pool basics

- Memory partitioned into **frames**, each holds exactly one **page** (page fits perfectly).

### Metadata per frame (know these cold)

1. **Frame ID** (memory address identity)
2. **Page ID** (which disk page is currently cached)
3. **Dirty bit** (page modified in RAM?)
4. **Pin count** (how many users are using it; pinned pages can’t be evicted)

### Handling a page request

- If page already in buffer:
    - increment pin count, return address
- Else if free frame exists:
    - read page into frame, pin=1
- Else (buffer full):
    - choose **unpinned** victim via replacement policy
    - if dirty: write it back first
    - read requested page into frame

### Hit rate

- **Hit**: served from RAM
- **Miss**: requires disk I/O
- **Hit rate** = hits / (hits + misses)

### Replacement policies (when each wins)

**LRU (Least Recently Used)**

- Evict least recently used unpinned page.
- Great when workloads have temporal locality.

**Clock (approximate LRU, cheaper)**

- Has **ref bit** + **clock hand**
- Eviction logic:
    - skip pinned
    - if ref=1 ⇒ set ref=0 and advance
    - evict first unpinned frame with ref=0
    - on access, set ref=1 (don’t move hand)

**MRU (Most Recently Used)**

- Evict most recently used unpinned page.
- Can outperform LRU on **sequential flooding** (scan patterns where working set > buffer size).

---

# 6) One-line “How it all connects” map (super exam-useful)

- SQL clauses (`WHERE`, `JOIN`, `ORDER BY`, `GROUP BY`) dictate **access patterns**
- Access patterns turn into **page reads/writes** (disk API)
- File organization (heap vs sorted) changes scan/search/insert I/O
- Indexes (B+ trees) reduce search I/O; clustering determines whether you pay per-record or per-page for many matches
- Buffer manager decides whether those page reads are **hits** (fast) or **misses** (disk I/O), and eviction policy can make/break performance



# Lecture 9 - Sorting and Hashing (2/23)

## 1. What this lecture is about

This lecture moves into **query execution**: once a DBMS has parsed and optimized a query, it still needs efficient physical algorithms to actually run operators like filtering, grouping, duplicate elimination, and joins. The lecture starts with two foundational tools:

- **sorting**
- **hashing**

These matter because many higher-level operators are built on top of them. The lecture’s goals are:

- understand the algorithms
- understand their I/O costs

The focus is not just on RAM algorithms, but on **out-of-core algorithms**: methods that work when the data is much larger than memory.

---

## 2. Why sorting matters in databases

The slides give several reasons sorting is useful.

### A. “Rendezvous”

Sorting brings equal or related values together. That makes later processing easy.

### B. Duplicate elimination

For `DISTINCT`, if identical records are adjacent after sorting, duplicates can be removed with one scan.

### C. Grouping and aggregation

For `GROUP BY`, sorting by the grouping key makes all tuples of the same group consecutive, so aggregates like `COUNT`, `SUM`, or `AVG` can be computed while scanning.

### D. Sort-merge join

A later join algorithm relies on both inputs being sorted on the join key.

### E. Ordered output

For `ORDER BY`, the database must produce sorted results explicitly.

### F. Bulk-loading indexes

Sorting is often the first step in efficiently building tree indexes.

### Core problem

The lecture asks: how do you sort something like **100 GB of data with only 1 GB of RAM**? You cannot just treat disk like virtual memory and hope the OS handles it efficiently, because databases care deeply about controlling I/O patterns. Sequential scans are much cheaper than lots of random paging.

---

## 3. Out-of-core algorithms: the big idea

“Out of core” means processing data that does not fit in RAM. The lecture says there are two recurring themes:

1. **Single-pass streaming through RAM**
2. **Divide into RAM-sized chunks, then conquer/combine**

That is the conceptual foundation for both external sorting and external hashing.

---

## 4. Single-pass streaming

This is the simplest kind of out-of-core processing.

### Example

Suppose the task is: for every record `x`, compute `f(x)` and write it out.

### How it works

- Read a chunk of input into an **input buffer**
- Apply `f(x)` to each record
- Place results into an **output buffer**
- When input buffer empties, refill it
- When output buffer fills, flush it to disk

This uses only a small amount of RAM and makes mostly sequential reads and writes.

### Why this matters

Many DBMS operators are naturally streaming:

- filters
- projections
- simple transformations

If you can stream, you avoid materializing too much intermediate state.

---

## 5. Double buffering

The lecture then improves streaming with **double buffering**.

### Idea

Instead of having one input buffer and one output buffer, have **two of each**:

- the main thread works on one pair
- a separate I/O thread fills or drains the other pair in parallel

Then when the main thread finishes with its current buffers, the system swaps to the other pair.

### Why this helps

CPU work and disk I/O can overlap:

- while CPU processes one buffer,
- the I/O subsystem prepares the next one.

This helps **hide I/O latency behind computation**.

### Important note

The lecture says this idea applies broadly to streaming operators and can be assumed in later discussion when buffers are available.

---

## 6. Formal setup for sorting and hashing

The lecture models the problem as follows:

- A file `F` contains records `R`
- The file occupies **N disk blocks**
- Main memory can hold **B blocks**
- There is scratch disk space available for intermediate results

### Goal of sorting

Produce a file where all records are in sorted order.

### Goal of hashing

Produce a file where records with the same hash-related value are grouped together, meaning matches are consecutive enough on disk to support tasks like duplicate elimination or grouping with sequential scans.

This is important: hashing is not about total order. It is about **grouping equal values together**, not ranking all values globally.

---

## 7. External sorting: 2-way merge sort first

The lecture starts with a simple strawman: **2-way external merge sort**.

## Pass 1: make tiny sorted runs

- Read one page
- Sort that page in memory
- Write it back out

Since only one page is sorted at a time, after Pass 1 you get **N sorted runs of length 1 page each**.

## Later passes: merge runs pairwise

Using 3 buffer pages:

- 1 input buffer for run A
- 1 input buffer for run B
- 1 output buffer

Merge two sorted runs into one larger sorted run.

Each pass doubles run length:

- 1-page runs
- 2-page runs
- 4-page runs
- 8-page runs
- and so on

This is the classic external merge strategy.

### Why it works

At every stage, each run is already sorted.

So to merge two runs, you only compare the smallest remaining items from each run and write out the smaller one. This same principle generalizes to merging many runs at once.

---

## 8. Cost of 2-way external merge sort

A key point in DBMS costing is that we count **disk I/Os**, not just CPU instructions.

### Cost per pass

Each pass:

- reads all N pages
- writes all N pages

So each pass costs:

**2N I/Os**

### Number of passes

With 2-way merge sort:

- Pass 1 creates 1-page runs
- each later pass doubles run length

So number of passes is about:

**1 + ceil(log2 N)**

Thus total I/O cost is:

**2N × (1 + ceil(log2 N))**

This is correct but not ideal, because it does not take advantage of having more than 3 buffer pages.

---

## 9. General external merge sort

Now the lecture improves the algorithm by using all **B buffer pages**.

## Pass 1: sort bigger chunks

Use all B pages of memory at once:

- read B pages into RAM
- sort them
- write them out as one sorted run

So after Pass 1, you get about:

**ceil(N / B)** sorted runs, each of length B pages

(last run may be smaller).

## Merge passes: merge more runs at once

In each merge pass:

- use **B−1 input buffers**
- use **1 output buffer**

So you can merge **B−1 runs at a time**.

That is much better than only merging 2 runs at once.

### Key idea

Sorting is:

- **Conquer first**: create sorted runs in memory
- **Merge later**: repeatedly combine those runs

That is why the lecture later calls sorting a **conquer-and-merge** process.

---

## 10. “Magic sauce” of merging

The slide says:

> To find an element that is no larger than all elements in n lists, one only needs to compare minimum elements from each list.

This is the deep reason merge works efficiently.

If you have many sorted runs, you do **not** need to scan everything repeatedly. You only track the current smallest item from each run. The smallest among those must be the next output item.

This is what makes large multiway merges practical.

---

## 11. Example of general merge sort

The lecture gives an example with:

- **B = 4**
- **N = 16**

### Pass 1

Use 4 pages of memory at once, so produce:

- 4 sorted runs of length 4 pages

### Pass 2

Can merge **B−1 = 3 runs** at a time.

So the 4 runs become fewer longer runs.

### Pass 3

Merge again to get the final sorted file.

The exact record values in the diagram are less important than the structural lesson:

- larger B means bigger initial runs
- larger B also means wider merges
- so the number of passes drops quickly

---

## 12. General cost formula for external merge sort

### Number of runs after Pass 1

About:

**ceil(N / B)**

### Merge fan-in

Each merge pass combines up to:

**B−1 runs**

### Number of passes

So the total number of passes is:

**1 + ceil(log_(B−1)(ceil(N/B)))**

- the `1` is for Pass 1
- the log term counts merge passes

### Total I/O cost

Each pass costs `2N`, so:

**Total cost = 2N × [1 + ceil(log_(B−1)(ceil(N/B)))]**

That is the main formula to remember. It is exactly what the lecture illustrates with examples and the passes table.

---

## 13. Example: sorting 108 pages with 5 buffers

The slide gives:

- `N = 108`
- `B = 5`

### Pass 1

Create:

- `ceil(108/5) = 22` sorted runs

### Pass 2

Merge 4 runs at a time (`B−1 = 4`):

- `ceil(22/4) = 6` runs

### Pass 3

Merge again:

- `ceil(6/4) = 2` runs

### Pass 4

Merge those 2 runs into 1 sorted file

So total passes = 4, which matches:

**1 + ceil(log4 22) = 4**

This example shows how the formula is used in practice.

---

## 14. Memory requirement for 2-pass external sorting

A very important result from the lecture:

### Question

How large a table can be sorted in exactly **2 passes**?

### Reasoning

- After Pass 1, each run is size **B**
- In Pass 2, you can merge at most **B−1** runs

So total sortable size in 2 passes is:

**B × (B−1) ≈ B²**

So if a file has size `X`, then to sort it in only 2 passes, you need about:

**B ≈ sqrt(X)** memory pages.

### Why this matters

This is a classic DBMS result:

- sorting huge files does **not** need memory proportional to file size
- memory proportional to about the square root of file size is enough for 2-pass sort

---

## 15. Why use hashing instead of sorting?

The lecture then asks: what if we do **not** need total order?

Many tasks only need equal values to be together:

- duplicate elimination
- grouping
- preparing for hash-based operators

In those cases, sorting may be **overkill**. Hashing can group matching values together more directly.

This is the central tradeoff:

- **sorting** gives full order
- **hashing** gives grouping without full order

---

## 16. External hashing: two-phase idea

External hashing also works out-of-core and has two phases.

## Phase 1: Divide (partition)

Use a hash function `h_p` to stream records into **B−1 partitions** on disk.

Memory use:

- 1 input buffer
- B−1 output buffers, one per partition

As each input page is scanned, each record is hashed and appended to the right partition’s output buffer. When that output buffer fills, it is written to disk.

### What guarantee do we get?

All records with the same key will go to the **same partition**.

However, within a partition they may still not be consecutive. The slide explicitly points this out with an example: identical values can be in the same partition but still separated on disk.

So partitioning alone is not enough.

---

## 17. Rehash / conquer phase

## Phase 2: Conquer

Process one partition at a time.

- Read a partition into RAM
- Build an in-memory hash table using another hash function `h_r`
- Now identical values become grouped within RAM hash buckets
- Write the result back out

After this, duplicates or matching values are stored consecutively enough to support sequential duplicate elimination or grouped processing.

### Why use a second hash function?

The first hash function `h_p` is for **partitioning across disk files**.

The second `h_r` is for **organizing one partition in memory**.

This divide-then-conquer structure is why the lecture later says hashing is a **divide-and-conquer** approach.

---

## 18. Cost of external hashing

For the simple two-pass case:

### Divide phase

- read N pages
- write N pages

Cost: **2N**

### Conquer phase

- read N pages of partitions
- write final hashed output

Cost: **2N**

### Total

**4N I/Os**

The lecture writes this as approximately:

**Total I/Os ≈ 2N × (#passes) = 4N**

for the 1 divide pass + 1 conquer pass case.

### Interesting comparison

In the simple 2-pass case:

- external hashing costs **4N**
- external sorting also costs **4N**

So in that narrow case, they have similar I/O cost. The big difference is what they produce:

- sort gives full order
- hash gives grouped values only

---

## 19. Memory requirement for 2-pass external hashing

The lecture asks the same style of question:

### How large a table can be hashed in exactly 2 passes?

### Reasoning

- Pass 1 creates **B−1 partitions**
- For Pass 2 to process each partition in memory, each partition should be at most about **B pages**
- So total size that can be handled is:

**B(B−1) ≈ B²**

Again, if the file size is `X`, then 2-pass hashing needs about:

**B ≈ sqrt(X)** memory pages.

### Important assumption

This assumes the partition hash function distributes records **evenly**.

That assumption is crucial. If data is skewed, one partition may become too large.

---

## 20. Recursive partitioning

What if the file is too large, or one partition is too large?

Then the lecture says: do **recursive partitioning**.

### Idea

If a partition from Pass 1 is still bigger than memory:

- hash it again with another partitioning function
- create subpartitions
- then conquer those

This adds more passes.

So the clean `4N` cost only applies to the simple case where one divide pass and one conquer pass are enough. For larger data or skewed data, more passes may be required.

---

## 21. The wrinkle: duplicates and skew

The lecture highlights a serious issue.

### Example

Suppose one value is extremely frequent, like a gender column with many `M` values.

Then during partitioning:

- all those `M` records hash to the same partition
- recursive partitioning may keep sending them to a too-large partition again and again

This is the **data skew problem**.

### Why it matters

Hashing performance depends on values being reasonably spread out.

If one value dominates:

- partition sizes become unbalanced
- memory assumptions break
- recursive partitioning can become inefficient or problematic

Sorting is generally less sensitive to this particular issue because it does not rely on uniform hash distribution.

---

## 22. External hashing vs external sorting

The lecture explicitly compares them.

### In the simple 2-pass case

- external hashing: **4N I/Os**
- external sorting: **4N I/Os**

So cost alone does not always decide.

### Main conceptual difference

- **Sorting** is stronger: it gives total order
- **Hashing** is weaker but often enough: it just groups equal values together

### Rule of thumb

- If you need `ORDER BY`, sorted output, or future operations that benefit from order, sorting is valuable.
- If you only need grouping or duplicate elimination, hashing may be simpler and more direct.

This is one of the most important takeaways in the whole lecture.

---

## 23. Parallelizing hashing

The slides then explain how hashing parallelizes naturally.

## Phase 1 across machines

Use yet another hash function `h_n`:

- stream records from disk
- send each record over the network to the correct machine based on `h_n`

So partitioning happens across machines, not just within one machine.

## Phase 2 on receivers

As data arrives:

- each receiving machine can continue local partitioning and rehashing
- data streams in from both local disk and network

### Why hashing parallelizes well

Hashing naturally assigns keys to buckets/machines independently.

That makes it a very common strategy in distributed data systems.

---

## 24. Parallelizing sorting

Sorting can also be parallelized, but differently.

### Idea

Instead of hashing on key, split by **value ranges**:

- one machine gets values in `[-∞, 10]`
- another gets `[11, 100]`
- another gets `[101, ∞]`

Then each machine sorts its own range locally.

### The wrinkle

How do you choose ranges so that every machine gets about the same amount of data?

This is again a **skew problem**, but now it is range skew rather than hash skew. If one range contains far more records than others, load balancing becomes poor.

---

## 25. Final summary: the duality between sorting and hashing

The last slide gives a nice conceptual summary.

### Sorting / hashing duality

- **Hashing = Divide and Conquer**
- **Sorting = Conquer and Merge**

That is a beautiful way to remember them.

### More specifically

#### Sorting

1. Conquer: sort RAM-sized chunks
2. Merge: combine sorted runs

#### Hashing

1. Divide: partition records by hash
2. Conquer: process each partition in RAM

### Key lesson

Sorting is often **overkill** if you only want to group tuples.

But sometimes it is still the better choice because it gives ordered output and is less sensitive to bad hash distributions.

### Also remember

- single-pass streaming matters
- double buffering helps hide I/O latency
- even with lots of RAM today, memory hierarchies still matter, so external-memory thinking is still relevant

---

## 26. Most important formulas to memorize

These are the main formulas from the lecture.

### External merge sort

Number of passes:

**1 + ceil(log_(B−1)(ceil(N/B)))**

Total I/O cost:

**2N × [1 + ceil(log_(B−1)(ceil(N/B)))]**

### 2-pass external sort memory limit

Can sort up to about:

**B(B−1) ≈ B²** pages

So memory needed for file of size X:

**B ≈ sqrt(X)**

### 2-pass external hashing

Cost:

**4N I/Os**

Memory limit:

**B(B−1) ≈ B²** pages

Again:

**B ≈ sqrt(X)**

---

## 27. What to understand conceptually for exams

These are the highest-value ideas.

### Know the difference between:

- **streaming**
- **sorting**
- **hashing**

### Be able to explain:

- why sorting helps `DISTINCT`, `GROUP BY`, `ORDER BY`
- why hashing is enough when only grouping matters
- why external algorithms care about sequential I/O
- how double buffering overlaps CPU and I/O
- how external merge sort creates runs and merges them
- why the number of merge passes depends on `B−1`
- why 2-pass sort/hash handles about `B²` data
- why hashing can break under skew
- how both methods can be parallelized

---

## 28. One-sentence intuition for each major concept

- **Streaming**: process data as it flows through memory once.
- **Double buffering**: keep CPU busy while I/O happens in parallel.
- **External sorting**: sort chunks that fit in RAM, then merge them.
- **External hashing**: split data into manageable partitions, then process each partition in RAM.
- **Sorting** gives **order**.
- **Hashing** gives **grouping**.
- Both can handle files much larger than memory.

If you want, I can also turn this into a **clean cheat-sheet**, a **formula sheet**, or a **side-by-side comparison table of sorting vs hashing vs join algorithms**.

# Lecture 10 - Join (2/25)

## 1. Big picture: where joins fit in DBMS execution

The deck places joins inside the **query execution / relational operators** part of a DBMS. The main point is that once a DBMS has parsed and optimized a query, it still needs efficient physical algorithms to actually execute relational operators such as joins. This lecture focuses on join execution after earlier material on sorting and hashing. The join algorithms covered are:

- nested loop join
- sort-merge join
- hash join
- Grace hash join

The central theme is: **there is no single best join algorithm in all cases**. The best choice depends on the join predicate, relation sizes, memory, indexes, desired output order, and data distribution.

## 2. Cost notation and running example

The deck uses a standard page-I/O cost model.

### Notation

- **[R]** = number of pages needed to store relation R
- **pR** = number of records per page of R
- **|R|** = number of tuples in R
- Relationship: **|R| = pR × [R]**

### Example relations

- **Reserves R(sid, bid, day, rname)**
    - [R] = 1000 pages
    - pR = 100 records/page
    - |R| = 100,000 tuples
- **Sailors S(sid, sname, rating, age)**
    - [S] = 500 pages
    - pS = 80 records/page
    - |S| = 40,000 tuples

The lecture mostly measures cost as **disk I/Os**, especially reads. It explicitly says to ignore write cost of final output because output tuples are often pipelined to the next operator instead of being written to disk, and because that cost is often similar across alternatives.

## 3. Simple nested loops join

This is the most basic join algorithm.

### Idea

For every tuple in one relation, scan every tuple in the other relation.

Pseudocode:

- for each tuple `r` in R
    - for each tuple `s` in S
        - if join condition `θ(r,s)` holds, output `<r,s>`

### Important property

This works for **arbitrary theta joins**, not just equality joins. That is its main strength: it is very general.

### Cost

If R is outer and S is inner:

- scan R once: **[R]**
- for each tuple in R, scan all of S: **|R| × [S]**

So:

**Cost = [R] + |R|[S]**

Using the example:

- 1000 + 100,000 × 500
- = **50,001,000 I/Os**

That is extremely expensive. The reason is that for each tuple of R, the entire S is rescanned from disk.

## 4. Join order matters

The slides then reverse the order.

If S is outer and R is inner:

**Cost = [S] + |S|[R]**

Using the example:

- 500 + 40,000 × 1000
- = **40,000,500 I/Os**

This is still terrible, but better than 50,001,000. The lesson is that **even for the same algorithm, which relation is outer vs. inner can matter a lot**. Usually you want the smaller outer when rescanning the inner for each outer tuple.

## 5. Page nested loop join

The first major optimization is to move from tuple-at-a-time processing to **page-at-a-time** processing.

### Idea

Instead of comparing one tuple of R against all tuples of S, compare one **page** of R against one **page** of S.

Pseudocode:

- for each page `rpage` in R
    - for each page `spage` in S
        - compare tuples in `rpage` and `spage`
        - output matches

### Why this helps

Disk I/O happens at the page level anyway. Reading a whole page and using all tuples in that page before evicting it is much more efficient than repeatedly rereading pages because of tuple-by-tuple logic.

### Cost

- scan R once: **[R]**
- scan S once for every page of R: **[R][S]**

So:

**Cost = [R] + [R][S]**

Using the example:

- 1000 + 1000 × 500
- = **501,000 I/Os**

This is massively better than tens of millions. It shows how important the page abstraction is in database algorithms.

## 6. Block nested loop join

The next improvement is to use multiple buffer pages at once.

### Idea

Instead of loading just one page of the outer relation at a time, load a **block/chunk** of up to **B − 2 pages** into memory, where:

- 1 page is used for scanning the inner relation
- 1 page is used as output buffer
- the remaining **B − 2** pages hold a chunk of the outer relation

Pseudocode:

- for each chunk of `B−2` pages from R
    - scan all pages of S
    - compare all tuples in the chunk against tuples in each page of S
    - output matches

### Cost

If R is outer:

**Cost = [R] + ceil([R] / (B − 2)) × [S]**

With:

- [R] = 1000
- [S] = 500
- B = 102

Then:

- chunk size = 100 pages
- number of chunks = ceil(1000 / 100) = 10

Cost:

- 1000 + 10 × 500
- = **6,000 I/Os**

This is about 100× better than page nested loops in the example. The main reason is that S is scanned once per chunk, not once per page of R.

### Main lesson

Nested loops becomes much more practical if you **use memory aggressively**. Naive nested loops is bad; block nested loops can be quite reasonable.

## 7. Index nested loop join

This algorithm uses an index on the inner relation.

### When applicable

The deck presents it for **equijoins** like:

`r.i = s.j`

### Idea

For each tuple in outer relation R:

- use an index on S’s join key to find matching tuples quickly
- output the matches

So instead of scanning the whole inner relation repeatedly, you perform index lookups.

### Cost model

General form:

**Cost = [R] + |R| × cost to find matching S tuples**

The exact lookup cost depends on the index organization.

#### If index is Alt. 1

- cost is essentially traversing the tree from root to leaf
- typically about **2–4 I/Os**

#### If index is Alt. 2 or 3

- 2–4 I/Os to locate record IDs in the B+ tree
- then extra I/Os to fetch the actual records

#### Clustered vs. unclustered

- **Clustered index**: matching records are near each other, so retrieving them costs about **1 I/O per matching page**
- **Unclustered index**: matching records may be scattered, so retrieval can cost up to **1 I/O per matching tuple**

### Strength

Very good when:

- the join is an equijoin
- there is already a useful index on one side
- outer relation is not too large
- matching tuples are selective

### Weakness

Can be bad if:

- no index exists
- index is unclustered and many matches exist
- outer relation is huge

## 8. Sort-merge join

This is the main sort-based join algorithm.

### When applicable

It requires an **equality predicate**, so it works for:

- equijoins
- natural joins

### Main features

- both inputs are sorted on the join key
- output is also sorted on the join attribute

That final point is important: sometimes sort-merge is chosen not just for joining, but because sorted output is useful for a later `ORDER BY`, grouping, or merge step.

### Two stages

#### Stage 1: Sort

Sort R and S on the join key so that equal keys are consecutive.

#### Stage 2: Merge

Scan the sorted inputs together and emit matching pairs.

### Core merge idea

If current key in R is smaller than current key in S, advance R.

If current key in S is smaller than current key in R, advance S.

If keys match, output joined tuples.

### Duplicate handling and the “mark”

A key concept in the slides is how to handle duplicates.

Suppose:

- R has multiple tuples with join key 31
- S also has multiple tuples with join key 31

Then one R tuple may match multiple S tuples, and the next R tuple with the same key must match the same block of S tuples again.

To handle this, sort-merge join keeps a **mark** at the beginning of the matching block in S:

- once a match block is found, mark the first matching S tuple
- emit matches for current R tuple by scanning through the matching S block
- when moving to the next R tuple with the same key, reset S to the mark
- repeat until R’s key changes

The slides emphasize:

- R acts like the outer stream and only moves forward
- S moves forward through a matching block, then may jump back to the mark for duplicate R keys

This is one of the most important conceptual details of sort-merge join.

### Example shown in the slides

The example relations are sorted by `sid`.

Matches produced:

- sid 28 in Sailors matches two tuples in Reserves → 2 outputs
- sid 31 has two Sailors tuples and two Reserves tuples → 4 outputs
- sid 58 matches one tuple → 1 output

This shows why duplicate blocks require careful handling. Without the mark/reset trick, the algorithm would miss valid join pairs.

## 9. Cost of sort-merge join

The deck connects this directly to external merge sort.

### Best-case cost

**Sort R + Sort S + ([R] + [S])**

Why?

- pay to sort each relation
- then in the merge phase, read each sorted relation once

### Worst case

The slides note that the final merge term could in principle become as bad as **[R][S]**, though they call this **very unlikely**. This corresponds to pathological duplicate behavior where many pages from both relations have the same key and a lot of backtracking/comparison is needed.

### Two-pass sorting condition

If the buffer size satisfies:

**B > sqrt(max([R], [S]))**

then both relations can be sorted in **2 passes**.

In that case:

- sorting R costs **4[R]**
- sorting S costs **4[S]**
- merging costs **[R] + [S]**

So total best-case cost:

**4[R] + 4[S] + [R] + [S]**

Using the example:

- 4(1000) + 4(500) + 1000 + 500
- = 4000 + 2000 + 1500
- = **7500 I/Os**

So in this setup, sort-merge join is more expensive than hash join but still very competitive.

## 10. Operator ordering: join first then sort, or sort first then join?

The deck gives a very important optimizer example.

### Query

Join R and S on `sid`, then output sorted by `sid`.

### Special assumption

Every reservation matches exactly one sailor.

So the output size is |R| tuples.

### Plan A: Join first, sort later

Use block nested loop join first, then sort the result.

The slides compute:

- Join cost = **5500**
- Sort output cost = **4000**
- Total = **9500**

### Plan B: Sort first, join later

Sort both relations and then use sort-merge join.

The slides compute:

- Sort R = **4000**
- Sort S = **2000**
- Merge join scan = **1500**
- Total = **7500**

So **sorting before the join is better** here. Why? Because sort-merge join both performs the join and produces the desired order, avoiding an extra sort on the output.

### Main lesson

Physical operator ordering matters. A query optimizer should not think of operators independently; it should consider whether one operator’s output properties help the next.

## 11. Hash-based joins: naive in-memory hash join

Now the lecture moves to hash join.

### When applicable

Like sort-merge, hash join requires an **equality predicate**, so it works for:

- equijoins
- natural joins

### Basic idea

Assume R is the smaller relation and fits in memory.

Algorithm:

1. Build a hash table on all tuples of R using the join key
2. Scan S once
3. For each tuple in S, hash its join key and probe the hash table for matches in R

This is often called **build-probe**.

### Memory requirement

The deck states:

**[R] <= (B − 2) × hash_fill_factor**

Meaning the build relation must fit into memory, leaving room for input/output buffers and accounting for hash table load factor.

### Strength

If the smaller relation fits in memory, this can be extremely efficient.

### Limitation

What if R does **not** fit in memory? That motivates Grace hash join.

## 12. Why hashing helps: decomposing the join

The slides pause to explain a useful principle.

### Logical decomposition

A join with a disjunction like:

- `r.sid = 4 OR r.sid = 6`

can be rewritten as:

- join restricted to sid = 4
- `UNION ALL`
- join restricted to sid = 6

### Hash-based decomposition

More generally, partition a join by hash value:

- tuples where `hash(r.sid) = 1`
- UNION ALL
- tuples where `hash(r.sid) = 2`
- etc.

Then each partition is a smaller “partial join”. If you choose the hash function well, each partition of the smaller relation can fit in memory. This is the core insight behind Grace hash join.

## 13. Grace hash join

Grace hash join is the disk-based extension of in-memory hash join.

### When applicable

Again, only for equality-based joins.

### Two phases

#### Phase 1: Partition (divide)

Partition both R and S using a hash function on the join key.

All tuples with the same join key will be sent to the same partition pair `(R_i, S_i)`.

Important nuance:

- two different keys may hash to the same partition
- but equal keys will definitely end up together

This phase writes partitions to disk.

#### Phase 2: Build and probe (conquer)

For each partition i:

- load partition `R_i` of the smaller relation into an in-memory hash table
- scan partition `S_i`
- probe for matches and output them

### Key assumption

Each partition of the smaller relation must fit in memory.

If not, the deck says you may **recurse** by repartitioning that partition.

## 14. Grace hash join pseudocode

### Partition phase pseudocode idea

For each relation Cur in {R, S}:

- for each page in Cur
    - read page into input buffer
    - for each tuple on the page
        - hash the join key with partition hash `hash_p`
        - place tuple into that partition’s output buffer
        - if output buffer fills, flush to disk
- after scan finishes, flush remaining output buffers

### Build/probe phase pseudocode idea

For each partition i:

- scan pages of `R_i`
- build each tuple into an in-memory hash table using another hash function `hash_r`
- then scan pages of `S_i`
- for each tuple in `S_i`, probe the in-memory hash table
- output matches

The slides use a **different hash function** in the build phase. This is common:

- first hash function partitions to disk
- second hash function organizes the in-memory table efficiently

## 15. Important conceptual properties of Grace hash join

The animation slides emphasize several non-obvious points.

### 1. Each key goes to exactly one partition

So matching tuples are guaranteed to meet in the same partition pair.

### 2. Sensitive to skew

If one key appears far more often than others, one partition may become huge.

The slides explicitly flag this with the “purple circle” example.

This is one of the main weaknesses of hash joins: **bad skew can destroy the balance assumption**.

### 3. Partitioning supports parallelism

The slides note that each partition could be stored on:

- a different disk
- or even a different machine

That makes hash partitioning naturally suitable for parallel and distributed execution.

### 4. Probe partitions can stream

The probe side partition does not need to fit in memory.

Only the build side partition must fit in memory.

This is why the smaller relation is typically chosen as the build side.

## 16. Cost of Grace hash join

For a **2-pass hash join**, the slides give:

### Partitioning phase

Read and write both relations:

**2([R] + [S])**

### Matching phase

Read both relations again, but do not write final output to disk:

**[R] + [S]**

### Total

**3([R] + [S])**

Using the example:

- 3(1000 + 500)
- = **4500 I/Os**

That is the cheapest algorithm among the major examples in the deck.

## 17. Final recap of all algorithms

The deck’s final summary is very important because it tells you when to use each method.

### Nested loops join

- works for arbitrary **theta joins**
- most general join algorithm
- naive tuple version is awful
- page and especially block nested loops make it much better
- relation order matters a lot

### Index nested loops join

- mainly for **equijoins**
- best when one input already has a useful index
- clustered indexes are much better than unclustered ones

### Sort-merge join

- for **equijoins / natural joins**
- no index required
- similar to external sorting
- output is sorted
- good when input is already sorted or output needs to be sorted
- less sensitive to skew than hashing

### Hash join / Grace hash join

- for **equijoins / natural joins**
- no index required
- often best when one relation is much smaller
- if smaller relation fits in memory, naive/hybrid hash is excellent
- Grace hash handles larger relations via partitioning
- sensitive to skew and bad hash behavior

### Ultimate lesson

A real DBMS usually wants to support **all of them**, because no algorithm wins in every scenario. Query optimization depends on knowing the cost model and physical properties of each.

## 18. Hash join vs. sort-merge join

The very last slide compares them directly.

### Sorting advantages

- good if input already sorted
- good if output also needs to be sorted
- not sensitive to data skew
- not vulnerable to poor hash functions

### Hashing advantages

- number of passes depends mostly on the size of the smaller relation
- if smaller relation is less than B pages, naive/hybrid hashing is great
- good if input is already hashed or if hashed output is useful

So the choice often comes down to:

- **need sorted output?** → sort-merge becomes attractive
- **small build side and equality join?** → hash join is often best
- **non-equality predicate?** → nested loops may be the only general option

## 19. Best formulas to memorize

These are the main formulas from the lecture.

### Simple nested loops

- **[R] + |R|[S]**
- or **[S] + |S|[R]** if order reversed

### Page nested loops

- **[R] + [R][S]**

### Block nested loops

- **[R] + ceil([R]/(B−2)) × [S]**

### Index nested loops

- **[R] + |R| × lookup-cost-in-S**

### Sort-merge join

- best case:

    **Sort(R) + Sort(S) + [R] + [S]**

- if both can be sorted in 2 passes:

    **4[R] + 4[S] + [R] + [S]**

### 2-pass Grace hash join

- **3([R] + [S])**

## 20. Most testable conceptual takeaways

If you are studying this for class or an exam, these are the highest-yield ideas:

1. **Join order matters** for nested loops.
2. **Using pages and blocks** drastically improves nested loops.
3. **Index nested loops** is only good when an appropriate index exists.
4. **Sort-merge join** needs equality and handles duplicates using a **mark/reset** idea.
5. **Sort-merge** is especially attractive when sorted output is useful.
6. **Naive hash join** requires the build relation to fit in memory.
7. **Grace hash join** fixes this by partitioning both relations first.
8. **Hash join is sensitive to skew**.
9. **No single algorithm is best** in all cases.
10. **Cost models matter** because the optimizer uses them to choose plans.

If you want, I can turn this into a **short exam cheat sheet** or a **comparison table of all join algorithms**.

# Lecture 11 - Iterators and Relational Algebra (3/2)

## 1. Where this lecture fits

The lecture starts by recalling join algorithms already covered:

- nested loops join for arbitrary theta predicates
- index nested loops for equijoins when an index exists
- sort-based and hash-based joins for equijoins
- no universal winner among join algorithms
- cost models matter because the optimizer will choose among them later

It briefly revisits **Grace hash join** before moving to the new main topic: **how to package these algorithms as relational operators that can be composed into full query plans**.

---

## 2. Grace hash join recap

The first section repeats the Grace hash join idea.

### Core idea

Grace hash join is a **two-phase equijoin algorithm**:

- **Partition / Divide**: partition both relations `R` and `S` into `B-1` disk partitions using a partition hash function on the join key.
- **Build and Probe / Conquer**: for each partition pair, load the smaller side’s partition into an in-memory hash table, then scan the matching partition from the other side and probe for matches.

### Why partitioning works

All tuples with the same join key are guaranteed to be sent to the **same partition**, so they will eventually meet during build-and-probe. The animation emphasizes that a given key belongs to exactly one partition.

### Important caveat: skew

The slides explicitly note Grace hash join is **sensitive to key skew**. If one key appears very often, one partition can become much larger than the others, which hurts performance and may violate memory assumptions.

### Parallelism angle

The deck also notes that each partition could live on a different disk or even a different machine, which is one reason partitioned hash methods scale well.

### Cost

For the two-pass case shown:

- partitioning phase: `2([R] + [S])`
- matching phase: `[R] + [S]`

So total cost is:

**`3([R] + [S])`**

Using the example values `[R]=1000` and `[S]=500`, total cost is `4500` I/Os.

### Hash join vs sort-merge join

The deck gives a quick comparison:

- **sorting advantages**: useful if input is already sorted or if sorted output is needed; not sensitive to skew or bad hash functions.
- **hashing advantages**: often better when one relation is much smaller; very attractive if the smaller relation fits in memory; good when input is already hashed or output should be hashed.

This recap sets up the bigger question: once we know many different algorithms, how do we expose them in a reusable execution framework?

---

## 3. Why the iterator interface is needed

The lecture says there are two design challenges:

### A. Reuse

Different relational operators want to reuse the same underlying ideas and algorithms.

### B. Incremental consumption

Tuples are not always consumed all at once. Real query plans often operate tuple-by-tuple or in small batches. So a function like `sort(data)` is too simplistic as a system interface.

The solution is the **iterator interface**, which gives every relational operator the same abstract API.

---

## 4. The iterator interface

The deck presents relational operators as subclasses of an abstract iterator class with four main methods:

- `setup(inputs)`
- `init(args)`
- `next()`
- `close()`

### What each method means

**setup**

Used when wiring operators together in a query plan. It tells an operator who its child iterators are.

**init**

Called before tuple production begins. It initializes state, opens files, builds internal data structures, or recursively initializes children.

**next**

Called repeatedly to ask the operator for the next output tuple. This is the heart of execution.

**close**

Called when execution is finished, allowing cleanup of resources.

---

## 5. Pull-based execution model

The iterator interface gives a **pull-based** computation model.

That means:

- execution starts at the **root** of the query plan,
- the client calls `init()` on the root,
- then repeatedly calls `next()` on the root,
- if the root needs input, it calls `next()` on its children,
- and those children recursively pull from their own children, and so on.

So tuples flow upward, but control flows downward through recursive `next()` calls.

This is one of the central system-design ideas in the deck.

---

## 6. Streaming vs blocking operators

The deck makes a very important distinction.

### Streaming operators

A streaming operator performs a **small amount of work per output tuple** and can produce output as input arrives. It does not need to consume all its input first.

Examples from the lecture:

- selection
- group-by on already sorted input, once the current group can be processed incrementally

### Blocking operators

A blocking operator must consume **all rows from its children** before it can produce any output. It behaves more like a batch job.

Example from the lecture:

- sort

### Why this matters

Whether an operator is streaming or blocking changes how it interacts with the plan:

- streaming operators allow pipelined execution,
- blocking operators interrupt the stream and force materialization inside the operator.

---

## 7. Composability and private state

Because every operator implements the same interface, **any iterator can be the input to any other iterator**. This is what makes query plans composable.

At the same time, the interface hides internal details. An iterator may maintain substantial private state, such as:

- a hash table
- running counts
- large sorted temporary files
- cursors into heap pages

This is a key abstraction boundary: outside the operator, everything looks like `init / next / close`; inside, the implementation can be very different.

---

## 8. Example: Select operator

The lecture gives selection as a simple **streaming** example.

### Initialization

The select iterator:

- initializes its child,
- stores the predicate,
- sets a local cursor/current tuple variable.

### next behavior

On each `next()`:

- ask the child for tuples until either
    - a tuple satisfies the predicate, or
    - EOF is reached
- return the first qualifying tuple found.

### close behavior

Just closes its child.

### Why it is streaming

Selection only needs a tiny amount of state and can pass qualifying tuples upward one at a time.

---

## 9. Example: Heap scan

Heap scan is shown as a **leaf operator** in the query plan.

### Initialization

It:

- opens the heap file,
- points to the first page,
- points to the first slot in that page.

### next behavior

Each call returns the current record identifier, then advances:

- first to the next slot,
- if the page ends, to the first slot of the next page,
- until no pages remain, at which point it returns EOF.

### close behavior

Closes the underlying heap file.

### Conceptual significance

Heap scan is where tuple production actually begins. Higher operators do not know whether their input is from a heap file, an index scan, or something more complex. They just call `next()`.

---

## 10. Example: Group By on sorted input

The lecture then shows how to implement a **group-by iterator** when the input is already sorted on the grouping key.

### Main idea

If tuples arrive sorted by group column, the operator only needs to maintain state for the **current group**:

- keep aggregate state for that group,
- merge each incoming tuple into that state,
- when the key changes, finalize the old group and start a new one.

### Aggregate state examples

The slides give examples of how different aggregates maintain state:

- **COUNT**: state is `count`, initialized to 0, incremented for each tuple
- **SUM**: state is `sum`, initialized to 0, add each value
- **AVG**: state is `[count, sum]`, final answer is `sum / count`
- **MIN**: state is current minimum, initialized to `+infinity`, replace if smaller value appears

### Pseudocode behavior

On `init()`:

- initialize child
- set `cur_group = NULL`

On `next()`:

- repeatedly pull tuples from the child
- if tuple’s group key differs from current group:
    - if there was a previous group, finalize and return its result
    - initialize state for the new group
- merge tuple into the current group state
- continue until a completed group result is ready to return.

### Important optimization

The lecture highlights that this version of group-by only maintains **one group’s partial result in memory at a time**, which is extremely memory efficient.

### Limitation

This relies on the input being sorted by group key. If input is not sorted, some other implementation such as hashing is needed.

---

## 11. A full single-table query plan

The deck shows a plan shaped like:

**Heap Scan → Select → Sort → GroupBy**

and emphasizes several ideas:

### A. Query plans are single-threaded in this model

Execution is a chain of `init()` and `next()` calls through the tree.

### B. Tuples stream through the call stack

Operators do not generally write their results to disk for other operators to consume. Instead, output tuples are passed directly through calls.

### C. Blocking operators hide their own materialization

An operator like sort may use disk internally, but this is encapsulated inside the sort iterator and not exposed to its parent.

### D. Streaming and blocking interact

The example is meant to show how streaming operators like select and group-by behave differently when a blocking sort sits between them.

This is one of the most practically important parts of the iterator model.

---

## 12. Transition to relational algebra

After finishing the iterator discussion, the slides shift to **relational algebra**, which is presented as the formal/operator-level language that query execution works over.

The architecture slide says the system is now at the point where it can package implementations of algorithms as **relational operators**, and query optimization is “coming soon.”

---

## 13. SQL → relational algebra → physical query plan

A key diagram in the deck shows the flow from:

- an **SQL query**
- to a **relational algebra expression**
- to a **logical query plan**
- to an **optimized physical query plan**
- to actual **operator code** such as project iterator, index scan iterator, B+ tree iterator, indexed nested loop join iterator, and heap scan.

### Why this is important

It explains the layered view:

### SQL

SQL is **declarative**. Humans specify **what result they want**, not how to compute it.

### Relational algebra

Relational algebra is **operational**. It specifies the sequence of operations used to compute the result. Systems execute relational algebra plans, not raw SQL text.

### Physical plan

The optimized physical plan chooses actual implementations for the algebraic operators:

- heap scan vs index scan
- nested loops vs hash join
- etc.

This mapping is one of the most important conceptual bridges in database systems.

---

## 14. What relational algebra is

The lecture defines relational algebra as an **algebra of operators on relation instances**, similar in spirit to ordinary algebra or linear algebra.

### Two fundamental properties

#### Closed

Every relational algebra expression returns another relation. This is what makes composition so powerful.

#### Typed

Input schemas determine output schemas, so one can statically check whether an expression is legal.

### Set semantics vs SQL bag semantics

Pure relational algebra uses **set semantics**:

- no duplicate tuples

SQL in contrast typically uses **multiset/bag semantics**:

- duplicates are allowed unless explicitly removed

The lecture notes that system discussions will switch to multiset semantics because real DBMS behavior is closer to SQL.

---

## 15. Basic relational algebra operators

The lecture divides operators into unary, binary, and compound categories.

### Unary operators

- **Projection** `π`
- **Selection** `σ`
- **Renaming** `ρ`

### Binary operators

- **Union** `∪`
- **Set difference** `−`
- **Cross product** `×`

### Compound operators

- **Intersection** `∩`
- **Join** `⋈θ`, `⋈`

---

## 16. Projection

Projection `π` corresponds to the SQL `SELECT` list. It keeps only the specified attributes, so it is a **vertical slice** of a relation. Its output schema is determined by the projected attribute list.

### Duplicate behavior

Under pure set semantics, projection may reduce the number of rows because duplicate projected tuples collapse into one.

The deck explicitly notes that **real systems usually do not automatically remove duplicates** during projection, for both semantic and performance reasons. That is one major difference between pure relational algebra and SQL-like systems.

---

## 17. Selection

Selection `σ` corresponds to the SQL `WHERE` clause. It keeps only rows that satisfy a Boolean predicate, so it is a **horizontal slice** of the relation. The output schema is the same as the input schema.

Because selection does not create duplicates, duplicate elimination is not needed under set semantics.

---

## 18. Composition and typing

The lecture gives an important typing example:

- `π_sname ( σ_rating>8 (S2) )` is valid
- `σ_rating>8 ( π_sname (S2) )` is invalid

The second is invalid because after projecting only `sname`, the attribute `rating` no longer exists for selection to test.

This is a classic example of relational algebra being **typed** and why operator order matters.

---

## 19. Union

Union `∪` forms the set union of two relations.

### Requirement

The inputs must be **compatible**:

- same number of attributes
- same attribute order
- same types

This matches SQL `UNION`.

### UNION vs UNION ALL

Under set semantics, duplicates are removed. In SQL:

- `UNION` removes duplicates
- `UNION ALL` keeps them

---

## 20. Set difference

Set difference `−` returns tuples in the first relation but not the second. Inputs must again be compatible. This corresponds to SQL `EXCEPT`.

The deck also notes the SQL distinction:

- `EXCEPT` removes duplicates if present
- `EXCEPT ALL` preserves multiplicity behavior more like bags

---

## 21. Cross product

Cross product `×` pairs every tuple from one relation with every tuple from the other.

### Result size

If `|R1|` is the number of tuples in `R1` and `|S1|` the number in `S1`, then:

**`|R1 × S1| = |R1| × |S1|`**

### Notes

- no schema compatibility is required
- it does not inherently introduce duplicates
- but it can blow up in size dramatically

The lecture repeatedly implies that cross products are usually something we want to avoid as explicit physical operations unless they are immediately filtered into joins.

---

## 22. Renaming

Renaming `ρ` is used to rename:

- relation names
- attribute names
- or both

### Why it matters

It avoids ambiguity when two relations have overlapping attribute names, especially before cross product or join.

The lecture shows several forms of rename notation, including renaming columns in a cross-product output to distinguish repeated attribute names like `sid`.

---

## 23. Intersection as a compound operator

Intersection `∩` is not considered one of the primitive basic operators in this presentation. Instead, it is a **compound operator**.

The key identity shown is:

**`S1 ∩ S2 = S1 − (S1 − S2)`**

This is important because it shows that some useful operators need not be primitive if they can be built from others.

---

## 24. Join as a compound operator

The lecture then defines joins as compound operators too.

### General idea

A theta join is basically:

**`σθ ( R × S )`**

So conceptually:

1. form the cross product
2. apply a selection predicate
3. keep only matching pairs

### Specializations

The slides distinguish:

- **theta join** `⋈θ`: join on arbitrary predicate `θ`
- **equi-join**: theta join where `θ` is a conjunction of equalities
- **natural join** `⋈`: equi-join on all matching attribute names, with duplicate join columns removed in the output

---

## 25. Theta join example

The example joins reservation tuples with sailor tuples on `sid`.

A direct equijoin output contains both copies of the join attribute, which is confusing when the same name appears twice. The fix is to **rename** one of the conflicting attributes first, then perform the join.

This reinforces why rename exists as a primitive.

---

## 26. Natural join

Natural join is presented as a special equijoin that:

1. matches on all fields with the same name in both relations,
2. keeps only rows where those common fields are equal,
3. projects away duplicate copies of the common fields.

The resulting output contains each shared column only once, which makes the result cleaner and is especially natural for foreign-key joins.

### Expressing natural join using basic operators

The deck shows that a natural join can be expressed using:

- cross product,
- rename,
- selection on equality of renamed matching fields,
- projection onto unique fields.

This is another important “compound operator” idea.

---

## 27. Other join variants

The deck also briefly lists outer join notation:

- left outer join `⟕`
- right outer join `⟖`
- full outer join `⟗`

These are noted, but not deeply developed in this lecture.

---

## 28. Extended relational algebra: grouping and aggregation

The lecture adds an extended operator `γ` for **group by / aggregation**.

Examples shown include:

- grouping by age and computing average rating
- grouping with a HAVING-style condition like `COUNT(*) > 2`

The point is that practical DBMSs often extend pure relational algebra with operators that package common SQL constructs more directly.

---

## 29. Relational operators as query plans

A relational algebra expression tree is also a **query plan** or **dataflow graph**.

### In this representation

- **vertices** are relational operators
- **edges** encode flow of tuples
- **source vertices** are table access operators like scans

The lecture emphasizes that this “flow of tuples through operators” view is not unique to DBMSs; similar ideas appear in big data and ML systems.

This connects back directly to the iterator interface: query plans are expression trees, and iterators are how those trees execute.

---

## 30. Big-picture takeaway

This lecture’s main achievement is tying together three layers:

### A. Algorithms

We know physical implementations such as sort, hash, and various joins.

### B. Iterator packaging

We now know how to expose those implementations as reusable operators with `init / next / close`, supporting both streaming and blocking behavior.

### C. Relational algebra plans

We now know how SQL is translated into relational algebra trees, which can then be optimized into physical plans made out of iterator-based operators.

That is the core systems story of the deck.

---

## 31. Most important things to remember

If you are studying this for an exam, these are the highest-yield points:

1. **Iterator interface** = `setup`, `init`, `next`, `close`.
2. Execution is **pull-based**: root calls `next()`, which recursively pulls from children.
3. Operators are either **streaming** or **blocking**.
4. **Select** is a classic streaming operator.
5. **Sort** is a classic blocking operator.
6. **Group-by on sorted input** needs only one current group in memory.
7. SQL is **declarative**; relational algebra is **operational**.
8. Relational algebra is **closed** and **typed**.
9. Basic RA operators: `σ`, `π`, `ρ`, `∪`, `−`, `×`.
10. Compound operators include `∩` and joins.
11. A theta join is conceptually `σθ(R × S)`.
12. Natural join is equijoin on same-named columns plus projection away of duplicate join columns.

If you want, I can next turn this into a **one-page study sheet** or a **formula-and-definitions cheat sheet**.



# Lecture 12 - Query Optimization I: Plan Space (3/4)

## 1. Big picture

This lecture moves up one level in the DBMS stack, from implementing relational operators to **choosing among many possible plans** for the same SQL query. The core message is that query optimization is the bridge between a **declarative language** like SQL, which says *what* answer you want, and an **imperative execution program**, which says *how* to compute it. The lecture frames this as a hard search problem: many smart people have worked on it for decades, and real optimizers rely on both cost models and heuristic pruning.

The lecture also gives historical context: the optimizer style discussed is the classic **System R / Selinger optimizer**, introduced in 1979 by Pat Selinger and collaborators at IBM. It is still hugely influential, and the lecture notes that “Cascades” is the other major optimizer family with a similar broad goal but some important design differences.

## 2. Where optimization fits in query processing

The query lifecycle shown in the slides is:

- parser
- rewriter
- optimizer
- executor

The **parser** checks correctness and authorization and produces a parse tree. The **rewriter** converts the query into a more canonical form, such as flattening views or replacing some subqueries with joins. The lecture says those two pieces are not the focus here. The focus is the **cost-based optimizer**, which looks at one query block at a time and chooses a low-cost plan for operators such as selection, projection, join, aggregation, and top-level order-by. It uses schema and statistics from the catalog, but the lecture warns that real optimizers are often only approximately optimal because they also depend on heuristics and practical shortcuts.

## 3. The three parts of query optimization

The lecture breaks optimization into three mostly separate concerns:

### Plan space

What plans are even considered for a given query?

### Cost estimation

Given a plan, how do we estimate how expensive it is?

### Search strategy

How do we search the plan space efficiently?

This lecture focuses on the **plan space**. The optimizer’s ideal goal would be to find the plan with the lowest **actual runtime**, but in practice it picks the plan with the lowest **estimated cost**. The lecture emphasizes that even if estimates are imperfect, the optimizer should at least avoid obviously terrible plans.

## 4. Why the plan space is large

A query block can be converted into relational algebra, and relational algebra can be represented as an expression tree. But from there, the optimizer faces two kinds of choices:

- **logical choices**: equivalent ways to rewrite the relational algebra tree
- **physical choices**: different implementations for the same logical operator

That means even one simple SQL query can map to a large number of physically and logically distinct plans. The slides use a small join query over `Reserves` and `Sailors` to make this concrete.

## 5. Relational algebra equivalence rules

The lecture starts building the plan space using equivalence rules.

### Selections

Selections can be:

- **cascaded**: a conjunction of conditions can be split into multiple selections
- **commuted**: the order of stacked selections can be swapped

So a big selection predicate can be broken apart and moved around the tree.

### Projections

Projections can also be **cascaded**, which allows the optimizer to keep only needed attributes earlier in the tree, as long as it preserves attributes required by downstream operators. The lecture asks whether projections commute the way selections do; the point is that projection rewriting is more delicate because removing columns too early can make later operators impossible.

### Cartesian product

Cartesian product is:

- **associative**
- **commutative**

So the optimizer can regroup and reorder products without changing semantics.

### Joins: subtlety

The lecture warns that joins are not as simple as just saying “joins are associative and commutative.” Since joins are really selections over products, changing the grouping or order can accidentally introduce or remove an implicit cross product, or make a predicate illegal because the needed attributes are not present at the right place in the tree. The slides give the example with relations `R(a,z)`, `S(a,b)`, and `T(b,y)` to show that careless join reordering can either become illegal or lose a join condition. The correct rewrite may require turning a join tree into a join over a cross product with a larger combined predicate.

The lecture then illustrates that for a three-way query like:

```sql
SELECT *
FROM R, S, T
WHERE R.a = S.a
AND S.b = T.b;
```

some join orders avoid cross products entirely, while others force them. This is a major reason join ordering matters so much.

## 6. Heuristics used to shrink the plan space

After giving exact equivalence rules, the lecture introduces common heuristics that restrict attention to plans that are usually better.

### Selection pushdown

Push selections as early as possible, as soon as the relevant columns are available. The reason is simple: selection is cheap, joins are expensive, and early filtering reduces intermediate result sizes.

### Projection pushdown

Push projections down too, but carefully. Keep only the columns needed to evaluate later operators. This reduces tuple width, which can reduce I/O and sometimes even change how many pages a result occupies.

### Avoid Cartesian products

Given a choice, prefer real theta/equi joins to cross products. The lecture notes there are rare cases where a cross product might not be disastrous, for example if the two multiplied inputs are tiny, but it is still a strong enough rule of thumb that the optimizer will generally use it.

## 7. Physical equivalences

Even after logical rewriting, the same logical plan can have several physical implementations.

For base table access, the optimizer may choose:

- heap scan
- index scan, if a useful index exists

For equijoins, the slides list:

- block nested loop
- index nested loop
- sort-merge join
- Grace hash join

For non-equijoins, the slides emphasize block nested loop as the basic choice.

So the optimizer is not just rearranging algebra; it is also choosing access paths and join algorithms.

## 8. The motivating example

The lecture uses this query:

```sql
SELECT S.sname
FROM Reserves R, Sailors S
WHERE R.sid = S.sid
AND R.bid = 100
AND S.rating > 5
```

The schema statistics are:

- **Reserves**: 1000 pages, 100 tuples/page, 40 bytes/tuple, 100 boats uniformly distributed
- **Sailors**: 500 pages, 80 tuples/page, 50 bytes/tuple, 10 ratings uniformly distributed
- available buffers for joins: **B = 5**
- cost model counts **I/Os only**, treating CPU as free

This example is the heart of the lecture: the optimizer keeps changing one aspect of the plan and recomputing cost.

## 9. Plan 1: basic page nested loops

The first plan is a straightforward one: scan `Sailors`, scan `Reserves`, do a **page nested loop join**, then apply the filters and projection on the fly.

Cost:

- scan `Sailors`: 500 I/Os
- for each page of `Sailors`, scan all of `Reserves`: `500 × 1000`

Total:

**500 + 500×1000 = 500,500 I/Os**

The lecture notes this is not the worst imaginable plan, but it misses important opportunities such as selection pushdown and index use.

## 10. Plan 2: push down `S.rating > 5`

Next, the optimizer pushes the `rating > 5` selection down onto `Sailors` before the join. Since ratings are uniformly distributed across 10 values, about half the `Sailors` pages survive, so the effective outer side becomes about **250 pages** instead of 500.

Cost:

- scan `Sailors`: 500
- for each surviving pageful of high-rated sailors, scan `Reserves`: `250 × 1000`

Total:

**500 + 250×1000 = 250,500 I/Os**

This immediately cuts the cost in half.

## 11. Plan 3: also push down `R.bid = 100` on the inner side

The next rewrite pushes `bid = 100` down onto `Reserves`, but still keeps `Reserves` as the **inner side** of the page nested loop join. The lecture shows that this does **not** save I/Os: even though fewer tuples qualify, the join still rescans the same 1000 pages of `Reserves` each time. The filter is applied on the fly, but the pages still have to be read.

So the cost remains:

**250,500 I/Os**

This is an important lesson: a logical improvement does not always reduce physical I/O, depending on where the operator sits.

## 12. Plan 4: change the join order

The lecture then flips the join order so that filtered `Reserves` becomes the **outer** relation and `Sailors` becomes inner.

Since `bid = 100` picks one boat out of 100, the qualifying `Reserves` tuples occupy about **10 pages**. So now the plan is:

- scan `Reserves`: 1000 I/Os
- for each pageful of qualifying `Reserves`, scan all of `Sailors`: `10 × 500`

Total:

**1000 + 10×500 = 6000 I/Os**

This is dramatically better than 250,500 and shows how much **join order** matters.

## 13. Plan 5: materialize the filtered inner relation

The lecture then asks: if selection pushdown on the inner side did not help because the filter was applied on the fly, what if we **materialize** the filtered inner relation first?

In this plan, the optimizer:

- scans `Reserves`
- scans `Sailors`
- filters high-rated sailors
- writes them out as a temp table `T1`
- then repeatedly scans `T1` as the inner input

High-rated sailors occupy about **250 pages**, so:

Total cost:

- scan `Reserves`: 1000
- scan `Sailors`: 500
- write temp `T1`: 250
- for each of 10 qualifying pages of `Reserves`, scan `T1`: `10 × 250`

Total:

**1000 + 500 + 250 + 10×250 = 4250 I/Os**

Materialization helps because it shrinks the repeatedly scanned inner relation.

## 14. Plan 6: flip join order again, with materialization

Now the optimizer materializes the **filtered `Reserves`** result instead, then uses high-rated `Sailors` as the outer relation.

Qualifying `Reserves` for `bid = 100` occupy about **10 pages**, while high-rated `Sailors` occupy about **250 pages**.

Total cost:

- scan `Sailors`: 500
- scan `Reserves`: 1000
- materialize temp `T1`: 10
- for each pageful of high-rated sailors, scan `T1`: `250 × 10`

Total:

**500 + 1000 + 10 + 250×10 = 4010 I/Os**

This is better than the previous materialization plan because the repeatedly scanned temp table is now much smaller.

## 15. Plan 7: switch to sort-merge join

The lecture then keeps the pushed-down filters but changes the join algorithm from nested loops to **sort-merge join**.

Now the optimizer must:

- scan both base relations
- sort filtered `Reserves` (10 pages)
- sort filtered `Sailors` (250 pages)
- merge the two sorted streams

With `B = 5` buffers:

- filtered `Reserves` needs **2 passes** of sorting
- filtered `Sailors` needs **4 passes**
- final merge reads 10 + 250 = 260 pages

The slide computes:

- scan base tables: `1000 + 500`
- sort reserves: `10 + 2×10`
- sort sailors: `250 + 3×2×250`
- merge: `10 + 250`

Total:

**3540 I/Os**

So sort-merge beats the best page-nested-loops plan so far.

## 16. Plan 8: switch to block nested loop join

The lecture next returns to the best page nested loop shape and changes only the join algorithm to **block nested loop**.

Using `B = 5`, the block size is `B - 2 = 3` pages. The outer side has about **250 pages** of high-rated sailors, so the number of outer chunks is `ceil(250/3) = 84`. The inner temp table is about **10 pages**.

Cost:

- scan `Sailors`: 500
- scan `Reserves`: 1000
- write temp `T1`: 10
- block nested loop phase: `84 × 10`

Total:

**500 + 1000 + 10 + 84×10 = 2350 I/Os**

This is a big improvement over sort-merge in this example.

## 17. Plan 9: projection cascade plus reordering

The lecture then applies **projection pushdown**, which is the cleverest logical improvement in the example.

Instead of carrying full `Reserves` tuples after filtering `bid = 100`, the plan projects them down to just `sid`. Since `sid` is only 4 bytes while a full `Reserves` tuple is 40 bytes, the filtered `Reserves` result shrinks from about **10 pages to 1 page**. The lecture explicitly points this out.

With this shrinkage:

- the projected filtered `Reserves` side fits into just **one block**
- so the block nested loop join only scans `Sailors` once

Total:

- scan `Reserves`: 1000
- scan `Sailors`: 500

Total:

**1500 I/Os**

This is the best plan so far without using indexes. The lecture even says you cannot do much better without them.

## 18. Indexes make it even better

Finally, the lecture introduces indexes:

- `Reserves.bid` has a **clustered** index
- `Sailors.sid` has an **unclustered** index
- assume Alt-2 indexes fit in memory

The chosen plan is:

- use the clustered index on `Reserves.bid` to retrieve the tuples for `bid = 100`
- for each matching `Reserves` tuple, use an **index nested loop join** into `Sailors.sid`
- check `rating > 5` on the fetched sailor tuple and project `sname`

Cost:

- clustered index on `Reserves.bid` touches about **10 pages**
- there are about **1000 qualifying `Reserves` tuples**
- for each one, fetch the matching sailor tuple with roughly **1 I/O**

Total:

**10 + 1000 = 1010 I/Os**

This is the best plan in the lecture’s running example.

## 19. The full cost progression

The lecture summarizes the explored plans like this:

- basic page nested loops: **500,500**
- selection pushdown on left: **250,500**
- more selection pushdown on right: **250,500**
- join ordering: **6000**
- materializing inner loop: **4250**
- join ordering again with materialization: **4010**
- sort-merge join: **3540**
- block nested loops: **2350**
- projection cascade plus reordering: **1500**
- index nested loops: **1010**

The lecture stresses that this is **still only a subset** of the possible plans for this one query.

## 20. Core lessons from the lecture

The most important ideas are these.

### There are many plans, even for simple queries

A single SQL query may have many equivalent logical forms and many physical implementations. That is why optimization is hard.

### Logical rewrites matter

Selection pushdown, projection pushdown, and avoiding cross products can dramatically change intermediate result sizes and therefore cost.

### Physical operator choice matters

Changing just the join algorithm can turn a decent plan into a much better one.

### Join order matters enormously

The example shows costs changing by orders of magnitude when the outer and inner sides are swapped.

### Materialization can help

Especially when it shrinks a relation that would otherwise be rescanned many times.

### Projection pushdown can reduce pages, not just columns

This is one of the strongest insights in the example: removing unneeded columns can shrink a result enough to completely change join behavior.

### Indexes can dominate everything else

A good clustered index plus the right join method can beat all non-index plans.

## 21. Final takeaway

The lecture ends by emphasizing that manual query planning is tedious and technical, and that although engineers often think they can guess a good plan by intuition, it is not obvious they reliably can. Machines are better than people at enumerating many options, and later lectures will show how optimizers use simplifying assumptions so they can search a reasonable subset of this huge plan space.

If you want, I can turn this into a **one-page exam cheat sheet** with all the plan costs and the logic behind each rewrite.



# Lecture 13 - Query Optimization II: Cost and Search (3/9)

## 1. Big picture

The lecture begins by reviewing the full optimization story. Given a closed set of relational operators and physical implementations, an optimizer needs three things: a way to generate candidate plans, a way to estimate their cost using formulas and size estimates, and a search method to sift through the candidates and find a low-cost one. The deck explicitly frames this as the System R optimizer’s big picture: prune the plan space with heuristics, estimate costs approximately, and use dynamic programming to search.

It also reminds you of the previous lecture’s motivating example, where many plans for the same join query had wildly different costs, ranging from over **500,000 I/Os** down to about **1,010 I/Os** with a good indexed plan. That recap motivates why costing and searching matter: even after pruning, there are still many plausible plans.

## 2. Units of optimization: query blocks

System R does **not** optimize an entire SQL statement all at once. It breaks a query into **query blocks** and optimizes one block at a time. A nested subquery may form its own block; if it is uncorrelated, it can be computed once, while correlated subqueries behave more like repeated function calls unless they can be decorrelated using relational-algebra equivalences.

For each block, the optimizer considers:

- all relevant access methods for each base relation, and
- all **left-deep join trees**, where the right child of every join is a base table.

The reason for focusing on **left-deep trees** is to shrink the search space and to favor plans that can be **fully pipelined**, meaning intermediate results need not be written to temp files. The lecture notes that not every left-deep plan is fully pipelined—for example, sort-merge join may still block—but left-deep trees are a very effective restriction.

## 3. Physical properties and “interesting orders”

A major idea in this lecture is that a plan is not described only by its cost and output relation. It may also produce useful **physical properties**. The two properties emphasized are:

- **sort order**
- **hash grouping**

Some operators produce these properties, some require them, and some preserve them. For example:

- an **index scan** can produce sorted output,
- **sort** obviously produces sorted output,
- **hashing** can produce grouping,
- **merge join** requires sorted input and can preserve order,
- **index nested loop join** preserves the sort order of its outer input.

This matters because a plan that is slightly more expensive locally may be better globally if it produces an **interesting order** that can be reused later by `ORDER BY`, `GROUP BY`, or a downstream merge join. That is why the optimizer may keep more than one best plan for the same subset of tables.

## 4. Cost estimation: what must be estimated

Once the plan space is fixed, the optimizer must assign each plan an estimated cost. The lecture says we can no longer ignore computation cost entirely. In System R, the cost is boiled down to a single number:

**#I/Os + CPU-factor × #tuples processed**.

To estimate the cost of a plan tree, the optimizer must know:

- the cost of each operator implementation,
- the **input cardinalities** to those operators,
- the **output size** of each intermediate result, since that becomes the input size for downstream operators.

So costing depends critically on **size estimation**, which in turn depends on table statistics and selectivity estimates. The lecture explicitly says that imperfect estimates are acceptable as long as they let us compare plans reasonably well.

## 5. Catalog statistics

To do size estimation, the optimizer needs information from the system catalog. The lecture lists the core statistics a catalog typically contains:

- `NTuples`: number of tuples in a table
- `NPages`: number of disk pages
- `Low/High`: minimum and maximum value in a column
- `NKeys`: number of distinct values in a column
- `IHeight`: index height
- `INPages`: number of index pages.

These statistics are updated periodically rather than continuously, because exact maintenance would be too expensive and the optimizer is already making approximate decisions anyway. The lecture notes that newer systems often store richer statistics, especially histograms over data values.

## 6. Selectivity and output size

The lecture defines **selectivity** (also called **reduction factor** in the book) as:

**selectivity = |output| / |input|**, always between 0 and 1.

The general idea is:

**result size = maximum possible size × product of selectivities of predicates**.

For simple predicates, the classic System R estimates are:

- `col = value`

    selectivity = `1 / NKeys(col)`

- `col > value`

    selectivity = `(High(col) - value) / (High(col) - Low(col) + 1)`

- `col1 = col2`

    selectivity = `1 / MAX(NKeys(col1), NKeys(col2))`

If no information is available, the lecture says to assume something like **1/10** as a rough default.

The `1 / MAX(...)` formula for equality between two columns is justified intuitively with the bunny-ear example in the slides: if one side has 2 distinct values and the other has 10, the chance of a match is governed by the more diverse side, giving `1 / 10 = 1 / MAX(2,10)`.

## 7. Better selectivity estimation with histograms

The lecture then improves on the original Selinger formulas using **histograms**. It contrasts:

- **equiwidth histograms**, where buckets cover equal value ranges, and
- **equidepth histograms**, where buckets contain roughly equal numbers of tuples.

The key assumption for histogram-based estimation is **uniformity within a bucket**: once a predicate cuts through a bucket, the optimizer assumes tuples are spread uniformly inside that bucket, so a fraction of the value range corresponds to the same fraction of the count.

The examples show how to estimate predicates like `p > 99` or `age < 26` by summing full buckets and taking a fractional contribution from the partially overlapping bucket. For `age < 26`, the lecture computes `46/100 = 46%` using this within-bin uniformity assumption.

## 8. Combining predicates

For more complex predicates, the lecture assumes **independence** between conditions unless there is evidence otherwise.

Using that assumption:

- `sel(p1 AND p2) = sel(p1) × sel(p2)`
- `sel(p1 OR p2) = sel(p1) + sel(p2) - sel(p1)×sel(p2)`
- `sel(NOT p1) = 1 - sel(p1)`

The slides work out examples:

- `p > 99 AND age < 26` gives `50% × 46% = 23%`
- `p > 99 OR age < 26` gives `50% + 46% - 50%×46% = 73%`.

The lecture stresses that joins are not really a special case. Since `R ⋈p S` is equivalent to `σp(R × S)`, join cardinality is just:

**`sel(p) × |R| × |S|`**, or with extra pushed-down predicates, the product of all relevant selectivities times the product of base sizes.

## 9. Summary of selectivity estimation methods

The lecture provides a side-by-side summary:

### Original System R style

- `col = value` → `1 / uniq-keys(col)`
- `col1 = col2` → `1 / MAX(uniq-keys(col1), uniq-keys(col2))`
- `col > value` → based on `High` and `Low`.

### Histogram style

- `col = value` → estimate from the bucket containing the value
- `col1 = col2` → conceptually break into disjunction over equal values
- `col > value` → sum the heights of bins above the threshold, using a uniformity assumption within the partially overlapping bin.

The lecture’s conceptual summary is: output size equals input size times selectivity, and accurate costing depends on having decent selectivity estimates.

## 10. Costing single-relation plans

Before handling joins, the optimizer must enumerate and cost **single-relation access paths**.

For a single-table query, it considers each access path—heap/file scan, matching index, etc.—and picks the cheapest. The lecture recalls basic index cost formulas, then simplifies the decision rules for the optimizer.

The approximate costs given are:

- **sequential scan**: `NPages(R)`
- **index on primary key matching a selection**: roughly `Height(I) + 1`, plus one more for a B+ tree lookup
- **clustered index matching a selection**: about `(NPages(I) + NPages(R)) × selectivity`
- **non-clustered index matching a selection**: about `(NPages(I) + NTuples(R)) × selectivity`.

The lecture also reminds you that if duplicate elimination is required, you must add that cost too.

## 11. Example: clustered vs unclustered index

The single-table example is:

```sql
SELECT S.sid
FROM Sailors S
WHERE S.rating = 8
```

Using the sample stats:

- `Sailors` has 500 pages, 40,000 tuples, and 10 rating values.

If there is an index on `rating`:

- cardinality estimate is `(1/10) × 40,000 = 4,000 tuples`
- with a **clustered** index, cost is about `(1/10) × (50 + 500) = 55 pages`
- with an **unclustered** index, cost is about `(1/10) × (50 + 40,000) = 4,005 pages`.

That example shows one of the most important lessons in physical design: an unclustered index can be much worse than a file scan if many tuples qualify. The file scan only costs **500 pages**, so it beats the unclustered `rating` index.

The slides also point out that an index on `sid` would not help for this predicate because nearly all tuples/pages would have to be retrieved anyway.

## 12. Enumerating join plans: left-deep dynamic programming

For multiple relations, System R enumerates **left-deep join plans**. Such plans differ in:

- the order of relations,
- the access path at each leaf,
- the join algorithm at each join node.

The search is organized into **passes**:

- **Pass 1**: find best 1-relation plan for each relation
- **Pass 2**: find best 2-relation plans by combining a best 1-way plan with another base table
- ...
- **Pass i**: find best i-way plans by combining best `(i-1)`-way plans with best 1-way plans
- ...
- final pass: get the best overall plan.

This works because of the **principle of optimality**: the best overall left-deep plan can be built from the best subplans. The lecture gives the `A,B,C` example: the best plan over three tables must be one of:

- best plan for `(A join B)` joined with `C`
- best plan for `(A join C)` joined with `B`
- best plan for `(B join C)` joined with `A`.

That is what makes dynamic programming possible.

## 13. The dynamic programming table

The lecture represents the DP memo table as keyed by the **subset of tables** in the `FROM` clause. For each subset, the optimizer stores the best known plan and its cost.

But because of **interesting orders**, it may keep multiple entries for the same subset:

- best unordered plan
- best plan for each interesting sort order.

The slides explicitly show a case where a plan with higher local cost is still retained because its output order may make a later operator cheap or free. This is one of the most important subtleties of the System R optimizer.

## 14. What counts as an interesting order

An order is “interesting” if it can be used later in the query, for example:

- `ORDER BY` attributes
- `GROUP BY` attributes
- attributes used in future joins, especially if a later merge join might benefit.

So the optimizer does not just remember “the cheapest plan so far.” It remembers “the cheapest plan so far that produces order X,” if X might matter downstream.

## 15. Avoiding Cartesian products during search

When generating larger left-deep plans, System R tries to avoid cross products. The lecture’s rule is:

When combining an `(i−1)`-way subplan with another table, only consider it if:

- there is a join condition between them, or
- all predicates in the `WHERE` clause have already been used up in the `(i−1)`-way subplan.

This is an important pruning rule: it makes the search dramatically smaller and avoids many obviously bad plans.

## 16. Worked enumeration example with Sailors, Reserves, Boats

The deck walks through a three-table example:

```sql
SELECT S.sid, COUNT(*) AS number
FROM Sailors S, Reserves R, Boats B
WHERE S.sid = R.sid
AND R.bid = B.bid
AND B.color = "red"
GROUP BY S.sid
```

Available indexes:

- `Sailors`: B+ tree on `sid`
- `Reserves`: clustered B+ tree on `bid`, B+ tree on `sid`
- `Boats`: B+ tree on `color`.

### Pass 1

The optimizer finds the best single-relation plans:

- file scans for `Sailors` and `Reserves`
- index scan on `Boats.color`
- and also index-based access paths that produce interesting orders such as sorted-by-`sid` or sorted-by-`bid`.

The lecture explicitly says that `Boats.color` output sorted on color is **not** an interesting order here, but the index can still be worthwhile because it supports the selection `color = 'red'`.

### Pass 2

For each pass-1 plan, for each table not yet included, for each access path on that table, and for each join method, the optimizer generates a 2-way candidate plan and retains the cheapest per relation subset and interesting order. The slides give pseudocode for this enumeration process.

### Pass 3

Using pass-2 plans as outers, it adds the third relation the same way. Then it handles the `GROUP BY`/aggregate either by using an already sorted plan on `sid` or by adding a sort/hash operator if needed. Finally it picks the cheapest overall plan.

This example ties together all three themes:

- access-path choices,
- interesting orders,
- bottom-up dynamic programming.

## 17. What to remember about System R search

The lecture’s main takeaways for the optimizer itself are:

- single-table plans are the base case;
- multi-table plans are built bottom-up from the base case;
- selections and projections should be considered as early as possible;
- for each subset of relations, keep the best plan for each interesting order, not just the single cheapest plan overall;
- despite all pruning, the algorithm is still exponential in the number of tables.

That last point is important: dynamic programming helps enormously, but join-order optimization is still fundamentally hard.

## 18. Why understanding the optimizer matters

The lecture explicitly says that once you understand this material, you can:

- build an optimizer,
- understand why one plan was chosen over another,
- design tables and indexes better,
- avoid weak spots in a specific optimizer,
- and sometimes “coax” the optimizer toward a better plan.

This is why query optimization is not just theory. It is central to practical DB design.

---

## 19. Bonus section: physical database design

The later part of the file transitions into **Relational Query Optimization III: Physical Database Design**. The key message is that the optimizer can only do so much; the **DBA** still needs to make good physical design choices, especially about indexes and clustering. Good DBAs understand optimizers well.

### Index selection

The lecture suggests a greedy strategy:

- consider the important queries,
- find the current best plan,
- see whether adding an index would improve it,
- and only create the index if the improvement is worth the extra update cost and disk space.

### Issues in choosing indexes

Important considerations include:

- attributes in `WHERE` clauses are natural index candidates,
- range queries care a lot about clustering,
- equality queries sometimes care about clustering too if there are many duplicates,
- only one clustered index is possible per relation, so choose it carefully,
- choose indexes that help many queries, not just one.

### Worked department/employee example

The examples show that:

- an index on `Dept.dname` supports the filter `dname='Toy'`,
- once `Dept` is filtered, an index on `Dept.dno` is not that important,
- but an index on `Emp.dno` can be valuable for an index nested loop join from filtered `Dept` into `Emp`,
- however, if there is already an index on `Emp.age` and the query also filters `E.age=25`, the motivation for an additional `Emp.dno` index becomes weaker.

### Index tuning “wizards”

The lecture notes that many DBMSs now have automated index advisors. Their basic idea is to use a workload of queries and the optimizer’s cost model to estimate the workload cost under different hypothetical index sets, then pick a good set using heuristics because the search space is enormous. The slides even mention newer approaches using deep learning.

### Tuning queries and views

If a query runs slower than expected, the lecture recommends:

- check whether clustering has degraded,
- check whether statistics are stale,
- inspect the actual plan with tools like `EXPLAIN`,
- consider rewriting the query or changing indexes if the optimizer missed a better plan.

It also lists common optimizer weak spots:

- null tests,
- arithmetic or string expressions,
- OR predicates,
- complex subqueries,
- failed cost estimation in large joins,
- and missing physical operators such as index-only strategies.

## 20. Final takeaways

The most important things from the deck are:

1. Query optimization has **three parts**: plan space, cost estimation, and search.
2. System R prunes the plan space with heuristics like **left-deep trees**, **selection/projection pushdown**, and **avoiding Cartesian products**.
3. Cost estimation depends on **catalog statistics**, **selectivity estimation**, and **operator cost formulas**.
4. Basic selectivity estimation assumes **uniformity** and **independence**; histograms improve accuracy.
5. Dynamic programming uses the **principle of optimality** to build best plans bottom-up.
6. The optimizer must preserve not just cheap plans, but cheap plans with **interesting orders**.
7. Understanding the optimizer is essential for **index design**, **query tuning**, and **DBA work**.

If you want, I can turn this into a **clean exam cheat sheet** with just the formulas, assumptions, and DP algorithm steps.

# Lecture 14 - Transactions and Concurrency I (3/11)

## 1. Where this lecture fits in the DBMS

The lecture says the class has basically finished the “core” DBMS stack—SQL client, query parsing and optimization, relational operators, files/indexes, buffer management, and disk space management—but that is still not enough for a real system. A DBMS also has to support **many users at once** and remain **correct and reliable under failures**. That is the role of the **transaction manager**, which the slides decompose into two big pieces: **lock manager** for concurrency and **logging & recovery** for reliability. The architecture diagrams on pages 2–4 show this as the next major layer added beneath multiple DBMS clients.

## 2. Why applications need transactions

The lecture emphasizes that real applications are not just one SQL statement at a time. They are made of **many related statements** triggered by user behavior, and many users may run them concurrently. For example, “transfer money from checking to savings” is not one primitive operation in SQL; it is several reads and writes that together represent one logical task. Without an explicit transaction mechanism, those statements can interleave with other users’ operations in bad ways.

The lecture frames the whole topic as two major system responsibilities:

- **Concurrency control**: make concurrent execution fast but correct.
- **Recovery**: make the database robust to crashes, aborted transactions, and failures.

A recurring message is that these guarantees are there to help the **programmer**. The DBMS handles interference and failure so that application writers can think at a higher level.

## 3. What can go wrong without transactions

The lecture gives several examples of anomalies that occur when statements from different users are interleaved carelessly.

### Inconsistent read / write-read conflict

One application is moving money from advertising to inventory and salaries using multiple `UPDATE`s. Another application reads the sum of the budget in the middle. If the read happens after money has been subtracted from one category but before it has been added to the others, the total budget appears to shrink temporarily. The slides call this an **inconsistent read**, also described as a **write-read conflict**. The key lesson is that **order matters**, and users need a way to say whether such intermediate states are acceptable.

### Unrepeatable read / read-write conflict

One application reads a product’s inventory, then another application updates it to zero, and then the first application reads the same logical item again as part of a derived computation. The second read sees a different value. The slides call this an **unrepeatable read**, also labeled a **read-write conflict**.

### Dirty read / write-read conflict

One user writes a huge value into an account but is then **aborted** by the system. Another user reads that uncommitted value before the abort and acts on it. The slides call this a **dirty read**. The problem is that the second user observed a value that should never have become visible, because the writing transaction never committed.

### Lost update / write-write conflict

Two applications both update the same accounts. Each one’s logic is individually fine, and each would preserve the total balance if executed alone. But with the wrong interleaving, one transaction overwrites part of the other’s work, and the final total becomes wrong. The slides call this a **lost update**, a **write-write conflict**.

### Partial completion after crash

The lecture also gives the “buying concert tickets” style example: you fill out the form, submit, see your money deducted, and then your browser crashes. The lesson stated explicitly on the slide is that the DBMS must ensure changes are **all or nothing**. Partial effects are unacceptable.

These examples motivate the line on page 12: **“We need TRANSACTIONS!”**

## 4. What a transaction is

A **transaction** is defined as a sequence of multiple actions executed as one **atomic unit**. From the application’s SQL-level perspective, it looks like:

- begin transaction
- sequence of SQL statements
- end transaction.

The examples given are:

- transferring money between accounts
- booking a flight, hotel, and car together.

The lecture then refines this into the DBMS’s internal view:

- a transaction is the DBMS’s abstract view of an application activity,
- it is modeled as a sequence of **reads and writes of database objects**,
- it is a batch of work that must **commit or abort as an atomic unit**,
- and the **transaction manager** controls its execution.

A very important point is that **program logic is invisible to the DBMS**. The DBMS only sees what objects are read and written. The application may do arbitrary computation in between, but the DBMS reasons only about the DB-level actions.

## 5. ACID properties

The lecture introduces the classic **ACID** mnemonic:

- **Atomicity**: all actions happen, or none happen.
- **Consistency**: if the database starts consistent, it ends consistent.
- **Isolation**: each transaction’s execution is isolated from others.
- **Durability**: once committed, effects persist.

The slide explicitly warns that ACID is a mnemonic, not a full formal model, and the rest of the lecture starts making pieces of it more precise.

## 6. Isolation

The lecture first zooms in on **isolation**, which is the concurrency side of transactions.

The DBMS interleaves actions from many transactions, but it should do so in a way that makes each transaction behave **as if it ran by itself**. That means concurrent accesses should have no visible effect on a transaction’s behavior; the overall outcome must match **some serial order** of the transactions. The lecture says users and programmers should be able to reason about their transactions **in isolation**, without considering the detailed effects of other transactions running at the same time.

This is the high-level intuition behind concurrency control.

## 7. Atomicity and durability

The lecture then focuses on the failure side.

A transaction can end in two ways:

- **commit** after completing all actions,
- **abort**, either requested by the application, forced by the DBMS, or caused effectively by a crash during execution.

The DBMS must enforce:

- **Atomicity**: if the transaction aborts, none of its partial effects should remain.
- **Durability**: if the transaction commits, its effects must survive failures.

The slides say the DBMS typically achieves this through **logging**:

- **undo** actions of aborted or failed transactions,
- **redo** actions of committed transactions whose effects were not yet fully propagated to disk at the moment of crash.

The money-transfer example makes this concrete. If the system crashes after debiting one account but before crediting the other, money appears to vanish unless the DBMS undoes the partial transaction. Conversely, once the user is told the transfer committed, the DBMS must guarantee it survives failure.

## 8. Consistency

The lecture treats **consistency** differently from the others. The idea is:

- the database has integrity constraints, such as primary keys and foreign keys,
- a transaction should take the DB from one **consistent state** to another,
- and transactions that violate integrity constraints are aborted.

So consistency is not purely something the DBMS lock manager “creates” by itself; it depends on the transaction logic and integrity rules. The DBMS helps enforce it by aborting constraint-violating work.

## 9. Summary of the transaction story so far

By page 21, the lecture summarizes that ACID transactions exist to:

- improve performance by allowing concurrency,
- relieve programmers of correctness concerns,
- hide concurrency and failure handling.

It also previews the two implementation mechanisms:

- **concurrency control**, later implemented via **two-phase locking**,
- **recovery**, later implemented via **write-ahead logging (WAL)**.

This lecture then focuses on the concurrency side first.

## 10. Why concurrency control is needed

The naive solution for safety is to run transactions **serially**, one at a time. The lecture explicitly says this is safe but slow. To get better performance, the DBMS must **interleave** transaction actions. That raises the central question:

**When is an interleaved schedule still correct?**

The rest of the lecture formalizes this through schedules and serializability.

## 11. Transaction schedules

A **schedule** is defined as a sequence of actions from one or more transactions. The relevant actions are:

- Begin
- Read
- Write
- Commit
- Abort.

The lecture shows both tabular and string representations. In the compact string notation, by convention:

- only committed transactions are shown,
- and `Begin`/`Commit` are often omitted.

This gives a formal object the DBMS can reason about.

## 12. Serial schedules and schedule equivalence

To define correctness, the lecture starts with the easiest safe case.

A **serial schedule** is one where each transaction runs from start to finish with no intervening actions from any other transaction. That gives complete isolation.

Then it defines two schedules to be **equivalent** if:

- they involve the same transactions,
- each transaction’s internal action order is preserved,
- and they leave the database in the same final state.

This is the basic correctness benchmark: an interleaved schedule is good if it behaves like some serial one.

## 13. Serializability

The central formal notion is:

A schedule **S** is **serializable** if it is equivalent to **some serial schedule**.

This captures the idea from the earlier isolation slides: transactions may interleave, but the result should be as if they had run one-by-one in some order.

## 14. Worked schedule examples

The lecture uses two transactions:

- **T1**: transfer $100 from A to B
- **T2**: add 10% interest to A and B.

### Schedule 1: T1 then T2

This is serial. Final result:

- `A := 1.1*(A - 100)`
- `B := 1.1*(B + 100)`.

### Schedule 2: T2 then T1

Also serial, but different final result:

- `A := (1.1*A) - 100`
- `B := (1.1*B) + 100`.

This matters because it shows that **different serial orders can legitimately produce different results**. Serializability does not mean “there is only one correct answer.” It means the interleaving must match one of the valid serial orders.

### Schedule 3: interleaved but OK

The lecture then gives an interleaved schedule whose final outcome matches Schedule 1. Since it is equivalent to a serial schedule, it is **serializable** even though it is not serial.

This is the whole point of concurrency control: allow interleaving when it is safe.

## 15. Conflicting operations

Checking literal final-state equivalence by brute force is too hard, so the lecture introduces **conflicts**.

Two operations conflict if:

- they belong to different transactions,
- they access the same object,
- and at least one of them is a write.

So the relevant conflict types are:

- read-write,
- write-read,
- write-write.

The lecture points out that the order of **non-conflicting** operations has no effect on the final database state. Therefore, when checking serializability, we only need to worry about the ordering of **conflicting** operations.

## 16. Conflict serializability

This leads to a stronger, more practical notion.

Two schedules are **conflict equivalent** if:

- they have the same actions of the same transactions in the same per-transaction order,
- and every pair of conflicting operations appears in the same relative order in both schedules.

A schedule is **conflict serializable** if it is conflict equivalent to some serial schedule.

The lecture states an important fact:

- every conflict-serializable schedule is serializable,
- but some serializable schedules are **not** conflict serializable.

So conflict serializability is a **conservative test**: it rejects some safe schedules, but it is much easier to enforce efficiently.

## 17. Intuition using swaps of non-conflicting operations

The lecture gives an equivalent intuition:

A schedule is conflict serializable if you can transform it into a serial schedule by repeatedly swapping **adjacent non-conflicting operations** of different transactions.

This is a very useful mental model:

- if two adjacent actions do not conflict, swapping them should not matter,
- if by enough such swaps you can “bubble” the schedule into fully serial form, then it is conflict serializable.

The long example spread across the slides shows such swaps step by step until the schedule becomes serial, proving conflict serializability.

The next example shows a schedule where this is impossible. The slide explicitly says “NO!” and notes that only the order of reads can be swapped, but nothing more, so the schedule is not conflict serializable.

## 18. Dependency graph test

The lecture then introduces the standard graph-based checking method.

A **dependency graph** has:

- one node per transaction,
- an edge from `Ti` to `Tj` if some operation of `Ti` conflicts with some later operation of `Tj`.

The key theorem is:

**A schedule is conflict serializable if and only if its dependency graph is acyclic.**

This is one of the most important formal results in the lecture. The proof idea given is that conflicts are exactly what block the swaps needed to reorder a schedule into serial form. A cycle means no serial ordering can satisfy all conflict constraints at once.

The following example slides build such a graph step by step and show a cyclic dependency, proving the schedule is not conflict serializable.

## 19. View serializability

The lecture then introduces a broader notion: **view serializability**.

Two schedules are **view equivalent** if they preserve three things:

1. the same **initial reads**,
2. the same **dependent reads** (who read values written by whom),
3. the same **final writes** (“winning writes”).

This notion accepts all conflict-serializable schedules and also some additional cases, especially involving **blind writes**. The lecture explicitly says it yields **fewer false negatives** than conflict serializability.

However, it is much harder to enforce efficiently. That is why the DBMS world usually uses **conflict serializability** in practice, even though it is stricter.

## 20. Important comparison of serializability notions

The lecture’s final note on the definitions is:

- **View serializability** allows a few more schedules than conflict serializability.
- It is harder to check and enforce efficiently.
- Neither notion captures every schedule that is “actually OK” in some semantic sense, because they do not understand the meaning of operations or the data—they only reason syntactically about reads and writes.
- **Conflict serializability** is what gets used in practice because it is enforceable efficiently.

This is a very exam-worthy conclusion.

## 21. Big-picture summary of the whole lecture

The lecture covers two layers of understanding.

### High-level transaction guarantees

Transactions are the DBMS abstraction for grouping multiple reads/writes into one logical unit. They provide the familiar **ACID** guarantees:

- atomicity,
- consistency,
- isolation,
- durability.

### Formal concurrency model

To reason about isolation formally, the lecture introduces:

- schedules,
- serial schedules,
- equivalence,
- serializability,
- conflicts,
- conflict serializability,
- dependency graphs,
- and view serializability.

The lecture ends by saying the next topic is **implementing transactions**.

## 22. Highest-yield points to remember

If you are studying this for an exam, the most important takeaways are:

1. A **transaction** is a sequence of DB actions that must commit or abort as one unit.
2. **ACID** = atomicity, consistency, isolation, durability.
3. Concurrency anomalies include **dirty read**, **unrepeatable read**, **lost update**, and inconsistent intermediate reads.
4. A schedule is **serializable** if it is equivalent to some serial schedule.
5. Two operations conflict if they are from different transactions, on the same object, and at least one is a write.
6. A schedule is **conflict serializable** if it is conflict equivalent to a serial schedule.
7. A schedule is conflict serializable **iff** its dependency graph is **acyclic**.
8. **View serializability** is broader but harder to enforce.

If you want, I can turn this into a short **cheat sheet of definitions** or explain **conflict serializability vs view serializability** side by side.

# Lecture 15 - Transactions and Concurrency II (3/18)

## 1. What this lecture is about

The previous lecture defined transactions, ACID, serializability, conflict serializability, and dependency graphs. This lecture moves from **definitions** to **implementation**: how a DBMS actually enforces isolation in practice. The main focus is **lock-based concurrency control**, especially **two-phase locking (2PL)** and **strict 2PL**. The lecture also covers **deadlocks**, **lock modes**, **lock granularity**, **multi-granularity locking with intention locks**, and the **phantom problem**.

The lecture notes that many concurrency-control schemes exist, but it intentionally focuses on locking. It briefly mentions alternatives such as **optimistic concurrency control** and **timestamp-ordered multiversion concurrency control**, but says those are not studied here.

## 2. What a “lock” means in a DBMS

The lecture is careful to explain that a DBMS lock is **not** a hardware or cryptographic lock. It is a **synchronization convention inside the DBMS**, much like locks/semaphores from operating systems. The DBMS associates a logical lock with each data element, and transactions must acquire the proper lock before reading or writing that element. If another transaction already holds an incompatible lock, the transaction waits. Eventually the transaction releases its locks.

The lecture says lock-based schemes differ along three dimensions:

- **when** to lock and unlock,
- **what** data element to lock,
- **what happens** when a transaction waits.

That is a good high-level frame for the rest of the lecture.

## 3. What counts as a “data element”

Different systems lock at different granularities. The lecture gives vendor examples:

- some systems lock the **entire database**,
- others lock **individual records**.

This difference matters because there is a tradeoff between:

- **coarse locks**: fewer locks, lower overhead, but more false conflicts,
- **fine locks**: higher concurrency, but more lock-management overhead.

This tradeoff comes back later in the multi-granularity locking section.

## 4. Basic lock and unlock notation

The lecture defines:

- `Li(A)` = transaction `Ti` acquires a lock on element `A`
- `Ui(A)` = transaction `Ti` releases a lock on element `A`.

That notation is then used to show how locking changes schedules.

## 5. Locking alone is not enough

The lecture first shows a non-serializable schedule involving two transactions that both read and write `A` and `B`. It then inserts lock/unlock actions and shows one schedule where blocking forces a conflict-serializable order. But immediately after that, it gives a counterexample: **just using locks** is not enough if transactions are allowed to unlock some items and later acquire new locks. In that case, locking can still permit non-serializable schedules.

This motivates the need for a disciplined lock protocol rather than ad hoc lock use.

## 6. Two-Phase Locking (2PL)

The main rule of **two-phase locking** is:

> In every transaction, all lock requests must precede all unlock requests.

This creates two phases:

- a **growing phase**, where the transaction acquires locks,
- a **shrinking phase**, where it releases locks,
- and once shrinking starts, the transaction cannot acquire any new locks.

The lecture’s example shows that if transactions obey this rule, the resulting schedule becomes **conflict-serializable**.

This is the key implementation result: **2PL enforces conflict serializability**.

## 7. Why 2PL works

The intuition behind 2PL is that it prevents the “lock some, unlock, then later lock new stuff” pattern that allowed bad schedules earlier. By forcing each transaction to finish all of its lock acquisition before it begins releasing, 2PL ensures that the order of conflicting operations is constrained enough to correspond to a serial order. The lecture’s examples are exactly aimed at building that intuition.

## 8. A new problem: recoverability

The lecture then points out that plain 2PL solves only part of the problem. It can give conflict-serializable schedules, but not necessarily **recoverable** ones.

The bad example is:

- `T1` writes `A`,
- `T2` reads `A` before `T1` commits,
- later `T1` aborts,
- but `T2` has already used the dirty value and perhaps even committed.

The slides call this a **non-recoverable schedule**. They emphasize:

- dirty reads of `A` and `B` lead to incorrect writes,
- when `T1` rolls back, its writes are undone,
- but after `T2` commits, the system may no longer be able to undo the resulting corruption.

So conflict serializability alone is not enough. We also need **recoverability**.

## 9. Strict 2PL

The lecture’s stronger rule is **strict two-phase locking**:

> All locks are held until commit/abort; all unlocks are done together with commit/abort.

This is stronger than ordinary 2PL because a transaction never exposes intermediate writes before it either commits or aborts. That prevents dirty reads and makes schedules recoverable. The lecture states the main result clearly:

- **Strict 2PL gives schedules that are both conflict-serializable and recoverable.**

The example on page 17 shows `T2` blocked from reading `A` until `T1` aborts and releases its locks. Only then can `T2` proceed safely.

The lecture also says that real lock-based systems use **strict 2PL** because it is easy to implement:

- before any read/write, insert a lock request,
- release all locks together only at commit or abort.

## 10. Deadlocks

Once transactions wait on locks, another new problem appears: **deadlock**.

The lecture gives the classic example:

- `T1` holds lock on `A`, wants `B`,
- `T2` holds lock on `B`, wants `A`,
- each waits forever.

This is deadlock: no transaction can make progress, yet both continue holding locks that block others.

## 11. Deadlock prevention by resource ordering

The lecture mentions the operating-systems trick of preventing deadlock by imposing a global **resource order**. In OS this might look like “screen < network card < printer.” But the lecture asks why that is problematic for transactions: database transactions read/write data based on query logic, predicates, and access paths, so there is no obvious universal object order that is both natural and efficient for every transaction.

So while resource ordering is a standard idea, it is less natural in DB workloads.

## 12. Deadlock avoidance with priorities

The lecture then presents two classical prevention/avoidance policies based on transaction age (priority = how old the transaction is).

If `Ti` requests a lock held by `Tj`, then:

### Wait-Die

- if `Ti` is older / higher priority, `Ti` waits,
- else `Ti` aborts.

### Wound-Wait

- if `Ti` is older / higher priority, `Tj` aborts,
- else `Ti` waits.

The lecture writes these almost like ternary operators. The key idea is to make waiting/aborting decisions in a way that avoids cycles.

## 13. Deadlock detection

The more common practical approach presented is **deadlock detection**.

The DBMS:

- builds and maintains a **waits-for graph**,
- periodically checks it for cycles.

If there is a cycle, the transactions on that cycle are deadlocked. The system then picks a victim and aborts it—what the lecture informally calls “shooting” a transaction on the cycle.

The example slides gradually build a waits-for graph among four transactions and then show that `T1`, `T2`, and `T3` form a deadlock while `T4` is unaffected. The lecture adds an empirical fact: most deadlock cycles are small, often involving just 2–3 transactions.

## 14. Lock modes: shared and exclusive

So far the lecture had treated locks abstractly, but real DBMSs distinguish different lock **modes**.

The two basic modes are:

- **S** = shared lock, used for **reads**
- **X** = exclusive lock, used for **writes**.

The compatibility matrix is:

- `S` is compatible with `S`
- `S` is not compatible with `X`
- `X` is not compatible with `S`
- `X` is not compatible with `X`.

So many readers can proceed together, but any writer excludes everyone else.

## 15. Lock granularity

The lecture then returns to the question of **what gets locked**.

### Fine-grained locking

Example: tuples.

- high concurrency,
- high overhead in managing many locks.

### Coarse-grained locking

Example: table or whole DB.

- lower overhead,
- but many false conflicts because unrelated operations block each other.

The lecture mentions **lock escalation** as a practical compromise: change granularity as needed, for example promoting many row locks into a table lock when that becomes cheaper overall.

## 16. Multiple granularity locking

The lecture’s solution is **multiple granularity locking**: do not force the same granularity for every transaction.

Instead, data can be viewed as a hierarchy, like:

- database
- tables
- pages
- records.

This is represented as a tree. If a transaction explicitly locks a node, it implicitly locks all descendants in the same mode. That gives flexibility:

- some transactions can lock very coarse nodes,
- others can work at finer levels.

The tradeoff remains:

- lower in the tree = more concurrency, more locks,
- higher in the tree = fewer locks, less concurrency.

The lecture also gives a real-world SQL Server-inspired list of granularities like `RID`, `KEY`, `PAGE`, `TABLE`, `FILE`, and `DATABASE`, showing that commercial systems have a richer hierarchy than the simplified class model.

## 17. Intention lock modes

To make multi-granularity locking work, the lecture introduces three additional modes:

- **IS** = intent to get shared locks below
- **IX** = intent to get exclusive locks below
- **SIX** = shared at this node + intent exclusive below.

The purpose of intention locks is to let the DBMS lock higher-level nodes without scanning all descendants. For example, if one transaction wants an exclusive table lock, the system can notice incompatible intent locks already placed below it.

## 18. Multiple granularity locking protocol

The protocol given is:

- Every transaction starts from the **root** of the hierarchy.
- To get `S` or `IS` on a node, it must hold `IS` or `IX` on the parent.
- To get `X`, `IX`, or `SIX` on a node, it must hold `IX` or `SIX` on the parent.
- Locks must be released in **bottom-up** order.
- Enforce strict 2PL as before.

The lecture states that this protocol is correct because it is equivalent to directly locking all affected leaves, but it is much more efficient.

## 19. Intention-lock compatibility matrix

The full compatibility matrix for `IS`, `IX`, `S`, `SIX`, and `X` is shown in the slides.

The important patterns are:

- `IS` is compatible with everything except `X`
- `IX` is compatible with `IS` and `IX`, but not with `S`, `SIX`, or `X`
- `S` is compatible with `IS` and `S`, but not with `IX`, `SIX`, or `X`
- `SIX` is compatible only with `IS`
- `X` is compatible with nothing except `None`.

The lecture gives a nice rule of thumb:

- two **intent** locks can often coexist,
- but once an actual `S`/`X` claim becomes involved, compatibility gets much tighter.

## 20. Real-world lock compatibility

One slide shows a much larger SQL Server lock compatibility matrix, with additional specialized lock types beyond the simplified course model. The point is not that students should memorize every entry, but that real systems build many practical refinements on top of the same basic ideas.

## 21. The phantom problem

The last major topic is **phantoms**.

So far, conflict serializability assumed a **static set of data elements**, like a fixed set of tuples. But databases are dynamic: transactions can **insert** and **delete** tuples. That creates the phantom problem.

The example is:

- `T1`: `SELECT * FROM Product WHERE color='blue'`
- `T2`: `INSERT INTO Product(name, color) VALUES ('A3', 'blue')`
- `T1`: same `SELECT` again.

Suppose initially there are only two blue products, `A1` and `A2`. On the second read, `T1` now sees a new row `A3`. That is a **phantom**: a tuple invisible during part of the transaction but visible later in the same transaction.

## 22. Why phantoms are subtle

The lecture makes a very important point: this schedule can still look **conflict-serializable** if you model reads only as reads of the old tuples `A1` and `A2`, and the insert as a write of `A3`. Since `T1` never previously touched `A3`, there is no traditional read/write conflict involving that tuple. Yet the behavior is clearly not serializable from the user’s perspective.

So:

- on a **static** database, conflict serializability implies serializability,
- on a **dynamic** database with inserts/deletes, this is no longer enough.

That is one of the deepest conceptual points in the lecture.

## 23. How to deal with phantoms

The lecture lists three solutions:

- **lock the entire table**
- **lock the index entry** for the predicate value, if an index exists
- use **predicate locks**, meaning locks on an arbitrary search condition.

The lecture’s bottom line is that **dealing with phantoms is expensive**. Predicate locking in particular is powerful but costly.

## 24. Final summary of the lecture

The lecture closes by restating the big ideas:

- Correctness criterion for isolation is **serializability**.
- In practice, systems usually enforce the more manageable notion of **conflict serializability**.
- **2PL** and especially **strict 2PL** implement conflict control directly through locks.
- The **lock manager** tracks issued locks.
- **Deadlocks** are a natural side effect and must be prevented, avoided, or detected.
- **Multi-granularity locking** lets systems trade off concurrency vs lock overhead.
- There is still more to the story beyond this lecture, including optimistic, multiversion, and timestamp-based methods, plus latching and phantom-handling details.

## 25. Highest-yield takeaways

If you are studying this for an exam, these are the most important points:

1. **2PL rule**: all lock requests before all unlock requests.
2. **2PL guarantees conflict serializability**.
3. **Strict 2PL rule**: hold all locks until commit/abort.
4. **Strict 2PL guarantees both conflict serializability and recoverability**.
5. **Deadlock** happens when transactions wait on each other cyclically.
6. Deadlocks can be handled by **wait-die**, **wound-wait**, or **detection via waits-for graph**.
7. Basic lock modes are **S** and **X**; `S` is compatible only with `S`.
8. Multi-granularity locking uses **IS, IX, SIX** plus a tree protocol.
9. **Phantoms** arise when predicates are re-evaluated after inserts/deletes.
10. Conflict serializability is enough for static data, but not for dynamic databases with phantoms.

If you want, I can turn this into a **side-by-side table of 2PL vs strict 2PL vs phantoms**.

# Lecture 16 - Recovery I (3/30)

ACID

- Atomicity → all actions in the transaction (txn) happen or none happen
    - user explicitly aborts, failed consistency check, deadlock
    - No-Steal → unable to write to disk until txn is complete
        - needs no undo, says complete is complete
    - No-Force → can display success txn, but does not need to write to disk
        - need redo, list of past txns so that txns are never lost
- Consistency → database must be consistent after and before the txn
- Isolation → action of one txn, should be independent of others
- Durability → if txns commit, its effects persists

# Lecture 17 - Recovery II

### **1. Core Concept: Write-Ahead Logging (WAL)**

The foundation of ARIES is the Write-Ahead Log, an append-only file separate from data pages.

- **Purpose:** It ensures **Durability** by redoing committed transactions and **Atomicity** by undoing those that did not commit.
- **Mechanism:** Every update, commit, or abort must be recorded in the log before the corresponding data is flushed to disk.

### **2. Checkpointing: Reducing Recovery Overhead**

To avoid scanning the entire log during a crash, ARIES uses "Fuzzy Checkpointing".

- **Fuzzy vs. Standard:** Unlike standard checkpoints that "freeze" the database, fuzzy checkpointing allows the system to continue processing transactions.
- **Key Data Structures:** It periodically saves the **Dirty Page Table (DPT)** and the **Transactions Table** to disk.
    - **Dirty Page Table (DPT):** Tracks pages in memory that have been modified but not yet flushed to disk, recording the **recLSN** (recovery LSN)—the first action that made the page dirty.
    - **Transactions Table:** Tracks all active transactions and their **lastLSN**.

### **3. Logical Sequencing: LSNs and Linked Lists**

ARIES identifies every log record with a **Log Sequence Number (LSN)**.

- **PageLSN:** Each data page stores the LSN of the most recent update made to it, allowing the system to compare the page state with the log.
- **prevLSN:** Every log record contains the LSN of the transaction's previous action, creating a backwards linked list that makes it possible to trace a transaction's history during undo operations.

### **4. The Three Phases of ARIES Recovery**

Recovery from a crash is performed in three sequential passes over the log:

| **Phase**    | **Direction** | **Key Objective**                                                                                                                                                 |
| ------------ | ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Analysis** | Forward       | Reconstructs the DPT and Transactions Table from the last checkpoint to identify "loser" transactions and determine where to start the Redo phase (**firstLSN**). |
| **Redo**     | Forward       | Replays history by re-executing all operations from the **firstLSN** forward to bring the database to its exact state at the time of the crash.                   |
| **Undo**     | Backward      | Unrolls the effects of all "loser" (incomplete) transactions by scanning backward from the end of the log.                                                        |

### **5. Handling Crashes During Recovery**

ARIES is designed to be resilient even if the system crashes again during the recovery process:

- **Idempotent Redo:** Redo operations can be performed multiple times without changing the result.
- **Compensation Log Records (CLRs):** During the Undo phase, the algorithm writes CLRs to record each undo action. If a crash occurs during Undo, the system simply **redos the undos** recorded in the CLRs rather than trying to undo them again.

# Lecture 18 - Parallel Query Processing

text

# Lecture 19 - 

text

# Lecture 20 - 

text

# Lecture 21 - 

text

# Lecture 22 - 

text

# Lecture 23 - 

text

# Lecture 24 - 

text

# Lecture 25 - 

text

# FINAL Study Guide

# 1) SQL Part 1 — Basic Queries

### Core terms

- **Table (relation)** = set of rows
- **Row (tuple)** = record
- **Column (attribute)** = field

### Query skeleton (what each clause does)

```sql
SELECT <cols>
FROM <table>
WHERE <row_predicate>
GROUP BY <cols>
HAVING <group_predicate>
ORDER BY <cols> [DESC]
LIMIT <n>;
```

### “Execution reasoning order” (for mental simulation)

- Think: clauses apply **in written order**, **except `SELECT` happens last** (useful for step-by-step reasoning).

    Practical mental order:

- `FROM` → `WHERE` → `GROUP BY` → `HAVING` → **`SELECT`** → `ORDER BY` → `LIMIT`-

### Projection & duplicates

- **Projection**: pick columns with `SELECT`.
- **Remove duplicates**: `SELECT DISTINCT ...`

### Filtering

```sql
WHERE age >= 18 AND num_dogs > 3;
```

- Boolean precedence: `NOT` > `AND` > `OR` (use parentheses to avoid ambiguity).

### NULL (high-frequency exam pitfall)

- `NULL` = unknown/missing.
- Any comparison/arithmetic with `NULL` → `NULL` (e.g., `x > 3` when `x` is NULL gives NULL).
- **Never** do `x = NULL`. Use:
    - `x IS NULL` / `x IS NOT NULL`
- `WHERE NULL` behaves like `WHERE FALSE` (row is excluded).
- Boolean short-circuit rules: expression can evaluate to `TRUE`, `FALSE`, or `NULL` depending on whether NULL matters.

### Aggregates

- Common: `SUM, AVG, MIN, MAX, COUNT`
- Aggregates ignore `NULL` **except** `COUNT(*)`
    - `COUNT(col)` counts non-NULL values in `col`
    - `COUNT(*)` counts rows

### GROUP BY / HAVING

Template:

```sql
SELECT group_col, AGG(col)
FROM T
WHERE ...        -- filters rows BEFORE groups form
GROUP BY group_col
HAVING ...;      -- filters groups AFTER grouping
```

**Legality rule:** If you use `GROUP BY`, your `SELECT` list must contain only:

- grouped columns, and/or
- aggregated expressions

    Otherwise you get an illegal/mismatched-result query.

### Ordering & limiting

- Without `ORDER BY`, row order is nondeterministic.
- `ORDER BY a, b DESC` sorts by `a`, breaks ties by `b` descending.
- `LIMIT n` returns only `n` rows (best paired with `ORDER BY`).

---

# 2) SQL Part 2 — Joins & Subqueries

### Cross join (Cartesian product)

```sql
SELECT * FROM A, B;
```

- Produces every pair of rows. Usually too big alone.

### Inner join (equijoin is the usual case)

**Two equivalent styles:**

```sql
-- “Cross join + filter”
SELECT *
FROM courses, enrollment
WHERE num = c_num;

-- Inner join
SELECT *
FROM courses INNER JOIN enrollment
ON num = c_num;
```

Inner join syntax makes join condition easier to see; logically same.

### Outer joins (NULL-fill to keep unmatched rows)

- **LEFT OUTER JOIN**: keep all rows from left table; missing right side becomes `NULL`
- **RIGHT OUTER JOIN**: keep all rows from right table
- **FULL OUTER JOIN**: keep all rows from both sides; whichever side misses gets `NULL`s

### Name conflicts + aliases

- If both tables have column `num`, you must qualify: `courses.num`, `enrollment.num`
- Aliases:

```sql
FROM courses AS c INNER JOIN enrollment AS e
ON c.num = e.num;
```

Aliases also rename output columns: `c.num AS num1`.

### Natural join (use with caution)

```sql
SELECT * FROM courses NATURAL JOIN enrollment;
```

- Automatically joins columns with same names.
- Risky: adding unrelated same-named columns changes results; often avoided.

### Subqueries: the 4 patterns you must recognize

**(1) Scalar subquery in `WHERE` (must return 1 value)**

```sql
SELECT num
FROM enrollment
WHERE students >= (SELECT AVG(students) FROM enrollment);
```

Used when you need a “global stat” (avg) to compare each row against.

**(2) Correlated subquery + `EXISTS`**

```sql
SELECT *
FROM classes
WHERE EXISTS (
  SELECT *
  FROM enrollment
  WHERE classes.num = enrollment.num
);
```

“Keep outer row if the inner query returns at least one match.”

**(3) Subquery in `FROM` (derived table)**

```sql
SELECT *
FROM (SELECT num FROM classes) AS a
WHERE num = 'CS186';
```

Build a temporary table to query.

**(4) `WITH` (common table expression)**

```sql
WITH courseEnrollment AS (
  SELECT ...
)
SELECT ...
FROM courseEnrollment
WHERE ...;
```

Readable multi-stage SQL; “name the subquery.”

---

# 3) Disks & Files — Pages, Heap Files, Sorted Files, Record Layout

### Disk vs memory (why DBMS uses pages)

- Data must be in memory to process; disk is cheaper but slow.
- Disk API:
    - `READ(page)` disk → RAM
    - `WRITE(page)` RAM → disk

### Disk I/O cost components (magnetic disks)

- seek time + rotational delay + transfer time

    SSDs: fast random reads, coarse-grained writes + wear-leveling concerns.

### Units

- **Record** = row
- **Page** = smallest disk transfer unit
- **File** = pages for one relation/table
- **RID** (RecordID) = `[page #, record # on page]`

### Heap file (unordered)

Two implementations:

**Linked list heap**

- Header page points to lists of full pages vs pages with free space.
- Data pages store free-space tracking + next/prev pointers.

**Page directory heap**

- Linked list of header pages.
- Header entries store:
    - pointer to data page
    - free space in that data page
- Data pages don’t need neighbor pointers.

**Key takeaway:** page directory often speeds inserts because you search header metadata for free space rather than walking many data pages.

### Sorted file

- Pages ordered; records sorted by key(s).
- **Search cost:** `log N` I/Os (binary search on pages), where `N = #pages`
- **Insert cost (avg):** `log N + N` I/Os (find position + shift many pages)

### Header-page I/O counting rule (exam gotcha)

- If file implementation is **not specified**: **ignore** header-page I/O.
- If implementation **is specified** (linked list vs page directory): **include** header-page I/O.

### Record formats on a page

**Fixed Length Records (FLR)**

- Packed: no gaps; delete requires shifting later records up.
- Unpacked: bitmap of slots; delete clears bit; insert finds open bit.

**Variable Length Records (VLR)**

- Use a **slot directory** (footer) with:
    - slot count
    - free space pointer
    - entries: `[record pointer, record length]`
- Delete often nulls slot entry; periodic compaction/packing.

---

# 4) B+ Trees — Indexing + Clustering + I/O Counting

### Why indexes exist

- Index = “table of contents” over a data file to speed lookup (e.g., login by username).

### B+ tree invariants (Order `d`)

- (Except root) each node has **`d ≤ entries ≤ 2d`** (leaves may dip below `d` after deletes in these notes).
- Entries in each node are **sorted**.
- Inner node with ≤ `2d` entries has ≤ `2d + 1` child pointers (**fanout**).
- Routing rule: left child keys < separator, right child keys ≥ separator.
- All leaves at same depth ⇒ always balanced; root-only tree has height 0.
- **Only leaves store data (or pointers to data); inner nodes are routing only.**

### Insert algorithm (must know split + COPY vs MOVE)

1. Find leaf `L`, insert key in sorted order.
2. If overflow (> `2d` entries), split into `L1` and `L2`:
    - Keep `d` entries in `L1`, `d+1` in `L2`.
    - If split a **leaf**: **COPY** `L2`’s first entry up to parent.
    - If split an **inner node**: **MOVE** `L2`’s first entry up to parent.
1. If parent overflows, recurse upward (only time height increases).

### Delete (simplified for these notes)

- Find leaf, delete value from leaf.
- Don’t delete inner-node keys (routing only).
- Temporary invariant violations tolerated in this simplified model.

### How leaves store “records” (Alternatives)

- **Alt 1 (By value):** leaf pages ARE data pages (records stored directly). Limits multiple indexes.
- **Alt 2 (By reference):** leaves store `(key, RecordID)` where RecordID = `[PageNum, RecordNum]`. Supports multiple indexes.
- **Alt 3 (By list of references):** leaves store `(key, list<RecordID>)` for duplicates (compact).

### Clustered vs unclustered (major performance lever)

- **Alt 1 is clustered by default** (leaves are data, sorted).
- For Alt 2/3:
    - **Unclustered:** data pages “chaos” ⇒ typically **~1 I/O per record**
    - **Clustered:** data roughly sorted on key ⇒ typically **~1 I/O per page of matching records** (caching/locality helps)

### Counting I/Os using a B+ tree (write this on your exam sheet)

General procedure:

1. Read the root-to-leaf path (index pages)
2. Read the needed data page(s)
    - For Alt 2/3, adjust expectation using clustered vs unclustered rule-of-thumb
1. Write data page(s) if modified
2. Update/write index page(s) if changed

### Bulk loading (build index from scratch efficiently)

1. Sort data on key
2. Fill leaf pages to fill factor `f` (fill factor applies to leaves)
3. Build parents with pointers; if parent overflows, split (MOVE first entry up)

Bulkloaded indexes start clustered because the underlying data is sorted by key.

---

# 5) Buffer Management — Buffer Pool + Policies (LRU/Clock/MRU)

### Where buffer manager sits

- Interface between file/index management and disk space management.

### Buffer pool basics

- Memory partitioned into **frames**, each holds exactly one **page** (page fits perfectly).

### Metadata per frame (know these cold)

1. **Frame ID** (memory address identity)
2. **Page ID** (which disk page is currently cached)
3. **Dirty bit** (page modified in RAM?)
4. **Pin count** (how many users are using it; pinned pages can’t be evicted)

### Handling a page request

- If page already in buffer:
    - increment pin count, return address
- Else if free frame exists:
    - read page into frame, pin=1
- Else (buffer full):
    - choose **unpinned** victim via replacement policy
    - if dirty: write it back first
    - read requested page into frame

### Hit rate

- **Hit**: served from RAM
- **Miss**: requires disk I/O
- **Hit rate** = hits / (hits + misses)

### Replacement policies (when each wins)

**LRU (Least Recently Used)**

- Evict least recently used unpinned page.
- Great when workloads have temporal locality.

**Clock (approximate LRU, cheaper)**

- Has **ref bit** + **clock hand**
- Eviction logic:
    - skip pinned
    - if ref=1 ⇒ set ref=0 and advance
    - evict first unpinned frame with ref=0
    - on access, set ref=1 (don’t move hand)

**MRU (Most Recently Used)**

- Evict most recently used unpinned page.
- Can outperform LRU on **sequential flooding** (scan patterns where working set > buffer size).

---

# 6) One-line “How it all connects” map (super exam-useful)

- SQL clauses (`WHERE`, `JOIN`, `ORDER BY`, `GROUP BY`) dictate **access patterns**
- Access patterns turn into **page reads/writes** (disk API)
- File organization (heap vs sorted) changes scan/search/insert I/O
- Indexes (B+ trees) reduce search I/O; clustering determines whether you pay per-record or per-page for many matches
- Buffer manager decides whether those page reads are **hits** (fast) or **misses** (disk I/O), and eviction policy can make/break performance

