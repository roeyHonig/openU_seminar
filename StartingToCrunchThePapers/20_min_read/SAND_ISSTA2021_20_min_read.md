# SAND: A Static Analysis Approach for Detecting SQL Antipatterns

**A 20-minute guided summary**

*Paper: Yingjun Lyu, Sasha Volokh, William G. J. Halfond, Omer Tripp. ISSTA '21 (30th ACM SIGSOFT International Symposium on Software Testing and Analysis). DOI: 10.1145/3460319.3464818. Code: https://github.com/USC-SQL/SAND*

---

## 0. The paper in one minute

Many Android apps keep data in a local **SQLite** database. Careless use of it, called **SQL antipatterns**, wastes time and energy and can open security holes. **SAND** is a static analysis tool that finds 11 known antipatterns in compiled Android apps, without running them.

The key idea: instead of writing 11 separate analyses, the authors studied what the existing detectors actually need to know, and found that it boils down to **seven kinds of application/database relationships**. They built one reusable abstraction for each (the *silica* plus eight helper functions). A detector is then a short Java script that combines these building blocks.

| Headline result | Value |
|-----------------|-------|
| Apps analyzed | 1,000 Google Play apps |
| Apps with at least one antipattern | 383 (about 38%) |
| Precision | 99.4% to 100% |
| Detector size | 12 to 74 lines of Java |
| Average analysis time per app | 41 seconds |

---

## 1. Abstract and introduction

### 1.1 The problem

* Nearly 60% of mobile apps use local databases, and SQLite is used in over 90% of those on Android. Local databases keep apps responsive when connectivity is poor.
* They also cost resources: local database services are among the top three resource-consuming services on a phone.
* **SQL antipatterns** are bad database-usage practices. They hurt runtime and energy, and some hurt security.

### 1.2 What SQL injection is (the security example)

SQL injection happens when untrusted input is pasted into the text of an SQL statement, so that the input can change the statement's *structure*. A vulnerable query and the safe alternative:

```java
// Vulnerable: input is concatenated into the SQL text
String sql = "SELECT id, name, grade FROM students WHERE name = '" + userInput + "'";
Cursor cursor = database.rawQuery(sql, null);

// Safe: a parameterized query keeps the structure and the data separate
Cursor cursor = database.rawQuery(
    "SELECT id, name, grade FROM students WHERE name = ?",
    new String[]{ userInput });
```

If an attacker types `' OR '1'='1`, the first version returns every row, because the condition becomes always true. In the second version the same text is just a harmless value to compare with. These two cases correspond to the antipatterns **Vulnerable-Query** and **Not-Using-Parameterized-Query** below.

### 1.3 Which antipatterns? (the "literature" list)

The paper does not invent its own list. It implements all **11 antipatterns from one literature survey**, reference [37]: Y. Lyu, A. Alotaibi, W. G. J. Halfond, *Quantifying the Performance Impact of SQL Antipatterns on Mobile Applications*, ICSME 2019 (DOI 10.1109/ICSME.2019.00015). The individual detection rules inside the survey come from earlier papers (cited in Table 1).

| Abbrev. | Antipattern | In one line |
|---------|-------------|-------------|
| UW | Unbatched-Writes | Many writes inside a loop, without wrapping them in one transaction |
| MPP | Not-Merging-Projection-Predicates | Two similar reads that differ only in the selected columns, instead of one query |
| MSP | Not-Merging-Selection-Predicates | Two similar reads that differ only in the filter conditions, instead of one query |
| LJ | Loop-to-Join | A query inside a loop that uses data from a previous query, instead of one JOIN |
| VQ | Vulnerable-Query | SQL built from untrusted input |
| PQ | Not-Using-Parameterized-Query | Data values pasted into the SQL text instead of using parameters |
| NC | Not-Caching | The same query executed again, instead of reusing the result |
| UCR | Unnecessary-Column-Retrieval | Columns selected but never used |
| URR | Unnecessary-Row-Retrieval | Rows fetched and then filtered in the app, when the database could filter them |
| UQ | Unbounded-Query | A query without a limit whose result is iterated over |
| RP | Readable-Password | A password stored or compared in readable (unencrypted) form |

### 1.4 Why detection is hard, and SAND's answer

1. **SQL is built dynamically.** Strings are assembled by concatenation, across methods, and differently on different paths.
2. **Some antipatterns need more than the SQL text.** For example, Unbatched-Writes needs loops and transactions, which are hard to model.
3. **Different antipatterns need different facts** (security, performance, reliability).

SAND's answer is a set of **domain-specific abstractions** that hide this complexity. Because *what to detect* (the detector script) is separated from *how to analyze* (the abstractions), new antipatterns can be added later.

### 1.5 What "abstractions take the form of Java types and methods" means

The mathematical definitions in Section 4 (the silica tuple, `getDefSet`, `getLoopSet`, and so on) are the formal specification. In the implementation they are exposed as ordinary **Java classes and methods** that detector authors call. No new query language has to be learned, and Java is expressive enough to combine the pieces freely. The implementation is built on the Soot analysis framework and is open source (Apache 2.0).

### 1.6 What "given the same detection rules" means in the comparison

The original detectors were mostly unavailable or built for other languages (Ruby, PHP, ORMs, SQL logs). Many also assumed that SQL strings are hard-coded, or that one API call maps to exactly one SQL statement. So the authors **kept the same detection rules** but **reconfigured SAND's analyses to make the same simplifying assumptions** as each original technique. Comparing full SAND with these restricted versions shows how much the richer modeling contributes.

---

## 2. Background

### 2.1 SQL, SQLite and the two kinds of DB API

* **SQL** is a *language* for querying and changing relational data. **SQLite** is a lightweight, serverless *database engine* that stores data in a local file on the device and executes SQL. Traditional databases run as separate server processes.
* Android's `SQLiteDatabase` class offers two types of API signatures:
  1. **Raw string:** the whole SQL statement is passed as one string (for example `execSQL(...)`, line 13 of Listing 1).
  2. **Structured arguments:** the command type is fixed by the method (for example `query(...)` implies a SELECT) and the parts are separate arguments (line 4). Internally these are glued back into a raw string.
* A program location that calls one of these APIs is a **database interaction point**.
* A **cursor** holds the rows returned by a query. The app iterates over it and reads columns by index or by name. Columns are selected either explicitly (`SELECT id, name, grade ...`) or implicitly (`SELECT *`).

### 2.2 Listing 1: the running example

```java
1  public void main()
2  {
3      String userInput = text.getText().toString();
4      Cursor cursor = database.query("students", new String[]{"id", "name", "grade"}, "name = " + userInput, null, null, null, null);
5      while(cursor.moveToNext())
6      {
7          int id = cursor.getInt(0);
8          if(id < 10)
9          {
10             database.beginTransaction();
11             for (int i = 0; i < 10; i++)
12             {
13                 database.execSQL("INSERT INTO reg (id) VALUES (" + id + ")");
14             }
15             database.endTransaction();
16         }
17     }
18 }
```

Line 13 says: *insert a new row into table `reg`, filling its `id` column with the Java variable `id`*. It runs inside a `for` loop nested in a `while` loop, and it is enclosed by a transaction opened at line 10.

### 2.3 What exactly is an interaction point?

It is the **specific call site** that issues an SQL command: the `database.query(...)` call at line 4 and the `database.execSQL(...)` call at line 13. It is not the whole `main()` method, and not the surrounding loops or conditions. Those surroundings are analyzed *relative to* the interaction point, using the functions of Section 4. Since the analysis is static, interaction points are found by looking for calls to the DB APIs, never by running the app.

---

## 3. Identifying the important application/database relationships

This section answers the design question *"what should the abstractions capture?"* with a bottom-up, literature-driven process in three steps:

1. For each antipattern, collect the **detection rule** that existing detectors use (only the rule, not the tool internals).
2. From each rule, extract the **application/database relationships** it needs to reason about.
3. **Categorize** these relationships by their *kind*. Phrases that talk about the same kind of fact are merged into one category, and the categories are what SAND implements.

### 3.1 Table 1 (condensed): rules and the relationships they need

| Antipattern | Detection rule (short) | Relationships needed |
|-------------|------------------------|----------------------|
| UW | A write inside a loop but not inside an open transaction | (1) statement type (2) relation to loops (3) relation to open transactions |
| MPP | Two reads can run one after another and are identical except for projection predicates | (1) statement type (2) reachability between the two points (3) concrete SQL |
| MSP | Same, but identical except for selection predicates | (1) statement type (2) reachability (3) concrete SQL |
| LJ | A read, then a loop over its result, with another read in the loop that uses the first read's data | (1) statement type (2) data flow of the output (3) reachability (4) relation to loops |
| VQ | The concatenated input comes from a vulnerable source | (1) data flow of the input |
| PQ | Data values at their syntactic positions are generated dynamically | (1) data values (2) data flow of the input |
| NC | Two reads can run one after another and are equivalent | (1) statement type (2) reachability (3) concrete SQL |
| UCR | A retrieved column is never used afterwards | (1) statement type (2) projection predicates (3) data flow of the output |
| URR | Retrieved data is used in an `if` that guards the other uses of that data | (1) statement type (2) data flow of the output (3) control dependence |
| UQ | The query has no bound (such as `LIMIT`) and a loop iterates over its output | (1) concrete SQL (2) data flow of the output (3) relation between output uses and loops |
| RP | The sensitive part of the query (a password) is not encrypted | (1) concrete SQL (2) data flow of the input |

### 3.2 The seven categories

There are seven **kinds** of relationships (not seven steps). Items 2 and 3 are the two directions of data flow around one SQL statement, and item 4 is pure execution ordering.

| # | Category (Table 2 column) | Question it answers | Example on Listing 1 |
|---|---------------------------|---------------------|----------------------|
| 1 | SQL statements (*SQL stmts*) | What SQL can be issued here: kind, text, projection, selection, data values? | Line 4: `SELECT id, name, grade FROM students WHERE name = X3` |
| 2 | Input data dependency (*Input def*) | Where do the values spliced **into** the SQL come from? | `X7` in line 13 was defined at line 7 |
| 3 | Output data dependency (*Output use*) | What does the program do with the result coming **out** of the SQL? | Column `id` is used at line 8. `name` and `grade` are never used |
| 4 | Reachability (*Reach*) | Can point B run after point A? No data involved | Line 13 is reachable from line 4 |
| 5 | Loops (*Loop*) | Which loops enclose this statement? | Line 13 is inside the loops of lines 5 and 11 |
| 6 | Control dependencies (*Ctrl dep*) | Which `if` branch decides whether this statement runs? | Line 13 depends on lines 5, 8 and 11 being true |
| 7 | Transactions (*Transaction*) | Which transactions are open at this point? | Line 13 is inside the transaction opened at line 10 |

### 3.3 Table 2: which antipattern needs which category

```text
Ptrn | SQL stmts | Input def | Output use | Reach | Loop | Ctrl dep | Transaction
UW   | (1)       |           |            |       | (2)  |          | (3)
MPP  | (1),(3)   |           |            | (2)   |      |          |
MSP  | (1),(3)   |           |            | (2)   |      |          |
LJ   | (1)       |           | (2)        | (3)   | (4)  |          |
VQ   |           | (1)       |            |       |      |          |
PQ   | (1)       | (2)       |            |       |      |          |
NC   | (1),(3)   |           |            | (2)   |      |          |
UCR  | (1),(2)   |           | (3)        |       |      |          |
URR  | (1)       |           | (2)        |       |      | (3)      |
UQ   | (1)       |           | (2)        |       | (3)  |          |
RP   | (1)       | (2)       |            |       |      |          |
```

**How to read it.** The columns are the seven categories, in the same order as the list above, so *Loop*, *Ctrl dep* and *Transaction* are categories 5, 6 and 7. The number inside a cell is **not** the category number. It is the index of the item in that antipattern's own list in Table 1. For example, the UW row says that UW's item (1) is an SQL-statement fact, item (2) is a loop fact and item (3) is a transaction fact.

**Why this matters.** SQL statements are needed by 10 of the 11 antipatterns. Output use and Reach are needed by 4 each. Input def and Loop by 3 each. Ctrl dep and Transaction by only one each (URR and UW), but each still gets its own abstraction so that all known antipatterns are covered. The seven categories are only as complete as the 11-antipattern survey they were derived from.

---

## 4. Design of the abstractions

### 4.1 The silica

A **silica** is the basic unit of SAND: a pair ⟨p, r⟩.

* `p` is a **database interaction point** (the *where*).
* `r` is a **string model** of the SQL statements that can be issued at `p` (the *what*).

Notation used throughout: **S** = all silicas of the app under test (AUT), **R** = all string models, **D** = all database interaction points, **P** = all program statements. Here "program statements" are the individual statements of the analyzed code in the Jimple representation (assignments, calls, jumps, returns), which are also the nodes of the control flow graph. They are not source-code lines. Each interaction point is just a statement in P that happens to call a DB API.

#### 4.1.1 Modeling SQL statements: `getSQLModel`, ψ(r) and placeholders

`getSQLModel : p ∈ D ↦ r ∈ R` **normalizes** whatever API is called at `p` into a single uniform model. This is needed because the two API types differ, and because SQL strings are built across methods and paths. (Two of the three most used DB APIs take raw strings, and half of those are built dynamically.) Most prior detectors either assume hard-coded SQL or assume a one-to-one mapping from API call to statement (as in ORMs).

**The model is an expression tree.** SAND builds `r` on the intermediate representation of **Violist**, a static string analysis (reference [33]). Leaves are constants or **placeholders** for unknown values, and inner nodes are operations such as `+` (concatenation).

* Type 1 API (raw string): the tree of the argument is used directly. At line 13: `+ "INSERT INTO reg (id) VALUES (" (+ X7 ")")`.
* Type 2 API (structured arguments): SAND combines the meaning of the API with the trees of its arguments. At line 4: `+ "SELECT" (+ "id, name, grade" + ("FROM" (+ "students" (+ "WHERE" (+ "name = " X3)))))`.

**What an IR is.** SAND uses two different intermediate representations (IRs), which are easy to confuse:

| IR | Represents | Produced by | Used for |
|----|------------|-------------|----------|
| Jimple | The app's *code* (simplified, typed, three-address statements) | Soot | CFG, call graph, reachability, loops, control dependence, transactions, taint |
| Violist's string IR | The possible *value of a string* | Violist | The model `r`, ψ(r), placeholders, column names |

**Placeholders.** Anything external to the analysis (user input, data read from the database, network) becomes a unique placeholder such as `X3` or `X7`. The number is the **definition point** of the value (`userInput` is defined at line 3, `id` at line 7), not a position in the tree. The paper uses line numbers as readable stand-ins for definition statements.

**ψ(r): from tree to strings.** ψ(r) unfolds the tree with a post-order traversal (children first, then the operation at the parent) and returns a **finite set of concrete strings**. At line 13: ψ(r) = {`INSERT INTO reg (id) VALUES (X7)`}. Two points to keep straight:

* It is a *set* because the analysis cannot know which path runs. If a table name is `students` on one branch and `teachers` on another, ψ(r) contains both statements. This is also why detectors say "there exists q ∈ ψ(r)".
* Unknown values are **not** resolved. They stay in the strings as placeholders. So ψ(r) is concrete in structure and operations, not in every value.

**Why unknown parts are tolerable.** In the evaluation, 44% of the 13,418 interaction points tied to detected instances had at least one placeholder, yet this did not hurt accuracy. Placeholders usually sit where table names or data values go, so the statement's structure is intact, and detectors can treat an unknown column as "possibly any column".

**Parsing the strings.** Detectors that need the SQL details (seven of the eleven) use an existing SQL parser, **JSqlParser** [58]. A parser turns an SQL string into a tree that exposes the statement type, tables, selected columns, conditions, values and `LIMIT`. SAND does not require the strings to be valid SQL. If parsing fails, a detector can fall back to simple checks, such as looking at the string prefix to tell whether a statement is a write.

#### 4.1.2 Finding silicas of interest: `find`

`find : regex ↦ {s | s ∈ S}` returns all silicas whose possible SQL matches a regular expression. Regexes are only a coarse first filter, and they are enough because detectors just need the statement kind or a keyword. The fine detail is handled afterwards by the parser.

```text
Unbatched-Writes          "(insert|update|delete).*"
Unbounded-Query, RP       ".*keyword.*"
Vulnerable-Query, PQ      ".*"          (all statements)
All other detectors       "select.*"
```

**How it works in practice.** SAND first locates every DB API call site by API signature (independent of the regex). For each site it builds `r` and ψ(r). If at least one string matches the regex, the silica is returned. The regex runs on SAND's *constructed* SQL, not on the source code, so a structured call like `query(...)` at line 4 is found by `select.*` even though the word SELECT never appears in the code.

### 4.2 The eight relationship functions

For readability, this section is explained within a single method (intra-procedural). Section 4.3 extends it to whole apps.

#### 4.2.1 Inputs of an SQL statement: `getDefSet`

`getDefSet(s)` returns pairs ⟨f, placeholder⟩: an external input spliced into the SQL, and the program point `f` where it is defined. For the line 13 silica it returns {⟨line 7, X7⟩}. Implementation: traverse the leaves of `r`, collect the placeholders, and look up each one's definition point. This is cheap because the hard work (data flow through methods, loops, string operations) was already done by Violist's summary-based string analysis, which scales better than the symbolic-execution approaches of earlier work. It is essential for VQ, PQ and RP.

#### 4.2.2 Outputs of an SQL statement: `getUseSet`

`getUseSet(s)` returns pairs ⟨u, column⟩: the program point `u` that uses data from the query result, and which column is used. For the line 4 silica, one tuple is ⟨line 8, id⟩. It is needed by LJ, UCR, URR and UQ.

**Two challenges:** the result is a *cursor object* that must be tracked, and columns can be read by index or by name, so each read has to be mapped to a column name.

**Taint and annotation.** The two terms in the implementation relate like this: *taint* says which query the data came from, and the *annotation* says which column of it.

* The cursor returned by the query is a **taint source** (a static, FlowDroid-style taint analysis, reference [3]). SAND follows it through assignments, calls and returns.
* When a column is retrieved from the cursor, SAND runs **column identification** and **annotates** the resulting variable with the column name. At line 7, `id` becomes tainted by the cursor and annotated `id`. A plain use of the cursor, like `moveToNext()` at line 5, has annotation `null`.

**Column identification** (how the mapping is made):

| Column read by | Query selects | What SAND does |
|----------------|---------------|----------------|
| Index | Explicit list | Parse the SQL, take the selected columns in order, pick by index (`getInt(0)` on `SELECT id, name, grade` gives `id`) |
| Index | `SELECT *` | Parse the SQL to get the table, use `find` to locate its `CREATE TABLE` statement, parse the column order, pick by index |
| Name | Either | Use the string analysis to compute the possible values of the name string |
| Unresolvable | | Annotate with **ω** |

**ω** is a wildcard meaning *"some column is read here, but I cannot tell which"*. It is used when the column name comes from an external source, or when the table was created outside the app code (for example, a pre-built database shipped in the app's assets, which SAND does not analyze yet). Detectors treat ω conservatively as "possibly any column". Unnecessary-Column-Retrieval refuses to report a column as unused if ω is present, which avoids false positives. Do not confuse ω (an unknown column coming *out*) with the X-placeholders (unknown values going *in*).

#### 4.2.3 Reachability: `getReachableSet`

`getReachableSet(p)` returns the program points reachable from `p` in the control flow graph (CFG). It uses a textbook reachability analysis: propagate nodes to their successors until nothing new can be added. It follows **all** branches without evaluating conditions, so the result means "can possibly run after", an over-approximation. Across method calls it relies on the cloned call graph of Section 4.3. It is needed by MPP, MSP, LJ and NC, so that only pairs of queries that can really run one after another are compared.

#### 4.2.4 Loops: `getLoopSet`

`getLoopSet(p)` returns the **headers** of the loops enclosing `p`. For line 13 that is {line 5, line 11}. Because the analysis works on compiled code, where loops are just jumps, loops are recovered from the shape of the CFG using a **Region Tree (RT)**, a classical compiler technique (nothing SQL-specific). Loops are found with dominators and back edges, and nested loops become parent and child regions. `getLoopSet` finds the innermost region containing `p` and walks up to the root. The tree is built once per method and cached. Needed by UW, LJ and UQ.

```text
method (root)
 └─ region: while, header line 5
     └─ region: for, header line 11   (contains line 13)
```

#### 4.2.5 Control dependence: `getControlDependenceSet`

`getControlDependenceSet(p)` returns pairs ⟨c, i⟩: a branching statement `c` and the outcome `i` (1 means the true branch) that must happen for `p` to execute. It is transitive, and loop conditions count as conditionals. For line 13 it returns {⟨line 5, 1⟩, ⟨line 8, 1⟩, ⟨line 11, 1⟩}. It differs from plain control flow: flow asks "what can run next?", control dependence asks "which decision determines whether this runs?". It uses the standard control dependence analysis of Ferrante et al. and is needed only by Unnecessary-Row-Retrieval: if one `if` guards *every* use of the fetched data, the rows that fail it were fetched for nothing.

#### 4.2.6 Transactions: `getTransactionSet`

`getTransactionSet(p)` returns the points where the transactions enclosing `p` were opened. For line 13 that is {line 10}. This is harder than the usual resource-leak analysis, because nested transactions need as many close calls as open calls. SAND uses a specialized analysis (reference [39]) that propagates backwards through the CFG with a counter of begin and end calls. Needed by Unbatched-Writes.

#### 4.2.7 All functions at a glance

| Function | Argument | Returns | Example on Listing 1 | Used by |
|----------|----------|---------|----------------------|---------|
| `getSQLModel` | `p` ∈ D | `r` ∈ R | Line 13: `+ "INSERT ..." (+ X7 ")")` | all (builds silicas) |
| ψ | `r` ∈ R | finite set of strings | {`INSERT INTO reg (id) VALUES (X7)`} | seven antipatterns, `find` |
| `find` | regex | set of silicas | `select.*` returns the line 4 silica | all 11 |
| `getDefSet` | silica `s` | set of ⟨f, placeholder⟩ | {⟨line 7, X7⟩} | VQ, PQ, RP |
| `getUseSet` | silica `s` | set of ⟨u, column⟩ | ⟨line 8, id⟩ | LJ, UCR, URR, UQ |
| `getReachableSet` | `p` ∈ P | set of points | line 13 is in the set for line 4 | MPP, MSP, LJ, NC |
| `getLoopSet` | `p` ∈ P | set of loop headers | {line 5, line 11} | UW, LJ, UQ |
| `getControlDependenceSet` | `p` ∈ P | set of ⟨c, i⟩ | {⟨5,1⟩, ⟨8,1⟩, ⟨11,1⟩} | URR |
| `getTransactionSet` | `p` ∈ D | set of points | {line 10} | UW |

### 4.3 Inter-procedural analysis: from one method to a whole app

Section 4.2 assumed everything happens inside one method. Real apps are different in two ways, and Section 4.3 deals with both:

* **Calls.** A database call is usually reached through a chain of method calls (94% of detected interaction points were inter-procedural, with 4 methods in the chain on average).
* **No `main()`.** Android calls the lifecycle methods (`onCreate`, `onStart`, ...) itself. SAND treats **each lifecycle method as an entry point** and starts the analysis from each.

The solutions:

| Problem | SAND's answer |
|---------|---------------|
| Information from different callers must not be mixed | A **Cloned Call Graph (CCG)**: every calling context gets its own copy of the callee, so the analyses behave as if on one big intra-procedural CFG |
| The CCG is huge | **Pruning**: keep only transitive callers and callees of methods containing silicas. Database access is sparse, so 96% of the code is pruned |
| 11 detectors repeat the same work | **Caching** of function outputs and of CFG-level results (for example, the Region Tree is built once per method). Average run time 41 s with caching versus 289 s without |
| An alternative framework (IFDS) exists | **Not used**: not everything fits it (nested transactions cannot be a finite set of data-flow facts), and SAND wants to stay extensible |

**Important limitation.** SAND does *not* model the order of, or data flow between, lifecycle and event callbacks. It treats them as independent. Data read in one callback and used in another is therefore invisible, which is a source of false positives (Section 6).

### 4.4 Implementation and tools

* The abstractions are Java types and methods (familiar, and Turing-complete, so combinable freely). The current target is Android binaries and SQLite. The design could extend to other languages with CFGs and to other string-based APIs such as JDBC.
* **Why Soot and Jimple?** The 1,000 subject apps come from Google Play, so only compiled binaries are available, not source. **Soot** converts them to **Jimple** and builds the CFG and call graph. Jimple looks like simplified Java, with at most one operation per statement and few statement kinds. It is an IR of the bytecode, not source code. It is used instead of decompiling to Java or Kotlin because decompilation is lossy and fragile, source languages have many syntactic forms, and both Java and Kotlin compile to the same bytecode.

| Tool or technique | Role in SAND |
|-------------------|--------------|
| Soot | Binary to Jimple, CFG, call graph (about 42% of run time) |
| Violist | String analysis for the model `r`, ψ, placeholders, column names (about 14% of run time) |
| JSqlParser | Parses SQL strings |
| Reachability, region analysis, control dependence analysis | Standard compiler techniques [1, 16] behind three functions |
| FlowDroid-style taint analysis | Tracking the cursor for `getUseSet` |
| Nested-transaction analysis [39] | `getTransactionSet` |
| Cloned Call Graph [45] | Inter-procedural analysis |
| SuSi list [53] | The list of untrusted-source APIs for Vulnerable-Query |

Most of these are existing building blocks. The paper's contribution is the **abstractions** that package them for database antipatterns.

---

## 5. Building the detectors

Each detector is a short script that combines `find` with the relationship functions. Below, each equation defines the set `T` of detected instances (a silica or a pair of silicas). The paper also explains how each detector differs from existing techniques, which mostly handled only hard-coded SQL, only ORMs, or only logs.

**Unbatched-Writes (UW).** A write that is in a loop but not in a transaction.

```text
(1)  T = {s | s ∈ find("^(insert|update|delete).*")
            ∧ getLoopSet(s.p) ≠ ∅
            ∧ getTransactionSet(s.p) = ∅}
```

**Not-Merging-Projection-Predicates (MPP).** Two reads can run one after another, and the queries are identical except for the projection. This is checked by string comparison on the ψ sets. **Not-Merging-Selection-Predicates (MSP)** is identical except that it compares the selection predicates.

```text
(2)  T = {⟨s1, s2⟩ | s1, s2 ∈ find("^select.*")
            ∧ s2.p ∈ getReachableSet(s1.p)
            ∧ ∃q1, q2 (q1 ∈ ψ(s1.r) ∧ q2 ∈ ψ(s2.r)
              ∧ q1 and q2 are identical except for the projection predicates)}
```

**Loop-to-Join (LJ).** A read `s1`, then a loop that iterates over `s1`'s result, and inside that loop a second read `s2` that uses `s1`'s data.

```text
(3)  T = {⟨s1, s2⟩ | s1, s2 ∈ find("^select.*")
            ∧ s2.p ∈ getReachableSet(s1.p)
            ∧ ∃l (l ∈ getLoopSet(s2.p) ∧ ∃⟨u0, c0⟩ (⟨u0, c0⟩ ∈ getUseSet(s1) ∧ l = u0))
            ∧ ∃⟨u1, c1⟩ (⟨u1, c1⟩ ∈ getUseSet(s1) ∧ u1 = s2.p)}
```

(The paper prints `⟨p0, c0⟩` in the quantifier, which is a typo for `⟨u0, c0⟩`.)

**Vulnerable-Query (VQ).** Report a statement if any external piece of its SQL was produced by an untrusted-source API.

```text
(4)  T = {s | s ∈ find(".*")
            ∧ ∃⟨f, placeholder⟩ (⟨f, placeholder⟩ ∈ getDefSet(s)
              ∧ f invokes a tainted API)}
```

* A **tainted API** is a library method whose *return value is untrusted* (user input, network, files, other apps): a *source* in taint terms. The list is chosen by the script builder. The authors use the **SuSi** list (Rasthofer, Arzt, Bodden, NDSS 2014 [53]), which classifies Android API methods as sources and sinks. The rule itself comes from Livshits and Lam [36].
* SAND does not store program points. It stores API *signatures*, and checks whether the statement `f` that defines the placeholder calls one of them.
* This is a different use of "taint" than in `getUseSet`. Here no separate taint analysis is run, because the string analysis already connected each placeholder to its definition point. Limits: it checks the *source* only, not whether the value was sanitized, and it is only as good as the list.

**Not-Using-Parameterized-Query (PQ).** Report a statement if an external value sits at a position where an SQL data value belongs. The position is identified by parsing with JSqlParser.

```text
(5)  T = {s | s ∈ find(".*")
            ∧ ∃⟨f, x⟩ (⟨f, x⟩ ∈ getDefSet(s) ∧ q ∈ ψ(s.r)
              ∧ x is a data value of q)}
```

**Not-Caching (NC).** Two reads that can run one after another and can issue identical SQL.

```text
(6)  T = {⟨s1, s2⟩ | s1, s2 ∈ find("^select.*")
            ∧ s2.p ∈ getReachableSet(s1.p)
            ∧ ∃q1, q2 (q1 ∈ ψ(s1.r) ∧ q2 ∈ ψ(s2.r) ∧ q1 = q2)}
```

*Could this give many false positives?* The rule is permissive: it needs only *one* matching pair among the possible strings, and reachability means "can", not "will". The paper's measured rate is very small (4 false positives out of 5,965 reports), and it attributes the few false positives to the string analysis treating all branches of a conditional as feasible. Things the paper does not examine are side effects such as a **write between the two reads**, after which the second read legitimately differs. Because a true positive is judged against the antipattern's *definition*, such a case may still count as a true positive. This is a conceptual caveat (my reading), not a result in the paper.

**Unnecessary-Column-Retrieval (UCR).** Let C be the columns selected by the query and O the columns returned by `getUseSet`. Report if some selected column is never used, unless an unknown column ω is present (which could be any column).

```text
(7)  T = {s | s ∈ find("^select.*") ∧ ∃c ∈ C (c ∉ O) ∧ ∄o ∈ O (o = ω)}
```

**Unnecessary-Row-Retrieval (URR).** There is an `if` that reads a fetched column, and every other use of the fetched data is control dependent on that `if`.

```text
(8)  T = {s | s ∈ find("^select.*")
            ∧ ∃⟨u0, c0⟩ (⟨u0, c0⟩ ∈ getUseSet(s) ∧ u0 is an If statement
              ∧ c0 ≠ null
              ∧ ∀⟨u, c⟩ (⟨u, c⟩ ∈ getUseSet(s) ∧ u ≠ u0
                ⟹ u0 ∈ getControlDependenceSet(u)))}
```

* Reading the formula: part one finds "the filter" (an `if` reading a real column). The ∀ part says *"for every other use `u` of the result, the filter is among the decisions guarding `u`"*. Then rows that fail the filter are fetched for nothing, and the filter belongs in the SQL `WHERE` clause.
* The prose in the paper writes `getControlDependenceSet(p)`, but `p` is undefined there. The equation's `u` is the correct version. Also, the function returns pairs, so `u0 ∈ ...` means "u0 is the branching statement of some pair".
* A subtlety (my observation): `getUseSet` also records plain cursor uses with annotation `null`, such as `moveToNext()` in the loop header, which are not guarded by the filter. Read literally, the ∀ would then fail for typical loops. The real script presumably considers only column uses, but the paper does not say.

**Unbounded-Query (UQ).** A select that may return an unbounded number of rows (for example no `LIMIT`), and a loop that iterates over its result.

```text
(9)  T = {s | s ∈ find("^select.*")
            ∧ ∃q (q ∈ ψ(s.r) ∧ q is unbounded)
            ∧ ∃⟨u1, c1⟩, ⟨u2, c2⟩ (⟨u1, c1⟩ ∈ getUseSet(s)
              ∧ ⟨u2, c2⟩ ∈ getUseSet(s) ∧ u1 ∈ getLoopSet(u2))}
```

**Readable-Password (RP).** Find password comparisons, then check how the compared value was produced.

```text
(10) T = {s | s ∈ find(".*password = .*")
            ∧ ∃⟨f, x⟩ (⟨f, x⟩ ∈ getDefSet(s)
              ∧ x is at the position after "password ="
              ∧ f invokes an encryption API)}
```

* **Watch the polarity.** The antipattern is a *readable* (unencrypted) password, so the detector should report a statement when the value does **not** come from an encryption API. As printed, the equation says the opposite ("f invokes an encryption API"), so it most likely lacks a negation. This is my inference. The paper's clean result (53 true positives and no false positives, checked manually) suggests the implemented detector is correct, and the public code would settle it.
* No placeholder means no match: a hard-coded password in the SQL would not be caught by this form. The set of "encryption APIs" must be defined by the script builder, as for tainted APIs.

---

## 6. Evaluation

Three research questions: **RQ1** accuracy, **RQ2** speed, **RQ3** size and complexity of the detectors.

**Subjects.** 1,000 top-ranked Google Play apps taken from all 34 store categories (and confirmed to work with Soot). By size: 16% have under 10K bytecodes, 48% between 10K and 100K, and 36% over 100K.

### 6.1 RQ1: Accuracy

**Protocol.**

* An instance is a **true positive** if it conforms to the *definition* of the antipattern (for example, a column that is read but never used). It is a false positive if the definition does not hold.
* For every detected instance, the authors decompiled the app and inspected the methods in the call chain by hand.
* **Recall could not be measured.** It would require building a ground truth over *all* the bytecode of 1,000 apps. Only precision is reported.
* **Baseline.** Because original tools were unavailable or for other platforms, SAND was reconfigured to mimic their assumptions (hard-coded strings, one-to-one API-to-SQL mappings). These are the "Modified" columns.

**Table 3: results.**

| Antipattern | # TPs/FPs (SAND) | # DB points | # Apps | # TPs/FPs (Modified) |
|-------------|------------------|-------------|--------|----------------------|
| UW | 990/0 | 990/0 | 151/0 | 943/0 |
| MPP | 262/0 | 156/0 | 15/0 | 54/0 |
| MSP | 8,696/48 | 508/32 | 21/1 | 21/0 |
| LJ | 111/0 | 173/0 | 20/0 | 96/0 |
| VQ | 2,398/0 | 2,398/0 | 78/0 | N/A |
| PQ | 1,748/0 | 1,748/0 | 189/0 | N/A |
| NC | 5,961/4 | 1,144/8 | 80/4 | 4,478/4 |
| UCR | 2,939/18 | 2,939/18 | 270/6 | 1,871/12 |
| URR | 108/0 | 108/0 | 35/0 | N/A |
| UQ | 1,517/0 | 1,517/0 | 319/0 | 858/0 |
| RP | 53/0 | 53/0 | 8/0 | N/A |

**How to read the table.** In every SAND column, the slash separates the **true-positive side (left)** from the **false-positive side (right)**. The columns differ in what they count:

| Column | Counts |
|--------|--------|
| # TPs/FPs | Detected **instances** (a silica, or a pair of silicas for MPP, MSP, LJ, NC) |
| # DB points | **Distinct interaction points** involved in those instances |
| # Apps | **Distinct apps** containing at least one such instance |

* For single-silica antipatterns, one instance is one interaction point, so the first two columns are equal (for example VQ: 2,398 and 2,398).
* For pair-based antipatterns, points are shared across pairs, so the numbers differ (MSP: 8,696 pairs but 508 points; NC's 4 false pairs involve 8 points).
* The two app numbers around a slash are not a partition (an app can appear on both sides), and apps cannot be summed down the column. The TP side adds up to 1,186, but only 383 distinct apps are affected, so an affected app has about three different antipatterns on average.
* "N/A" means the original technique made no assumption about how SQL is built, so no restricted variant exists.

**Discussion.**

* **Precision** is 99.4% to 100% (the lowest are MSP and UCR). Instance counts are heavily concentrated for MSP (8,696 instances in only 21 apps), and false positives are localized (MSP's 48 come from one app).
* **Modeling matters.** Full SAND finds far more true positives than the restricted versions, for example 262 versus 54 for MPP (almost 80% fewer in the restricted one). Evidence: 94% of detected interaction points are inter-procedural (4 methods in the chain on average), and only 13% have a fully hard-coded SQL string. The exception is Unbatched-Writes, which only needs to know whether a statement is a write, and in Android SQLite the API signature alone usually tells that.
* **Two sources of false positives:**
  1. SAND does not model **inter-callback** control and data flow, so data used in another lifecycle method is missed (causing UCR false positives). The authors call this an open problem in program analysis.
  2. The string analysis is **safe but imprecise** for conditional strings: all branches are treated as feasible (causing a few NC and MSP false positives).
* *Reading note (my arithmetic):* Section 4.1.1 mentions 13,418 distinct interaction points behind detected instances, but the "# DB points" column of Table 3 sums to only about 11,800, and a distinct count cannot exceed the sum. The paper does not explain the gap.

### 6.2 RQ2: Speed

* Average run time **41 s**, median **21 s**, and 92% of apps finish within 60 s, for all 11 detectors including the bytecode conversion.
* Breakdown: Soot conversion about 42% (18 s), Violist string analysis about 14% (6 s).
* Without caching the average is 289 s, seven times slower. The full-power string analysis therefore finds more true positives without a large time cost.

### 6.3 RQ3: Detector complexity

**Table 4: statistics of the detection scripts.**

| Antipattern | # Predicates | LOC | Cyclomatic complexity |
|-------------|--------------|-----|-----------------------|
| UW | 3 | 12 | 4 |
| MPP | 3 | 25 | 11 |
| MSP | 3 | 25 | 11 |
| LJ | 7 | 45 | 13 |
| VQ | 3 | 18 | 5 |
| PQ | 4 | 25 | 7 |
| NC | 5 | 21 | 8 |
| UCR | 6 | 29 | 8 |
| URR | 7 | 52 | 14 |
| UQ | 4 | 74 | 19 |
| RP | 4 | 29 | 7 |

Mean 32 lines, median 25. Ten of eleven scripts have under or near 50 lines. Six have complexity within 10, ten within 15, and all within 20. The outlier is Unbounded-Query (74 lines, complexity 19) because about 40 lines process the query string to decide whether it is bounded. Without that part its complexity would be 9. So the abstractions allow compact detectors.

---

## 7. Threats to validity

The conclusions rely on the 11-antipattern list being representative. The authors used *all* antipatterns of a survey that followed established literature-review practice. SAND can take on new antipatterns **as long as its vocabulary of abstractions is adequate**, which links back to the point in Section 3: the seven categories are only as complete as the survey they came from. The high precision on all rules is offered as evidence that both the abstractions and the rules are well defined.

## 8. Related work

* The closest work is by Dasgupta et al. [14]. It covers only a subset of the relationships SAND covers (no reachability, loops, transactions), and handles only string concatenation and simple control flow.
* Approaches that first extract SQL statements and then analyze them (code smells, SQL fault repair, schema-constraint violations) cannot model complex strings and control flow, and focus on the SQL text alone.
* General analysis frameworks (symbolic execution, refactoring, instrumentation, privacy leaks, design rules) do not target application-DBMS relationships.
* Other antipattern detectors are either **dynamic** (profiling, query logs) or **static but tailored** to specific antipatterns. SAND is static and extensible.

## 9. Conclusion

SAND derives seven categories of application/database relationships from the literature, packages them as reusable abstractions (silicas and eight relationship functions), and shows that all 11 known SQL antipatterns can be specified in 12 to 74 lines of Java. On 1,000 real Android apps it achieves at least 99.4% precision with an average of 41 seconds per app.

---

## Takeaways and caveats

**Takeaways**

1. The core insight is **a small, reusable vocabulary** (seven relationship categories) derived bottom-up from existing detectors.
2. The **silica ⟨p, r⟩** pairs *where* a query is issued with a symbolic model of *what* can be issued. Unknown values are kept as placeholders.
3. Most of the machinery reuses standard techniques (CFG reachability, region trees, control dependence, taint, string analysis). The contribution is how they are packaged for database-related questions.
4. Accuracy gains over restricted baselines come from modeling dynamic strings and inter-procedural call chains.

**Caveats to remember**

* Only precision was measured, never recall, and true positives are judged against the antipattern's definition, not against whether fixing them is worthwhile.
* Callbacks are treated as independent, and the string analysis keeps all branches feasible. These are the two documented sources of false positives.
* SAND assumes table creation is in the app code, and does not yet analyze pre-built database files.
* A few details in the printed paper look like typos (the `p` in the URR prose, the missing negation in the RP equation, the "three" vs four antipatterns for `getUseSet`, and the 13,418 point count).