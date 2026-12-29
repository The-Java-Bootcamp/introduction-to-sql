# Hands-On SQL

Learn SQL in 44 hands-on labs on a live PostgreSQL database: SELECT, joins, aggregates, subqueries, ranking and running totals, keys and constraints, indexes, views and CASE.

**Start here: [Hands-On SQL on Java Pro Academy](https://javapro.academy/labs/introduction-to-sql/)**

Learn SQL fundamentals with hands-on labs on a real PostgreSQL database, not a simulated query tool.

## How the labs work

- **Real environment:** Real PostgreSQL Database, in your browser. Nothing to install.
- **Scenario-based:** every lab is a situation from work, not a list of commands to copy.
- **Check My Lab:** checks the real state of the machine and tells you what you got right and what is still missing.

## Modules

| # | Module | Labs |
|---|---|---|
| 1 | [SQL Fundamentals](https://javapro.academy/labs/introduction-to-sql/) | 2 |
| 2 | [Sorting & Filtering](https://javapro.academy/labs/introduction-to-sql/) | 5 |
| 3 | [Multiple Tables & Joins](https://javapro.academy/labs/introduction-to-sql/) | 5 |
| 4 | [Set Operators & Subqueries](https://javapro.academy/labs/introduction-to-sql/) | 4 |
| 5 | [Grouping & Aggregation](https://javapro.academy/labs/introduction-to-sql/) | 3 |
| 6 | [Window Functions](https://javapro.academy/labs/introduction-to-sql/) | 2 |
| 7 | [Variables & Functions](https://javapro.academy/labs/introduction-to-sql/) | 5 |
| 8 | [Modifying Data Safely](https://javapro.academy/labs/introduction-to-sql/) | 3 |
| 9 | [Keys, Constraints & Performance](https://javapro.academy/labs/introduction-to-sql/) | 4 |
| 10 | [Database Relationships & Design](https://javapro.academy/labs/introduction-to-sql/) | 7 |
| 11 | [Views, Procedures & Reuse](https://javapro.academy/labs/introduction-to-sql/) | 2 |
| 12 | [Decision Logic](https://javapro.academy/labs/introduction-to-sql/) | 1 |
| 13 | [Reading Existing SQL](https://javapro.academy/labs/introduction-to-sql/) | 1 |

## All 44 labs

### 1. SQL Fundamentals

Run a first real SELECT, shape which columns come back, eliminate duplicates, and see the basic mechanics of adding, changing, and removing rows.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 1.1 [Your First Query](https://javapro.academy/labs/introduction-to-sql/sql-fundamentals/your-first-query/) | Pull real data out of a table for the first time, shape exactly the columns you need, eliminate duplicates, and know when grabbing everything is fine versus when it isn't. | Beginner | 20m |
| 1.2 [Working with Rows — Insert, Update, Delete](https://javapro.academy/labs/introduction-to-sql/sql-fundamentals/working-with-rows-insert-update-delete/) | See, at the most basic level, how a row gets into a table, changed, and taken back out. | Beginner | 20m |

### 2. Sorting & Filtering

Shape query results with ORDER BY and LIMIT, isolate exactly the rows that matter with WHERE, BETWEEN, IN, LIKE, and NULL/COALESCE handling, then combine it all in a real challenge.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 2.1 [Sorting and Limiting Results](https://javapro.academy/labs/introduction-to-sql/sorting-and-filtering/sorting-and-limiting-results/) | Put the most expensive product first, then cap the list to just the top handful. | Beginner | 20m |
| 2.2 [Filtering on a Value](https://javapro.academy/labs/introduction-to-sql/sorting-and-filtering/filtering-on-a-value/) | Find just the orders from one specific customer. | Beginner | 20m |
| 2.3 [Filtering with Ranges & Multiple Values](https://javapro.academy/labs/introduction-to-sql/sorting-and-filtering/filtering-with-ranges-and-multiple-values/) | Find every order placed in a date range, or from a short list of customers. | Beginner | 20m |
| 2.4 [Wildcards, Nulls, and Filling In the Blanks](https://javapro.academy/labs/introduction-to-sql/sorting-and-filtering/wildcards-nulls-and-filling-in-the-blanks/) | Find every customer whose email is missing, find every product in a naming family, and replace missing values with something readable. | Beginner | 20m |
| 2.5 [Checkpoint A — Query Challenge](https://javapro.academy/labs/introduction-to-sql/sorting-and-filtering/checkpoint-a-query-challenge/) | Solve a real, multi-part business question using everything from Domains 1 and 2 together. | Intermediate | 20m |

### 3. Multiple Tables & Joins

Combine data across tables correctly — from an accidental cross join to INNER, LEFT, RIGHT, FULL, and self joins.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 3.1 [Querying Two Tables at Once](https://javapro.academy/labs/introduction-to-sql/multiple-tables-and-joins/querying-two-tables-at-once/) | See what happens when you query two tables without connecting them properly. | Beginner | 20m |
| 3.2 [INNER JOIN](https://javapro.academy/labs/introduction-to-sql/multiple-tables-and-joins/inner-join/) | Correctly match customers to their orders. | Intermediate | 20m |
| 3.3 [LEFT JOIN](https://javapro.academy/labs/introduction-to-sql/multiple-tables-and-joins/left-join/) | Find customers who have never placed an order. | Intermediate | 20m |
| 3.4 [Joining Three or More Tables](https://javapro.academy/labs/introduction-to-sql/multiple-tables-and-joins/joining-three-or-more-tables/) | Pull customer name, order date, and product name — all from separate tables — into one row. | Intermediate | 20m |
| 3.5 [More Join Patterns — RIGHT, FULL, and Self Joins](https://javapro.academy/labs/introduction-to-sql/multiple-tables-and-joins/more-join-patterns-right-full-and-self-joins/) | See the less common join types by contrast, and use a table to relate its own rows to each other. | Intermediate | 20m |

### 4. Set Operators & Subqueries

Combine result sets with UNION, ask existence questions two different ways, build compound filter logic, then bring it all together in a real challenge.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 4.1 [Combining Result Sets with UNION](https://javapro.academy/labs/introduction-to-sql/set-operators-and-subqueries/combining-result-sets-with-union/) | Merge this year's and last year's customer lists into one list, no duplicates. | Intermediate | 20m |
| 4.2 [Two Ways to Ask "Does This Exist" — Subqueries and EXISTS](https://javapro.academy/labs/introduction-to-sql/set-operators-and-subqueries/two-ways-to-ask-does-this-exist-subqueries-and-exists/) | Find every product that's never been ordered — first one way, then a second way. | Intermediate | 20m |
| 4.3 [Logical Operators (AND/OR/NOT)](https://javapro.academy/labs/introduction-to-sql/set-operators-and-subqueries/logical-operators-and-or-not/) | Find orders that are either large or from a VIP customer, but not cancelled. | Intermediate | 20m |
| 4.4 [Checkpoint B — Multi-Table Challenge](https://javapro.academy/labs/introduction-to-sql/set-operators-and-subqueries/checkpoint-b-multi-table-challenge/) | Solve a realistic reporting question using multiple concepts from Domains 3 and 4 together. | Advanced | 20m |

### 5. Grouping & Aggregation

Turn raw rows into real numbers — company-wide totals, per-customer breakdowns, filtering on aggregated results, and aggregating across joined tables.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 5.1 [COUNT, SUM, AVG & GROUP BY](https://javapro.academy/labs/introduction-to-sql/grouping-and-aggregation/count-sum-avg-and-group-by/) | Turn raw rows into real numbers — first a single company-wide total, then broken down per customer. | Intermediate | 20m |
| 5.2 [HAVING vs. WHERE](https://javapro.academy/labs/introduction-to-sql/grouping-and-aggregation/having-vs-where/) | Only show customers who've spent over $500 total. | Intermediate | 20m |
| 5.3 [Aggregating Across Joins](https://javapro.academy/labs/introduction-to-sql/grouping-and-aggregation/aggregating-across-joins/) | Build a real report combining data from two tables with GROUP BY. | Intermediate | 20m |

### 6. Window Functions

Add per-row context without collapsing rows — numbering, ranking, and running totals with OVER().

| Lab | What you do | Level | Time |
|---|---|---|---|
| 6.1 [Numbering and Ranking Rows](https://javapro.academy/labs/introduction-to-sql/window-functions/numbering-and-ranking-rows/) | Give every row a sequence number, then rank rows while handling ties correctly. | Intermediate | 20m |
| 6.2 [Running Totals](https://javapro.academy/labs/introduction-to-sql/window-functions/running-totals/) | Calculate a running total across orders without collapsing anything. | Intermediate | 20m |

### 7. Variables & Functions

Reuse values with variables, clean and reshape real data with string, date, and numeric functions, then bring it together in a real report.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 7.1 [Using Variables in a Query](https://javapro.academy/labs/introduction-to-sql/variables-and-functions/using-variables-in-a-query/) | Store a value once, reuse it across a multi-step script. | Beginner | 20m |
| 7.2 [String Functions](https://javapro.academy/labs/introduction-to-sql/variables-and-functions/string-functions/) | Clean up messy customer names — extra spaces, wrong case, combined fields. | Beginner | 20m |
| 7.3 [Date Functions](https://javapro.academy/labs/introduction-to-sql/variables-and-functions/date-functions/) | Find every order placed in the last 30 days. | Intermediate | 20m |
| 7.4 [Numeric & Conversion Functions](https://javapro.academy/labs/introduction-to-sql/variables-and-functions/numeric-and-conversion-functions/) | Round prices to two decimals and convert a stored text value into a usable number. | Intermediate | 20m |
| 7.5 [Checkpoint C — Reporting Challenge](https://javapro.academy/labs/introduction-to-sql/variables-and-functions/checkpoint-c-reporting-challenge/) | Build a complete reporting query combining the Grouping and Variables & Functions domains. | Advanced | 20m |

### 8. Modifying Data Safely

Add, change, and remove rows with the care a real production system demands — verify before you touch, understand what permanent means.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 8.1 [INSERT — Adding Rows](https://javapro.academy/labs/introduction-to-sql/modifying-data-safely/insert-adding-rows/) | Add a new customer to the system — this time, with the care a real system deserves. | Beginner | 20m |
| 8.2 [UPDATE — Changing Existing Rows](https://javapro.academy/labs/introduction-to-sql/modifying-data-safely/update-changing-existing-rows/) | Fix a customer's wrong phone number — carefully. | Intermediate | 20m |
| 8.3 [DELETE — Removing Rows (and What "Gone" Means)](https://javapro.academy/labs/introduction-to-sql/modifying-data-safely/delete-removing-rows/) | Remove a cancelled order — and understand you can't easily undo it. | Intermediate | 20m |

### 9. Keys, Constraints & Performance

Learn what the database actually enforces — primary keys, foreign keys, and other constraints, through real failed inserts — then speed up a slow query and prove it worked.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 9.1 [Primary Keys](https://javapro.academy/labs/introduction-to-sql/keys-constraints-and-performance/primary-keys/) | Try to give two customers the same ID — and watch it fail. | Beginner | 20m |
| 9.2 [Foreign Keys](https://javapro.academy/labs/introduction-to-sql/keys-constraints-and-performance/foreign-keys/) | Try to log an order for a customer that doesn't exist — and watch it fail. | Intermediate | 20m |
| 9.3 [Other Constraints (NOT NULL, UNIQUE, CHECK, DEFAULT)](https://javapro.academy/labs/introduction-to-sql/keys-constraints-and-performance/other-constraints/) | Lock down a table so bad data can't get in in the first place. | Intermediate | 20m |
| 9.4 [Indexes and Measuring Their Impact](https://javapro.academy/labs/introduction-to-sql/keys-constraints-and-performance/indexes-and-measuring-their-impact/) | Speed up a slow search on a large table, then prove it actually worked. | Intermediate | 20m |

### 10. Database Relationships & Design

Design and query real relationships — one continuous schema built lab by lab, including the wall every many-to-many relationship eventually hits, the junction table that fixes it, and one final relationship you add yourself.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 10.1 [One to One — Splitting Related Data](https://javapro.academy/labs/introduction-to-sql/database-relationships-and-design/one-to-one-splitting-related-data/) | Split sensitive customer profile info out of the main customer table. | Intermediate | 20m |
| 10.2 [One to Many — Connecting a Parent to Its Children](https://javapro.academy/labs/introduction-to-sql/database-relationships-and-design/one-to-many-connecting-a-parent-to-its-children/) | Connect one customer to all of their orders. | Intermediate | 20m |
| 10.3 [One to Many — Orphaned Rows](https://javapro.academy/labs/introduction-to-sql/database-relationships-and-design/one-to-many-orphaned-rows/) | Delete a customer who still has orders — and see what breaks. | Intermediate | 20m |
| 10.4 [Many to Many — Hitting the Wall](https://javapro.academy/labs/introduction-to-sql/database-relationships-and-design/many-to-many-hitting-the-wall/) | Try to log an order with two products, the naive way — and watch it break. | Advanced | 20m |
| 10.5 [Many to Many — Building the Junction Table](https://javapro.academy/labs/introduction-to-sql/database-relationships-and-design/many-to-many-building-the-junction-table/) | Build the fix — a junction table connecting orders and products. | Advanced | 20m |
| 10.6 [Choosing and Building Keys](https://javapro.academy/labs/introduction-to-sql/database-relationships-and-design/choosing-and-building-keys/) | Revisit the junction table you just built to think about how it's keyed. | Advanced | 20m |
| 10.7 [One More Relationship](https://javapro.academy/labs/introduction-to-sql/database-relationships-and-design/one-more-relationship/) | Extend the schema you've built across this entire domain with one more real relationship. | Advanced | 20m |

### 11. Views, Procedures & Reuse

Package a complex query for reuse with a VIEW, and automate a repeatable task with a stored procedure that takes parameters in and out.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 11.1 [Creating a View](https://javapro.academy/labs/introduction-to-sql/views-procedures-and-reuse/creating-a-view/) | Save a complex query so anyone can reuse it with a simple SELECT. | Intermediate | 20m |
| 11.2 [Creating a Stored Procedure with Parameters](https://javapro.academy/labs/introduction-to-sql/views-procedures-and-reuse/creating-a-stored-procedure-with-parameters/) | Turn a repeatable task into a callable procedure, and pass real values into and out of it. | Intermediate | 20m |

### 12. Decision Logic

Add conditional, human-readable logic directly into a query's output.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 12.1 [CASE Statements](https://javapro.academy/labs/introduction-to-sql/decision-logic/case-statements/) | Label orders as "Small," "Medium," or "Large" based on their total. | Beginner | 20m |

### 13. Reading Existing SQL

Diagnose and fix a real, broken, uncommented script — the single most common real-world SQL task there is.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 13.1 [Diagnose and Fix a Broken Script](https://javapro.academy/labs/introduction-to-sql/reading-existing-sql/diagnose-and-fix-a-broken-script/) | You've inherited someone else's SQL script. It's broken. Fix it. | Advanced | 20m |

## About

These labs are built by [Java Pro Academy](https://javapro.academy/). Browse every course at [javapro.academy/labs](https://javapro.academy/labs/) and the certification prep at [javapro.academy/certifications](https://javapro.academy/certifications/).
