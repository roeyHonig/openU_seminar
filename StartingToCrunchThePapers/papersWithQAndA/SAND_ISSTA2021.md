<!-- TODO: placeholder comment -->
# SAND: A Static Analysis Approach for Detecting SQL Antipatterns

**Authors:** Yingjun Lyu, Sasha Volokh, William G. J. Halfond, Omer Tripp
**Affiliation:** Amazon (Yingjun Lyu, Omer Tripp); University of Southern California (Sasha Volokh, William G. J. Halfond). Note: This research was done while Yingjun Lyu worked at the University of Southern California.
**Published:** ISSTA '21: Proceedings of the 30th ACM SIGSOFT International Symposium on Software Testing and Analysis, July 11–17, 2021, Virtual, Denmark
**DOI:** [10.1145/3460319.3464818](https://doi.org/10.1145/3460319.3464818)
**ISBN:** 978-1-4503-8459-9/21/07

---

## ABSTRACT

Local databases underpin important features in many mobile applications, such as responsiveness in the face of poor connectivity. However, failure to use such databases correctly can lead to high resource consumption or even security vulnerabilities.

We present **SAND**, an extensible static analysis approach that checks for misuse of local databases, also known as **SQL antipatterns**, in mobile apps. SAND features novel abstractions for common forms of application/database interactions, which enables concise and precise specification of the antipatterns that SAND checks for. To validate the efficacy of SAND, we have experimented with a diverse suite of 1,000 Android apps. We show that the abstractions that power SAND allow concise specification of all the known antipatterns from the literature (12-74 LOC), and that the antipatterns are modeled accurately (99.4-100% precision). As for performance, SAND requires on average 41 seconds to complete a scan on a mobile app.
<!-- TODO: What are these anti-patterns from the literature?, where are they listed?, is this refereeing a different paper listed in the references of this paper and if so, I would like you to point me out tot the source cause I would like to add it to my final summary of this paper -->

<details style="color:blue;">

<summary>
In Depth --- The 11 SQL Antipatterns targeted by SAND and their original research source
</summary>

<p style="color:red;">
Q: What are the SQL antipatterns mentioned in the paper, where are they listed, and what is their original source?
</p>

The SQL antipatterns targeted by SAND are derived from reference [37] in the paper's bibliography:

Y. Lyu, A. Alotaibi, and W. G. J. Halfond. 2019. *Quantifying the Performance Impact of SQL Antipatterns on Mobile Applications*. In Proceedings of the 2019 IEEE International Conference on Software Maintenance and Evolution (ICSME), pages 53–64.

DOI: https://doi.org/10.1109/ICSME.2019.00015

The SAND paper explicitly lists these antipatterns in Table 1, Section 3, and implements detection rules for all eleven of them:

1. **Unbatched-Writes (UW):** Performing multiple database write operations inside a loop without wrapping them in a transaction.

2. **Not-Merging-Projection-Predicates (MPP):** Executing multiple similar SELECT queries that differ only in the columns they retrieve, instead of merging them into one query.

3. **Not-Merging-Selection-Predicates (MSP):** Executing multiple similar SELECT queries that differ only in their filtering conditions, instead of combining those conditions into one query.

4. **Loop-to-Join (LJ):** Performing repeated database queries inside a loop when the same operation could potentially be expressed as a single query using a JOIN.

5. **Vulnerable-Query (VQ):** Constructing SQL statements using untrusted external input, potentially exposing the application to SQL injection.

6. **Not-Using-Parameterized-Query (PQ):** Dynamically inserting data values directly into SQL strings instead of using parameterized queries.

7. **Not-Caching (NC):** Executing identical database queries repeatedly instead of caching and reusing their results.

8. **Unnecessary-Column-Retrieval (UCR):** Retrieving database columns that the application never actually uses.

9. **Unnecessary-Row-Retrieval (URR):** Retrieving rows that are subsequently used only to determine a condition, when that condition could potentially be evaluated directly in the database.

10. **Unbounded-Query (UQ):** Executing queries that retrieve potentially unlimited numbers of records without an appropriate limit.

11. **Readable-Password (RP):** Storing or comparing passwords in readable, unencrypted form in database operations.

These antipatterns cover different aspects of database misuse, including performance inefficiencies, excessive resource consumption, and security vulnerabilities.

</details>


## CCS CONCEPTS

- Software and its engineering → Software defect analysis; Software defect analysis;
- Security and privacy → Software and application security;

## KEYWORDS

Mobile applications; database; performance; security.

## ACM Reference Format

Yingjun Lyu, Sasha Volokh, William G. J. Halfond, and Omer Tripp. 2021. SAND: A Static Analysis Approach for Detecting SQL Antipatterns. In Proceedings of the 30th ACM SIGSOFT International Symposium on Software Testing and Analysis (ISSTA '21), July 11–17, 2021, Virtual, Denmark. ACM, New York, NY, USA, 13 pages. https://doi.org/10.1145/3460319.3464818

---

## 1 INTRODUCTION

Easy access to, and management of, data is essential for many mobile apps. Local databases, such as SQLite [18], store data directly on the mobile device. This improves the app's reliability and responsiveness, especially when the underlying mobile device does not have a reliable connection. These benefits have led to the widespread use of local databases. In fact, a recent study found that nearly 60% of mobile apps make use of local databases as part of their implementation [38].

Despite the benefits that local databases offer to developers, there are costs that come with database usage. Studies have found that local database services are among the top three resource-consuming services on mobile devices [32, 34]. Although all kinds of database interactions can be resource intensive, certain usage patterns can be especially problematic. According to a recent study [37], bad programming practices in using database operations, also known as **SQL antipatterns**, can have significant impact on the mobile app's resource consumption, including runtime and energy. In addition to performance issues, SQL antipatterns can undermine the security of mobile apps, for example by causing SQL injection or information leakage vulnerabilities [26, 66].
<!-- TODO: Please explain to me in short what is SQL injection -->
<details style="color:blue;">

<summary>
In Depth --- Examples of vulnerable string-concatenated SQL vs. safe parameterized queries
</summary>

<p style="color:red;">
Q: Can you show SQL code snippets illustrating SQL injection?
</p>

Below is a **vulnerable** example where untrusted `userInput` is concatenated directly into the SQL string (similar to the query style in Listing 1 of the paper):

```java
String userInput = text.getText().toString();
String sql = "SELECT id, name, grade FROM students WHERE name = '" + userInput + "'";
Cursor cursor = database.rawQuery(sql, null);
```

If an attacker enters `' OR '1'='1`, the resulting SQL statement becomes:

```sql
SELECT id, name, grade FROM students WHERE name = '' OR '1'='1'
```

Because `'1'='1'` is always true, the `WHERE` clause evaluates to true for every row, exposing all records in the `students` table. Even worse, if the API allows multiple statements or stacked queries, input like `'; DROP TABLE students; --` attempts to alter or destroy database data.

By contrast, using **parameterized queries** (avoiding the **Not-Using-Parameterized-Query (PQ)** and **Vulnerable-Query (VQ)** antipatterns) keeps SQL structure separate from untrusted data values:

```java
String userInput = text.getText().toString();
Cursor cursor = database.rawQuery(
    "SELECT id, name, grade FROM students WHERE name = ?",
    new String[]{ userInput }
);
```

With a parameterized query, `' OR '1'='1` is treated strictly as a literal string value to match against `name`, rather than executable SQL syntax.

</details>
Although there is great value in detecting SQL antipatterns in mobile apps given the widespread use of local databases, designing a precise and efficient detector for this problem domain is nontrivial. The first challenge is the need to model SQL statements. Dynamically constructed string-based SQL statements are prevalent in modern mobile apps [38]. Such SQL statements are built through a sequence of string operations (like concatenation), and may vary across different code paths. Beyond SQL statements, there are other aspects that need to be modeled. As one example, an antipattern that concerns inefficient database writes requires reasoning about loops and transactions, which are challenging to model effectively [17]. The modeling needs that arise from the problem domain of local database usage, and the varying aspects that different antipatterns touch on (security, performance, reliability, and so on), motivate domain-specific abstractions. The goal of such abstractions is to encapsulate modeling complexities that stem from application/database interactions, so that antipatterns can be specified easily and accurately.

We present **SAND (SQL Antipattern Detection)**, an extensible analysis approach powered by a novel set of abstractions, which is able to check — with high accuracy and efficiency — for all known antipatterns. Thanks to the separation between specification of SQL antipatterns and the underlying abstractions, SAND can be extended with additional antipatterns as these are discovered.

We have implemented a prototype version of SAND for the Android platform, where the abstractions take the form of Java types and methods. Our evaluation — consisting of all of the 11 SQL antipattern rules reported in a recent survey [37], and a suite of 1,000 Android apps — indicates that SAND is effective and efficient. The detection rules can be compactly expressed using 12–74 lines of fairly straightforward Java code, which validates the efficacy of the abstractions we chose and gives hope that future antipatterns can also be specified with relative ease. At the same time, the rules yield thousands of instances of SQL antipatterns in 38% of the subject apps with ≥99.4% precision. SAND is able to identify more true positives than existing techniques given the same detection rules. Its performance is also encouraging. Running all of the 11 detectors requires an average of 41 seconds per app.
<!-- TODO: I need some clarification regarding this sentence: "where the abstractions take the form of Java types and methods", what exactly are they talking about?, I mean, later in this paper, we are introduced to the actual mathematical formats that are the abstractions. Do they mean they modelled this mathematical functions in java code and wrapped them in certain class?, is that the framework they eventually build to implement SAND? -->
<details style="color:blue;">

<summary>
In Depth --- How SAND's mathematical abstractions map to Java types, methods, and Soot/Jimple
</summary>

<p style="color:red;">
Q: What does "where the abstractions take the form of Java types and methods" mean, and how does it relate to the mathematical definitions and SAND's implementation?
</p>

Yes—the mathematical tuples and functions in Sections 4.1 and 4.2 are the formal specifications of SAND's abstractions, and in the implementation (Section 4.4) the authors realize those abstractions as Java types and methods that detector writers call.

Specifically:
* **Formal abstractions vs. Java API:** Concepts like a silica tuple $\langle p, r \rangle$ and functions such as `getSQLModel`, `find`, `getDefSet`, `getUseSet`, `getReachableSet`, `getLoopSet`, `getControlDependenceSet`, and `getTransactionSet` are defined mathematically in the paper so the analysis logic is unambiguous. In code, those concepts are exposed as Java types/classes and methods so antipattern detectors can be written in standard Java (12–74 LOC per detector) without learning a domain-specific query language.
* **Underlying framework:** SAND is built on top of the **Soot** static analysis framework (converting Android binaries into **Jimple** bytecode) and extends the **Violist** string analysis IR along with analyses for control flow, loops (Region Trees), control dependence, cursor taint/column tracking, and nested transactions.
* **Open-source implementation:** The authors released this implementation under Apache v2.0 at `https://github.com/USC-SQL/SAND`.

</details>
<!-- TODO: when it says "given the same detection rules", I wonder, how exactly did they gave the other technics the same detector rules to make the compartment valid? -->
<details style="color:blue;">

<summary>
In Depth --- How SAND compared against prior antipattern detectors using modified assumptions
</summary>

<p style="color:red;">
Q: How did the authors compare SAND against existing techniques "given the same detection rules" to make the evaluation fair?
</p>

Many original antipattern detectors from prior work were either unavailable or built for different languages/platforms (such as Ruby, PHP, web ORMs, or SQL query logs) or made simplifying assumptions like hard-coded SQL strings or one-to-one ORM mappings.

To keep the comparison controlled on the same 1,000 Android apps and the same antipattern detection rules (Section 6.1.1 and Section 5):
* The authors kept the **same high-level antipattern detection rules** (Table 1 / Equations 1–10), rather than changing what antipattern was being checked.
* They **configured/modified SAND's underlying analyses** to match the restrictive assumptions of each original technique (for example, restricting query modeling to hard-coded strings or one-to-one API-to-SQL mappings where the original detector assumed that).
* Where an original technique did not make assumptions about how SQL statements were constructed (marked **N/A** in Table 3, such as VQ, PQ, URR, and RP), there was no difference in accuracy from restricting SQL construction modeling.

This shows how much of SAND's true-positive gain comes from modeling dynamic string construction, inter-procedural call chains, and database/program relationships rather than changing the rule definitions themselves.

</details>


The structure of this paper is as follows. Background information is introduced in Section 2. The details of our abstractions are illustrated in Section 3 and Section 4. The detectors are explained in Section 5. The results of our evaluation are reported in Section 6. The threats to the validity of our evaluation are discussed in Section 7. Lastly, we discuss related work in Section 8 and conclude our paper in Section 9.

## 2 BACKGROUND

SQL is a domain-specific language used to access and manipulate databases. It is the dominant language to interact with databases [50], including in particular SQLite. SQL terminology that we use throughout the rest of the paper includes **projection**, which chooses a subset of columns (or expressions) according to criteria on their attributes, and **selection**, which ranges over rows.
<!-- TODO: I need some clarifications, in very short, tell me a little bit about sqlLite and how it differs from SQL -->
<details style="color:blue;">

<summary>
In Depth --- SQLite vs. SQL: an embedded database engine vs. a query language
</summary>

<p style="color:red;">
Q: What is SQLite briefly, and how does it differ from SQL?
</p>

**SQL** (Structured Query Language) is a **language** used to define, query, and manipulate relational data. **SQLite** is an actual **database engine/library** that stores data locally in a file on the device (such as an Android phone) and executes SQL statements.

Key differences:
* **Language vs. implementation:** SQL is the syntax/standard (used across systems like PostgreSQL, MySQL, and SQLite); SQLite is a lightweight, serverless, embedded database engine that uses SQL.
* **Server vs. local file:** Traditional client-server databases run a separate database server process over a network, whereas SQLite embeds directly into the application and reads/writes directly to the app's local storage on the device.

</details>
In Table 1, we show a list of SQL antipatterns from the literature. The full definition, rationale, and related techniques for these SQL antipatterns can be found in a recent literature survey [37].

A local database reads from, and writes to, the device's file system. In the Android ecosystem, SQLite has become the most common local database service. It is used in over 90% of all Android apps that make use of a local database service [38]. The Android runtime allows developers to manage a SQLite database using the class `SQLiteDatabase`. Two types of API signatures are provided in this class to interact with a database (read or modify its contents). The first type allows an entire SQL statement to be specified as a raw string that is passed as a parameter to the API, as shown at line 13 of Listing 1. The second type of signature predetermines the type of a database command, such as SELECT, and allows different parts of the command to be specified as arguments, as shown at line 4 of Listing 1. Internally, APIs that follow the second type combine the parameters through string concatenations and convert them into a complete SQL statement in the form of a raw string. We refer to the program locations that perform API invocations to issue SQL commands to the database as **database interaction points**.
<!-- TODO: small clarification about the line of code in "line 13 of Listing 1" , it says: database.execSQL("INSERT INTO reg (id) VALUES (" + id + ")");   I understand this is an example for directly executing an SQL statement, my question is, what exactly is INSERT INTO reg (id).   Wha exactly is going on there?-->
<details style="color:blue;">

<summary>
In Depth --- What INSERT INTO reg (id) VALUES (...) does in Listing 1
</summary>

<p style="color:red;">
Q: What is `INSERT INTO reg (id)` doing in line 13 of Listing 1?
</p>

`INSERT INTO reg (id) VALUES (" + id + ")` is a SQL statement that **adds a new row** into a table named `reg`, populating only its `id` column with the value of the Java variable `id`.

In Listing 1:
* `INSERT INTO reg` specifies the target table (`reg`).
* `(id)` specifies the column name in `reg` receiving the value.
* `VALUES (...)` supplies the value to insert for that column.
* Because `+ id +` is concatenated directly into the string inside a `for` loop (and inside a `while` loop), each iteration runs a separate `INSERT` statement—which is why the paper uses it to illustrate **Unbatched-Writes (UW)** and how SAND models string-built SQL with placeholder `X7`.

</details>
<!-- TODO: This is very important I believe very much later when the silicas will be introduced. I need to understand, when the authors of the paper write here "We refer to the program locations that perform API invocations to issue SQL commands to the database as database interaction points" what exactly is considered an interaction point and can that be dynamically inerpertate?, what I mean is, does the entire code chunk of listing 1 (meaning the entire main function) can be an interaction point? Or do we mean a rigid definition of only using 1 of the 2 API"s meaning the exact lines where we call "execSQL" or Cursor cursor = database.query() ?-->
<details style="color:blue;">

<summary>
In Depth --- What a "database interaction point" p is in SAND (and in Listing 1)
</summary>

<p style="color:red;">
Q: Is a "database interaction point" an entire function/block or the specific API invocation site issuing a SQL command?
</p>

In SAND, a **database interaction point** $p \in D$ is the **specific program point (API invocation site) that issues a SQL command to the database**—not an entire method like `main()` or a whole code block.

Specifically (Section 2 and Section 4.1):
* It refers to the program locations invoking database APIs (such as `SQLiteDatabase` methods in Android) that pass either a raw SQL string or structured command arguments to execute/query the database.
* In **Listing 1**, the database interaction points are the specific calls that issue SQL commands—such as `database.query(...)` (line 4) and `database.execSQL(...)` (line 13)—rather than the entire `main()` method or surrounding `while`/`for`/`if` blocks.
* Those surrounding loops, conditionals, transactions, and data flows are **not** part of $p$ itself; instead, SAND pairs $p$ with its SQL string model $r$ into a silica $\langle p, r \rangle$ and analyzes relationships around $p$ using functions like `getLoopSet(p)`, `getTransactionSet(p)`, `getReachableSet(p)`, `getDefSet(s)`, and `getUseSet(s)`.
* Because SAND is a **static analysis** (built on Soot/Jimple and Violist), $p$ is identified statically at API call sites (with potential SQL variants/external inputs captured in $r$ and placeholders), rather than being dynamically interpreted at runtime.

</details>

There are two ways to select which columns to return in SQL. The first way is to explicitly specify the columns. For example, "SELECT id, name, grade FROM students". The second way is to use the "SELECT *" syntax, which implicitly selects all the columns from the table. After issuing the query, cursors are used to store the data retrieved from the database. Applications interact with the cursor object to iterate over the rows of the result (line 5 of Listing 1), and read the columns (line 7 of Listing 1). Retrieving a desired column from the cursor object is achieved by specifying the column index or column name. For example, at line 7 of Listing 1, the index zero is used to retrieve the first read column, id.

## 3 IDENTIFYING IMPORTANT DATABASE/APPLICATION RELATIONSHIPS

Our approach, SAND, provides abstractions for many different types of application/database interactions, which enable the concise and precise specification of SQL antipatterns that SAND can then detect. Given that new SQL antipatterns have been reported in the literature almost continuously from early 2005 to present times (e.g., [2, 5, 11, 27, 36, 39, 40, 49, 61, 62]), a key design goal is to define robust and widely applicable abstractions will enable SAND to detect known SQL antipatterns and provide for future extensibility. This goal is challenging since there are many types of, and variations on, SQL antipatterns. An appropriate set of abstractions must bridge across these variations to enable concise specifications. Therefore, a key contribution of this paper is in addressing the questions of what to abstract, and what abstractions to use, to detect SQL antipatterns effectively.

To address this challenge requires us to decide which application/database relationships should be represented as abstractions. These chosen abstractions ultimately determine the degree to which SAND is able to cover the full spectrum of SQL antipatterns, and so a rigorous process is needed. To this end, we analyzed the complete list of SQL antipatterns and their corresponding detectors, as described in a literature review [37]. These detectors, and their underlying algorithms, contain information about what to analyze and how to analyze the database access code. These are strong hints as to what should be included in the abstraction.

The process of identifying important application/database relationships can be divided into three steps. First, given a SQL antipattern, we identified the detection rules proposed by its existing detectors. These rules do not include the details of the detectors' underlying analyses, but describe how those detectors judge whether a given database access code matches the antipattern. Second, given the detection rules, we extracted the application/database relationships that were analyzed by each rule. Finally, we categorized the extracted application/database relationships based on their type.<!-- TODO: explain to me the 3rd step - "we categorized the extracted application/database relationships based on their type" -->
<details style="color:blue;">

<summary>
In Depth --- Step 3 of the process: sorting the extracted relationships into 7 reusable categories (Table 1 to Table 2)
</summary>
<p style="color:red;">
Q: What does the third step, "we categorized the extracted application/database relationships based on their type", actually mean, and what is it used for?
</p>

**Short version.** After steps 1 and 2, the authors have a free-text list of "things a detector needs to know" for each of the 11 antipatterns (the third column of Table 1). Many of these phrases are the same kind of fact, worded slightly differently for different antipatterns. Step 3 groups every phrase into a bucket according to *what kind of program/database fact it is about*. Seven buckets come out of this, and they become the seven columns of Table 2. Each bucket later turns into one reusable abstraction in Section 4.

### The three steps as a pipeline

| Step | What the authors did | Where the result is shown |
|------|----------------------|---------------------------|
| 1 | For each antipattern, collected the *detection rule* used by existing detectors in the literature (only the rule, not the internals of the tool). | Table 1, column 2 |
| 2 | From each rule, extracted the *application/database relationships* the rule has to reason about (e.g. "is this write inside a loop?", "are these two queries identical except for the SELECT list?"). | Table 1, column 3 |
| 3 | Looked across all 11 lists and grouped the extracted relationships by their *kind*. | Table 2 |

### What "based on their type" means here

"Type" here means the kind of relationship, for example "a fact about the SQL text", "a fact about loops", or "a fact about transactions". Do not confuse it with the phrase "the type of the SQL statements" in Table 1, which means SELECT vs INSERT vs UPDATE vs DELETE. That phrase is itself one of the items being categorized.

Step 2 produces phrases like these:

- "The type of the SQL statements" (appears in UW, MPP, MSP, LJ, NC, UCR, URR)
- "The concrete SQL statements" (MPP, MSP, NC, UQ, RP)
- "The control flow relationship between the program point that issues the SQL statement and the loops" (UW, LJ, UQ)
- "The data flow of the output of the SQL statements" (LJ, UCR, URR, UQ)

Step 3 notices that these recur and that several are facts about the same thing. For example, "type of statement", "concrete statement", "projection predicates" and "data values" are all facts about the SQL string itself, so they go into one bucket called *SQL statements*. On the other hand, "relationship with loops", "relationship with open transactions" and "dependence on an if-branch" are all control-flow-ish, but each needs a different analysis (region trees, a nesting counter, control dependence analysis). So they are kept as three separate buckets.

### Worked examples

**Unbatched-Writes (UW)** has three relationships in Table 1:

1. type of the SQL statement goes to the **SQL statements** bucket
2. control flow with respect to loops goes to the **Loop** bucket
3. control flow with respect to open transactions goes to the **Transaction** bucket

This is exactly the UW row of Table 2: SQL stmts = (1), Loop = (2), Transaction = (3).

**Loop-to-Join (LJ)** has four relationships:

1. type of the SQL statement goes to **SQL statements**
2. data flow of the output goes to **Output use**
3. reachability between the two interaction points goes to **Reach**
4. control flow with respect to loops goes to **Loop**

### How to read Table 2

- Columns are the categories (the abstractions SAND must provide).
- Rows are the antipatterns.
- The number in a cell is **not** the category number. It is the index of the item in that antipattern's own third column of Table 1. A blank cell means the antipattern does not need that category.

Counting the filled cells per column shows how general each category is:

| Category | # antipatterns that need it |
|----------|-----------------------------|
| SQL stmts | 10 of 11 (all but VQ) |
| Output use | 4 (LJ, UCR, URR, UQ) |
| Reach | 4 (MPP, MSP, LJ, NC) |
| Input def | 3 (VQ, PQ, RP) |
| Loop | 3 (UW, LJ, UQ) |
| Ctrl dep | 1 (URR) |
| Transaction | 1 (UW) |

### Why the authors do this

- **It turns 11 custom analyses into a small shared vocabulary.** Each category is implemented once (Section 4) and reused by every detector that needs it, which is also why caching analysis results works well (Section 4.3).
- **It is the basis of the extensibility claim.** A future antipattern can be specified concisely if it only needs these seven kinds of relationships.
- **It is bottom-up and driven by the literature.** The categories are not invented in the abstract. They come from what existing detectors actually analyze.

### Caveat worth noting in your summary

Section 7 (Threats to Validity) says SAND can handle new antipatterns "as long as our vocabulary of abstractions is adequate". The seven categories are only as complete as the 11-antipattern survey [37] they were derived from. A new antipattern needing a different kind of fact (for example schema or index information) would require a new category and abstraction.

</details>

Following these three steps, we analyzed each of the SQL antipatterns and their detectors. The results of the first two steps are summarized in Table 1, where we show the detection rules and the corresponding application/database relationships. The results of the third step are summarized in Table 2. Each column represents one category of application/database relationships. Each row represents how an antipattern's relationships (the items in the third column of Table 1) map to the general categories of application-database relationships. There are seven different kinds of application-database relationships. These are: (1) SQL statements; (2) data dependencies with respect to an SQL statement's input and (3) output; (4) reachability relationships; (5) loops; (6) control dependencies; and (7) transactions. This set of important application/database relationships forms the basis for the design of the SAND abstractions.<!-- TODO: I'm a bit confused about the 7 steps ("These are: (1) SQL statements; (2) data dependencies with respect to an SQL statement's input and (3) output; (4) reachability relationships; (5) loops; (6) control dependencies; and (7) transactions."), especially 2,3 and 4, I don't exactly understand if 3 is the output, please list in a different row each item-->
<details style="color:blue;">

<summary>
In Depth --- The 7 kinds of application/database relationships, one per row, with plain-language meaning of items 2, 3 and 4
</summary>
<p style="color:red;">
Q: Can you list the 7 kinds of application/database relationships one per row, and explain especially (2) input data dependencies, (3) output data dependencies and (4) reachability?
</p>

**First, a small clarification.** These are 7 *kinds* (categories) of relationships, not 7 steps. The "steps" in this section of the paper are the three-step process (collect rules, extract relationships, categorize). Also, yes: **(3) is the output**. Items (2) and (3) are the two directions of data flow around one SQL statement, and (4) is a different thing entirely (ordering of execution, no data involved).

All examples below use Listing 1 and the line numbers used in the paper's text.

| # | Kind of relationship (Table 2 column) | The question it answers | Nature | Example from Listing 1 | Antipatterns that need it | SAND function (Section) |
|---|---------------------------------------|-------------------------|--------|------------------------|---------------------------|-------------------------|
| 1 | SQL statements (*SQL stmts*) | What SQL can be issued at this call site: its kind (SELECT/INSERT/...), its concrete text, its projection and selection predicates, its data values? | Facts about the SQL string itself | Line 4 issues `SELECT id, name, grade FROM students WHERE name = X3`. Line 13 issues `INSERT INTO reg (id) VALUES (X7)`. | UW, MPP, MSP, LJ, PQ, NC, UCR, URR, UQ, RP | `getSQLModel`, `find`, and the concrete-string set ψ (4.1) |
| 2 | Data dependency on the statement's **input** (*Input def*) | Where do the values that get spliced into the SQL string come from? | Data flows **into** the SQL statement (traced backwards from the SQL string to the places its pieces were defined) | The placeholder X7 in the line 13 statement was defined at line 7 (`id = cursor.getInt(0)`). The placeholder X3 in line 4 comes from `userInput` (line 3, read from a text field). | VQ, PQ, RP | `getDefSet` (4.2.1) |
| 3 | Data dependency on the statement's **output** (*Output use*) | After the query runs, what does the program do with the result: which columns does it use, where, and how? | Data flows **out of** the SQL statement (traced forwards from the returned cursor to its uses) | The line 4 query returns a cursor. Column `id` is used at line 8, giving the tuple ⟨line 8, id⟩. Columns `name` and `grade` are never used. | LJ, UCR, URR, UQ | `getUseSet` (4.2.2) |
| 4 | Reachability (*Reach*) | Can interaction point B execute *after* interaction point A in the control flow graph? | Pure execution ordering. No data needs to flow between them. | The line 13 statement is reachable from the line 4 query, so it is in `getReachableSet(line 4)`. | MPP, MSP, LJ, NC | `getReachableSet` (4.2.3) |
| 5 | Loops (*Loop*) | Is this statement inside a loop, and which loops enclose it? | Control-flow structure (repetition) | Line 13 is enclosed by the loops with headers at line 5 (`while`) and line 11 (`for`). | UW, LJ, UQ | `getLoopSet` (4.2.4) |
| 6 | Control dependencies (*Ctrl dep*) | Which `if`/`switch` branch decides whether this statement executes at all? | Guarding conditions | Line 13 is control dependent on lines 5, 8 and 11 being true: {⟨line 5, 1⟩, ⟨line 8, 1⟩, ⟨line 11, 1⟩}. | URR | `getControlDependenceSet` (4.2.5) |
| 7 | Transactions (*Transaction*) | Which database transactions are open at the moment this statement runs? | Nested begin/end tracking | Line 13 is enclosed by the transaction opened at line 10 (`beginTransaction`). | UW | `getTransactionSet` (4.2.6) |

### Items 2, 3 and 4 in plain words

Think of one SQL statement as a box sitting in the middle of the program:

- **(2) Input = what goes into the box.** The question is where the *strings and values used to build the SQL text* originated. For example: was a piece typed by the user, read from the network, or produced by an encryption API? That is what makes Vulnerable-Query (untrusted source), Not-Using-Parameterized-Query (a data value built dynamically) and Readable-Password (was the password value encrypted before it was put into the query?) detectable.
- **(3) Output = what comes out of the box.** The question is what the program later does with the query *result* (the cursor and its columns). That is how Unnecessary-Column-Retrieval (selected but never used), Unnecessary-Row-Retrieval (the result is only used inside an `if`), Unbounded-Query (a loop iterates over the whole result) and Loop-to-Join (the result drives a loop that issues another query) are detected.
- **(4) Reachability = the order of two boxes.** The question is only whether one SQL call site can run after another. No data is involved. MPP, MSP and NC look for *two queries that can run one after the other* and are nearly identical or identical. Without reachability you could compare any two queries in the app, even ones that can never run in the same execution.

### How 2, 3 and 4 interact

In Listing 1, the value `id` read from the first query's result (an *output use* at line 7) becomes the *input* X7 of the line 13 statement. That chain "output of statement A feeds the input of statement B" is exactly what Loop-to-Join looks for, combined with reachability (4) and loops (5). So the categories are separate abstractions, but detectors combine them.

### Items 5 and 6, since they sound similar

Both involve "conditions", but they answer different questions:

- **Loops (5)** answers "can this run repeatedly?" It is needed for UW, LJ and UQ.
- **Control dependence (6)** answers "which branch outcome guards this statement?" It is needed for URR, which asks whether all uses of the retrieved data sit under the same `if` branch.

Note that in the paper's example the loop conditions on lines 5 and 11 also show up in the control dependence set, because a loop condition is also a guard.

### Small inconsistency in the paper

Section 4.2.2 says `getUseSet` is needed by "three SQL antipatterns" but lists four (LJ, UCR, URR, UQ). Table 2 confirms four antipatterns use the *Output use* category.

</details>

**Table 1: Antipatterns and their required abstracted information**

| Antipattern | Detection rules | Application/database relationships |
|-------------|-----------------|-----------------------------------|
| Unbatched-Writes (UW) | Identify the database writes that are performed inside a loop but not inside an open transaction [11, 39]. | (1) The type of the SQL statements (2) The control flow relationship between the program point that issues the SQL statement and the loops (3) The control flow relationship between the program point that issues the SQL statement and the open transactions |
| Not-Merging-Projection-Predicates (MPP) | Examine if two database reads can execute one after another, and the two issued queries are identical except for the projection predicates [2, 40]. | (1) The type of the SQL statements (2) The reachability relationship between the two program points that issue the SQL statements (3) The concrete SQL statements |
| Not-Merging-Selection-Predicates (MSP) | Examine if two database reads can execute one after another, and the two issued queries are identical except for the selection predicates [2, 40]. | (1) The type of the SQL statements (2) The reachability relationship between the two program points that issue the SQL statements (3) The concrete SQL statements |
| Loop-to-Join (LJ) | Check if a database read is performed to retrieve data, a loop then iterates using the result of the read data, and there is another database read issued in the same loop that executes after the previous database read and uses the previous read data [40]. | (1) The type of the SQL statements (2) The data flow of the output of the SQL statements (3) The reachability relationship between the two program points that issue the SQL statements (4) The control flow relationship between the program point that issues the SQL statement and the loops |
| Vulnerable-Query (VQ) | Check if the concatenated input of the SQL statement is derived from a vulnerable input [36]. | (1) The data flow of the input of the SQL statements |
| Not-Using-Parameterized-Query (PQ) | Analyze the parse structure of the SQL statement to identify substrings at the syntactical positions of data values, and determine if the values are generated dynamically [5]. | (1) The data values of the SQL statements (2) The data flow of the input of the SQL statements |
| Not-Caching (NC) | Check if two database reads can execute one after another, and the two issued queries are equivalent [61]. | (1) The type of the SQL statements (2) The reachability relationship between the program points that issue the SQL statements (3) The concrete SQL statements |
| Unnecessary-Column-Retrieval (UCR) | Find the database read, analyze the SQL statement to identify the columns retrieved by the read, and verify that there is no subsequent use of the retrieved columns [61]. | (1) The type of the SQL statements (2) The projection predicates of the SQL statements (3) The data flow of the output of the SQL statements |
| Unnecessary-Row-Retrieval (URR) | Check if any data retrieved from a database read is used in a conditional construct (such as if), and this conditional construct guards the use of the retrieved data [15]. | (1) The type of the SQL statements (2) The data flow of the output of the SQL statements (3) The control dependence relationship between the program points |
| Unbounded-Query (UQ) | Analyze the SQL statement to examine if it is bounded, such as using the LIMIT keyword [61], and check if there is any loop iterating over the output of this unbounded database read [49, 62]. | (1) The concrete SQL statements (2) The data flow of the output of the SQL statements (3) The control flow relationship between the program points where the output is used and the loops |
| Readable-Password (RP) | Analyze the SQL statement to determine the part of the query that is likely to be sensitive, and then check this sensitive data has been encrypted [27]. | (1) The concrete SQL statements (2) The data flow of the input of the SQL statements |

**Table 2: Categorized application/database relationships**

| Ptrn | SQL stmts | Input def | Output use | Reach | Loop | Ctrl dep | Transaction |
|------|-----------|-----------|-----------|-------|------|----------|-------------|
| UW | (1) | | | | (2) | | (3) |
| MPP | (1), (3) | | | (2) | | | |
| MSP | (1), (3) | | | (2) | | | |
| LJ | (1) | | (2) | (3) | (4) | | |
| VQ | | (1) | | | | | |
| PQ | (1) | (2) | | | | | |
| NC | (1), (3) | | | (2) | | | |
| UCR | (1), (2) | | (3) | | | | |
| URR | (1) | | (2) | | | (3) | |
| UQ | (1) | | (2) | | (3) | | |
| RP | (1) | (2) | | | | | |

<!-- TODO: I'm a bit confused, it says there are 7 types of application database relationships, but both in table 1 and table 2 I don't see #5, #6 or #7 mentions at all. Can you explain to me? -->
<details style="color:blue;">

<summary>
In Depth --- Where categories 5, 6 and 7 (Loops, Control dependencies, Transactions) are hiding in Tables 1 and 2
</summary>
<p style="color:red;">
Q: The text lists 7 kinds of application/database relationships, but I cannot find #5, #6 or #7 in Table 1 or Table 2. Where are they?
</p>

**Short answer.** They are there, but never as numbers 5, 6, 7. The numbers in the paper's text (1 to 7) are positions in the list of categories. In Table 2 those categories appear as the **seven column headings**, and the numbers written inside the cells mean something different. This is easy to misread.

### Two different numbering systems

| Numbering | Where | What it counts |
|-----------|-------|----------------|
| (1) to (7) in the sentence "There are seven different kinds..." | Text before Table 1 | The 7 **categories** |
| (1), (2), (3), (4) inside the cells of Table 2 | Table 2 | The **index of an item in that antipattern's own row of Table 1** (column 3). It restarts for every antipattern, and the maximum is 4 (for LJ). |

So a "(2)" in Table 2 is never "category 2". It means "the second item in this antipattern's relationship list in Table 1".

### Mapping the 7 categories to the Table 2 columns

The columns of Table 2 are in the same order as the list in the text:

| Category # in the text | Table 2 column heading |
|------------------------|------------------------|
| 1. SQL statements | SQL stmts |
| 2. Data dependency on input | Input def |
| 3. Data dependency on output | Output use |
| 4. Reachability | Reach |
| 5. Loops | **Loop** |
| 6. Control dependencies | **Ctrl dep** |
| 7. Transactions | **Transaction** |

So category 5 is the `Loop` column, category 6 is the `Ctrl dep` column, and category 7 is the `Transaction` column.

### Where they are filled in Table 2

| Column | Filled cells | Reading |
|--------|--------------|---------|
| Loop (5) | UW has (2), LJ has (4), UQ has (3) | The loop-related item is the 2nd item of UW's list, the 4th of LJ's, the 3rd of UQ's |
| Ctrl dep (6) | URR has (3) | The 3rd item of URR's list |
| Transaction (7) | UW has (3) | The 3rd item of UW's list |

Example of reading the whole UW row: `UW | (1) | | | | (2) | | (3)`. Matching cells to the columns, (1) is under SQL stmts, (2) is under Loop, and (3) is under Transaction. So UW's three Table 1 items are: SQL statement type, relation to loops, relation to open transactions. That is what Table 1 says for UW.

### Where they are in Table 1

Table 1 never uses the words "category 5/6/7". It describes them in prose, and the wording can be misleading:

| Category | How Table 1 phrases it | Antipattern(s) |
|----------|------------------------|----------------|
| 5. Loops | "The control flow relationship between the program point that issues the SQL statement and the loops" | UW (2), LJ (4), UQ (3, worded as the program points where the output is used and the loops) |
| 6. Control dependencies | "The control dependence relationship between the program points" | URR (3) |
| 7. Transactions | "The control flow relationship between the program point that issues the SQL statement and the open transactions" | UW (3) |

Notice that Table 1 uses the phrase "control flow relationship" for both loops and transactions. You can only tell the category apart by the last words ("the loops" vs "the open transactions"). This is part of why they are hard to spot.

### Confirmation from Section 4.2

The later subsections use the same "antipattern-number" shorthand and confirm the mapping:

- 4.2.4 (`getLoopSet`) says it addresses "Unbatched-Writes-2, Loop-to-Join-4, and Unbounded-Query-3", which matches the Loop column.
- 4.2.5 (`getControlDependenceSet`) says it is needed by Unnecessary-Row-Retrieval, which matches the Ctrl dep column.
- 4.2.6 (`getTransactionSet`) is illustrated with the transaction at line 10 of Listing 1 and is used for Unbatched-Writes, which matches the Transaction column.

### Why three categories used by only one or two antipatterns still deserve abstractions

Ctrl dep and Transaction are each needed by a single antipattern (URR and UW). Each still needs its own analysis, such as control dependence analysis for URR and a counter-based nested-transaction analysis for UW. Because the authors wanted to cover *all* known antipatterns, every category that appears gets its own abstraction, even a rare one.

</details>

## 4 DESIGN OF THE ABSTRACTIONS

Even with an appropriate set of application/database relationships identified, local database operations in mobile apps have complex semantics, which makes the design of the corresponding abstractions challenging as well. For example, applications frequently embed the construction of SQL statements in the application logic through the use of various string operations, complex code constructs, and long inter-procedural call chains [38]. To identify the application/database relationships listed in Table 2, we defined abstractions and analyses to allow for the accurate and efficient identification of these abstractions in complex mobile code. In this section, we first explain **Silicas**, our abstraction for representing database interaction points and the possible SQL statements issued at those points, and then explain the set of abstractions and their realizing analyses that enable SAND to detect all of the application/database relationships identified in Table 2.

### 4.1 The Silica Abstraction

The silica abstraction serves as a fundamental unit of SAND. It is a tuple ⟨p, r⟩, consisting of a database interaction point p, and a string model r that represents the possible SQL statements issued at p. For the ease of explanation, given a silica s, we use s.p and s.r to denote the two elements in the tuple. We define S to be the set of all silicas in an Application Under Test (AUT), R to be the set of all models, D to be the set of all database interaction points, and P to be the set of all program statements. In order to identify and analyze the silicas, we define two functions.
<!-- TODO: please explain to me "and a string model r" , so does this mean the sql string query being excuted or potinetally can be executed if the API is the 2nd type of database API with certain methods already for certain queries ? -->
<details style="color:blue;">

<summary>
In Depth --- What the "string model r" in a silica ⟨p, r⟩ is: a symbolic description of every SQL string that can be issued at p
</summary>
<p style="color:red;">
Q: What does "a string model r" mean in the silica tuple ⟨p, r⟩? Is it the SQL query that gets executed, including when the second type of database API (the one with predefined command types) is used?
</p>

**Short answer.** Your reading is essentially right, with two refinements:

1. `r` is **not one string and nothing is executed**. SAND is a static analysis, so it never runs the app. `r` is a symbolic description of *all the SQL strings that could be issued* at the call site `p`.
2. For the second API type, SAND **reconstructs the full SQL statement** from the meaning of the API method plus its arguments, even though the code never contains the complete SQL text.

### The two halves of a silica

| Part | Meaning | Analogy |
|------|---------|---------|
| `p` | **Where**: the database interaction point (the API call site) | The address of a mailbox |
| `r` | **What**: the string model of the SQL that can be issued there | A description of every letter that can be dropped into that mailbox |

### How `r` is built for each API type (Section 2 and 4.1.1)

| API type | Example in Listing 1 | How `r` is built |
|----------|----------------------|------------------|
| Type 1: the whole SQL is passed as a raw string | line 13: `database.execSQL("INSERT INTO reg (id) VALUES (" + id + ")")` | The IR of the argument is used directly as `r`: `+ "INSERT INTO reg (id) VALUES (" (+ X7 ")")` |
| Type 2: the command type is predetermined and the parts are passed as arguments | line 4: `database.query("students", new String[]{"id","name","grade"}, "name = " + userInput, ...)` | SAND combines the meaning of `query()` (it is a SELECT) with the IRs of the individual arguments into one IR: `SELECT id, name, grade FROM students WHERE name = X3` |

The paper notes in Section 2 that type-2 APIs internally glue their parameters into a raw SQL string anyway. SAND simply reproduces that gluing statically.

### Why a *model* and not just a string

- The SQL text is often assembled with string operations, across method boundaries, and differently on different paths. The paper cites that two of the three most used DB APIs take raw strings, and half of those are built dynamically.
- Some parts are unknown at analysis time (user input, values read from the database). They are represented by **placeholders** such as `X3` and `X7`. In the paper's experiment, 44% of the interaction points behind detected instances had at least one placeholder in `r`. Only 13% had the entire SQL hard-coded.
- So `r` is a compact tree (see the IR answer) that can later be expanded into a set of concrete strings with ψ(r).

### Why SAND "normalizes"

Different APIs have different semantics, but after normalization everything downstream (`find`, ψ, the detectors) sees one uniform thing: a string model. A detector never needs to know whether the code used `execSQL`, `query`, `insert`, etc.

### Notation

- `R` is the set of all models.
- `getSQLModel : D → R` maps each database interaction point to its model.

</details>
<!-- TODO: please explain to me "and P to be the set of all program statements" , what do they mean by program statement ? , every type of line of code that can appear in the AUT? -->
<details style="color:blue;">

<summary>
In Depth --- What "the set of all program statements P" means: the individual statements (program points) of the analyzed code
</summary>
<p style="color:red;">
Q: What does the paper mean by "P, the set of all program statements"? Is it every kind of line of code that can appear in the app under test?
</p>

**Short answer.** Yes, roughly. `P` is the set of all individual statements of the app's code, taken at the granularity of SAND's code representation (Jimple, see the Soot answer), and used as **program points**, i.e. locations in the code. It is "every statement kind that can appear" in the Jimple code, not source-code lines.

### What counts as a statement

In Jimple (Soot's intermediate representation), a method body is a list of simple statements, for example:

- assignments (`x = y + 1`)
- method invocations (`cursor.moveToNext()`, `database.execSQL(...)`)
- conditional jumps (`if id < 10 goto ...`), unconditional jumps (`goto`)
- `return`, `throw`, and parameter-binding statements

These statements are also the **nodes of the control flow graph (CFG)**. So `P` is simply "all the nodes that the analyses walk over".

### Why the paper needs P

Every function in Section 4.2 talks about locations in the code, and all of them are elements of `P`:

| Function | Takes | Returns (all elements of P) |
|----------|-------|-----------------------------|
| `getReachableSet(p)` | a program point | the program points reachable from it |
| `getLoopSet(p)` | a program point | the loop-header statements enclosing it |
| `getControlDependenceSet(p)` | a program point | pairs of a branching statement and a branch number |
| `getTransactionSet(p)` | a DB interaction point | the statements that opened the enclosing transactions |
| `getDefSet(s)` | a silica | pairs of a definition statement and a placeholder |
| `getUseSet(s)` | a silica | pairs of a use statement and a column name |

### How P relates to the other sets in 4.1

| Set | Contains |
|-----|----------|
| `P` | all statements (program points) of the AUT |
| `D` | the database interaction points, i.e. the statements that are calls to DB APIs |
| `R` | all string models |
| `S` | all silicas ⟨p, r⟩ |

The paper does not write `D ⊆ P` explicitly, but it uses it that way: `getLoopSet` is declared on `p ∈ P` yet is called with `s.p`, a DB interaction point (Equation 1). So a DB interaction point is just a statement of `P` that happens to invoke a DB API.

### Caveat about line numbers

When the paper says "line 13" or "line 7" of Listing 1, that is a presentation device. One source line can become several Jimple statements. For example, the string concatenation in line 13 compiles into several `StringBuilder` calls plus the `execSQL` invocation. The analysis works on the statement-level program points, and the paper labels them by line number for readability.

</details>


#### 4.1.1 Modeling SQL Statements

SAND models possible SQL statements issued in an AUT through the function `getSQLModel : p ∈ D ↦ r ∈ R`. Given a database interaction point p, SAND normalizes the specific semantics of the database API invoked at p, and constructs a unified string model r that represents the possible SQL statements issued at p.

The normalization is important because of two reasons. First, different types of database APIs can be invoked at the database interaction points and each type has it specific semantics of constructing SQL statements. Second, the process of constructing SQL statements is very complex. In fact, two out of the top three most frequently used database APIs issue raw string-based SQL statements, half of which are constructed dynamically via complex string operations [38]. The SQL statements can be built across method boundaries and may vary over different paths of execution. However, most existing detectors either assume that the SQL statements are static/hard-coded [7, 40, 49, 55, 56], or that there is a one-to-one mapping between the database access API and the concrete SQL statement (i.e., Object-relational Mapping (ORM)) [10, 11, 13, 15, 61]. Some existing detectors develop their own mechanisms to model the string-based SQL statements [4, 5, 24], but suffer from slow performance, low precision, and the lack of ability to handle complex string operations. These drawbacks in string analysis ultimately affect the effectiveness and efficiency of the detectors.

To address the need of normalization, SAND bases the model r on an Intermediate Representation (IR) proposed by a string analysis technique, Violist [33]. The IR is structured as an expression tree with the leaf nodes defining either constants or placeholders for unknown variables. We represent expressions in the tree as `op a1 a2`, where op represents the operator and aᵢ represents the operand. This IR captures data-flow dependencies in loops, context-sensitive call site information, and the string operations applied to the string variable along the various paths leading to the use of a string variable. In Listing 1, the IR of the parameter at line 13 is denoted as `+ "INSERT INTO reg (id) VALUES (" (+ X7 ")")`. The + sign denotes string concatenation. The unique placeholder X7 indicates that the variable that is external to the analysis scope is defined at line 7.
<!-- TODO: I need some explanation about the terms Intermediate Representation and the tool Violist and what is that tool used for in SAND ? -->
<details style="color:blue;">

<summary>
In Depth --- Intermediate Representation (IR), the Violist string analysis, and its role inside SAND
</summary>
<p style="color:red;">
Q: What is an Intermediate Representation, what is Violist, and what is Violist used for in SAND?
</p>

### Intermediate Representation (IR) in general

An IR is a form that a tool uses **internally, between the original input and the final result**. Compilers are the classic example: source code is translated into an IR, optimized or analyzed on that IR, and then turned into machine code. The point of an IR is to be simpler and more uniform than the original, so that analyses are easier to write.

SAND actually uses **two different IRs**. Keeping them apart avoids a lot of confusion:

| IR | What it represents | Produced by | Used for |
|----|--------------------|-------------|----------|
| Jimple | The app's **code** (its statements) | Soot | CFG, call graph, reachability, loops, control dependence, transactions, taint tracking |
| Violist's string IR (an expression tree) | The possible **value of a string variable** | Violist | The string model `r`, ψ(r), placeholders for `getDefSet`, column-name resolution |

The sentence in Section 4.1.1, "SAND bases the model r on an Intermediate Representation (IR) proposed by ... Violist", refers to the **second** one.

### What the Violist IR looks like

An expression tree:

- **leaf nodes** are constants (`"INSERT INTO reg (id) VALUES ("`) or placeholders for unknown values (`X7`)
- **internal nodes** are string operations (`+` is concatenation)

For line 13 of Listing 1, `+ "INSERT INTO reg (id) VALUES (" (+ X7 ")")` is this tree:

```
              +
             / \
 "INSERT INTO reg (id) VALUES ("     +
                                    / \
                                  X7   ")"
```

### What Violist is

Violist is a **static string analysis** for Java and Android, published by the same research group (reference [33]: Li, Lyu, Wan, Halfond, *String Analysis for Java and Android Applications*, FSE 2015). Given a string variable at some program point (here: the argument passed to a DB API), it works backwards and computes **what operations and values produce that string**. From what the SAND paper says about it:

- it captures data flow through loops, context-sensitive call sites, and the string operations applied along the different paths (Section 4.1.1)
- it is a **summary-based** approach designed for high scalability (Section 4.2.1), meaning each method is analyzed once and its summary is reused instead of re-analyzing it at every call
- it supports all the string operations of the Java API (Section 8)
- anything it cannot resolve (values external to the analysis scope) becomes a unique placeholder

For the internals, the paper simply points to [33]. This is worth reading if you want the details for your summary.

### What Violist is used for in SAND

| Where in SAND | How Violist's IR is used |
|---------------|--------------------------|
| `getSQLModel` (4.1.1) | `r` is Violist's IR. SAND extends Violist so that it understands the semantics of the different DB APIs (for example, that `query()` implies SELECT ... FROM ...) |
| ψ(r) (4.1.1) | ψ interprets the Violist expression tree into concrete strings |
| `getDefSet` (4.2.1) | The placeholders in the tree's leaves are the external inputs |
| Column identification in `getUseSet` (4.2.2) | When a column is retrieved by name, Violist's string analysis computes the possible values of the name string |

### Cost

According to Section 6.2, Violist accounts for about 14% of the total run time (about 6 seconds on average), versus about 42% for Soot's bytecode conversion. The authors use this to argue that the "full power" string analysis finds more true positives without a significant runtime cost.

</details>


SAND extends Violist' analysis so that it can model the SQL statements issued by different types of database APIs. More specifically, SAND combines the semantics of various database APIs and constructs the model r accordingly. If an entire SQL statement is passed as a parameter to the API, the IR of the parameter is directly used as the value of r. If different parts of a SQL statement are passed as multiple parameters, SAND combines the semantics of the APIs with the IRs of these parameters, and converts them into a single IR. This single IR is used as the value of r. For instance, the model r at line 4 of Listing 1 is `+ "SELECT" (+ "id, name, grade" + ("FROM" (+ "students" (+ "WHERE" (+ "name = " X3)))))`.

SAND defines functionalities to represent r as a set of concrete finite strings, denoted as ψ(r), that enables further analyses on the concrete SQL statements. At line 13 of Listing 1, ψ(r) = {INSERT INTO reg (id) VALUES (X7)}. To generate ψ(r), SAND interprets the expression tree represented by r. It performs a post-order traversal on the tree and applies the string operations in the internal nodes to their child nodes. The set of finite strings provided in ψ(r) enables all kinds of analyses needed by the SQL antipattern detectors. As shown in Table 1, the detectors of seven SQL antipatterns require analyzing the concrete SQL statements, including their project predicates, selection predicates, data values, keywords, and so on. These detectors can leverage an existing SQL parser [58] to parse the statement and extract the parts that they are interested in. Subsequent analyses, such as string comparison, can be conducted according to the detectors' needs. Note that SAND does not require the concrete strings to be grammatically valid SQL. When the SQL parser fails to recognize the concrete strings, the detectors have the flexibility to perform the proper actions. For example, if a detector only needs to identify whether a SQL statement is a database write, it can simply analyze the string prefix and does not need to rely on a parser.
<!-- TODO: explain to me about the ψ(r) function. So basically, this is where we actually plug in the parameters, we walk the tree of operation and operands to travers the IR to an actual real string , supposiablly, representing an sql query ?, is this finite hardcoded string, or does the function still returns a set of posable strings, but usually it would just be a possible set of sql query strings that basically just differ in the different choices and options for things like the table names or column names ?-->
<details style="color:blue;">

<summary>
In Depth --- ψ(r): unfolding the expression tree into a set of concrete SQL strings (with placeholders still in place)
</summary>
<p style="color:red;">
Q: What does ψ(r) do? Does it walk the IR tree and produce real SQL strings, and is the result one hard-coded string or a set of possible strings?
</p>

**Short answer.** Your picture is mostly right, with two refinements:

1. The result is a **set** of strings, not necessarily one. ψ(r) is "a set of concrete finite strings".
2. SAND does not plug in real runtime values (it cannot know them). **Unknown parts stay as placeholders** (like `X7`) inside the resulting strings. So the strings are concrete in structure and operations, but not necessarily fully known in every value.

It is also not "hard-coded": the strings are *computed* by evaluating the string operations of the tree.

### How ψ works: post-order traversal

The paper says SAND performs a post-order traversal of the tree and applies the string operation at each internal node to the results of its children. Post-order means "children first, then the parent".

Worked example for line 13 of Listing 1, with `r = + "INSERT INTO reg (id) VALUES (" (+ X7 ")")`:

| Step | Node | Result |
|------|------|--------|
| 1 | leaves | `"INSERT INTO reg (id) VALUES ("`, `X7`, `")"` |
| 2 | inner `+` node (children `X7` and `")"`) | `X7)` |
| 3 | root `+` node (children: the constant prefix and the result of step 2) | `INSERT INTO reg (id) VALUES (X7)` |

So ψ(r) = { `INSERT INTO reg (id) VALUES (X7)` }, exactly as the paper states. By the same process, the model at line 4 unfolds to `SELECT id, name, grade FROM students WHERE name = X3`. The paper shows `r` for line 4 but not ψ(r) explicitly, so this one is my application of the same procedure.

### Why it is a set

Static analysis cannot know which path will run, so it merges the possibilities. For example (an illustration of mine, not from the paper):

- code does `String t = cond ? "students" : "teachers";` and then `"SELECT * FROM " + t`
- ψ(r) = { `SELECT * FROM students`, `SELECT * FROM teachers` }

This matches Section 6.1.3. There the authors say their string analysis treats all branches of a conditional as feasible, which causes a few false positives for Not-Caching and Not-Merging-Selection-Predicates.

The paper says the strings are "finite". How string building in loops is kept finite is part of Violist's design ([33]) and is not explained in the SAND paper.

### Two kinds of "variation": do not mix them up

| Kind | Example | Representation |
|------|---------|----------------|
| **Alternatives** (a finite choice between known values) | table name is either `students` or `teachers` | Several strings in the set ψ(r) |
| **Unknowns** (value cannot be determined statically) | user input, a value read from the cursor | One placeholder token (`X3`, `X7`) inside the string |

So your last guess ("differ in the choices for table or column names") is correct for the first kind only.

### r versus ψ(r)

| | `r` | ψ(r) |
|---|-----|------|
| Form | A compact expression tree (operations, constants, placeholders) | A set of flat strings |
| Good for | Following data flow, finding placeholders (`getDefSet`) | Regex matching (`find`), SQL parsing, string comparison |

### What the detectors do with ψ(r)

- Seven antipatterns need the concrete SQL (Table 1). They parse the strings with the existing SQL parser JSqlParser [58] to pull out projection predicates, selection predicates, data values and keywords.
- MPP, MSP and NC compare the strings of two silicas (Equations 2, 6). UQ checks whether the query is bounded, for example by a `LIMIT`. RP looks for `password =`.
- This is why the equations say "there exists q ∈ ψ(s.r)": the set may contain several candidate strings.
- The strings do **not** have to be valid SQL. If the parser fails, a detector can fall back to simple checks (for example, the string prefix to tell whether it is a write).

</details>

Although there could exist scenarios where parts of a SQL statement are derived from external inputs, whose values cannot be determined by SAND, they did not prevent the detectors built on top of SAND from precisely identifying the various SQL antipatterns. The first reason is that the unknown parts, marked by unique placeholders, are typically at the syntactical positions of table names, data values, etc and they do not affect the structure of the SQL statement. The parts of the SQL statement that were embedded in the code and were captured by SAND's static string analysis were sufficient for the detectors to carry out the necessary analyses on the SQL statements. In our experiment, we found that among 13,418 different database interaction points associated with the detected instances, 44% of them had at least one placeholder embedded in their corresponding r model. In our inspection of results, these placeholders did not affect the detection accuracy. The second reason is that even if the detector of certain antipatterns, such as Unnecessary-Column-Retrieval, needs to analyze the table names or column names, whose values can be derived from external sources, the placeholder mechanism allows the detectors to handle the situation accordingly. For example, a detector can treat an unknown column, marked by a placeholder, to be potentially any column. This allowed the detector to work precisely.

#### 4.1.2 Identifying Silicas of Interest

We define a function, `find : regex ↦ {s | s ∈ S}`, to identify silicas of interest via regular expressions (regexes). Given a regex, this function returns a set of silicas whose SQL statements match the given regex. Regexes are sufficient for the detectors to identify an initial set of silicas of interest. Although SQL is more expressive than a regular language, the detectors do not need to use regexes to express all possible SQL statements' forms. Instead, the detectors only need to identify certain patterns of SQL statements and all these patterns can be recognized by regexes. We were able to determined this by analyzing the detection rules in Table 1. For example, the detector of Unbatched-Writes focuses on database writes, which can be recognized by the regex `"(insert|update|delete).*"`. The detectors of Unbounded-Query and Readable-Password target SQL statements that contain certain keywords. These SQL statements can be recognized by the regex `".*keyword.*"`. The detector of Vulnerable-Query needs to identify all SQL statements, which can be recognized by the regex `".*"`. The rest of the detectors focus on database reads and they can use the regex `"select.*"`.

To realize this function, SAND identified and analyzed each database interaction point p where p ∈ D. If ∃q ∈ ψ(getSQLModel(p)) (q matches regex), a silica tuple ⟨p, getSQLModel(p)⟩ will be added to the return set.
<!-- TODO: so I have 2 questions regarding this find function. First, will it also find the API use case of , let's say line 4 in listing 1, where we are basically doing select but without the use of the actual word select, I mean in terms of regex, how does it take these cases to find DB interaction points that are not the simple use case of exciting an actual sql string ?. My second question, is, I need some more explanation about, how they actually build this function in practice, is there like a reverse mechanism, of first, actually, going trough all the places in the source code where DB API is used and check it against what regex will need to return this ? , I'm not sure I understand. -->
<details style="color:blue;">

<summary>
In Depth --- How `find` works: the regex is applied to SAND's normalized SQL model, after all DB API call sites have been located
</summary>
<p style="color:red;">
Q: (1) Does `find` also catch API calls like `database.query(...)` at line 4 of Listing 1, where the word SELECT never appears in the code? (2) How is `find` built in practice: does SAND first go through all DB API call sites and then check each against the regex?
</p>

**Short answer.** Yes to both, and the second answer explains the first. Your guess about the mechanism is correct: the regex is a **filter applied afterwards**, not the way DB API calls are discovered.

### The mechanism (end of Section 4.1.2)

For each database interaction point `p` in `D`:

1. **Locate the DB API call sites.** SAND scans the app's code (Jimple) for invocations of DB APIs such as `SQLiteDatabase` methods. This is based on the API signatures and has nothing to do with the regex.
2. **Build the model.** Compute `r = getSQLModel(p)`. This is where the "normalization" from 4.1.1 happens.
3. **Unfold it.** Compute the set of strings ψ(r).
4. **Filter.** If at least one string `q` in ψ(r) matches the regex, add the silica ⟨p, r⟩ to the result set.

So `find(regex)` returns "all silicas whose SQL can match this pattern".

### Question 1: line 4 has no word SELECT in the code

The regex is not run on your source code. It is run on the SQL string that SAND **constructed**. At line 4, the type-2 API `query(...)` implies a SELECT, so `getSQLModel` builds `SELECT id, name, grade FROM students WHERE name = X3`. That string starts with SELECT and therefore matches the `select.*` pattern.

The same applies to other structured APIs. For example, `SQLiteDatabase.insert/update/delete` imply INSERT/UPDATE/DELETE and so match the write pattern used by Unbatched-Writes. Section 6.1.3 also notes that for Android SQLite, the API signature alone is usually enough to tell whether something is a write.

One detail the paper does not state: its regexes are written in lowercase while the model strings are uppercase (`SELECT`), so the matching is presumably case-insensitive.

### The regexes used by the detectors (Section 5 equations)

- Unbatched-Writes (Equation 1): `^(insert|update|delete).*`
- MPP, MSP, LJ, NC, UCR, URR, UQ (Equations 2, 3, 6, 7, 8, 9): `^select.*`
- Vulnerable-Query and Not-Using-Parameterized-Query (Equations 4, 5): `.*` (every statement, because any statement can contain tainted input)
- Readable-Password (Equation 10): `.*password = .*`

### Why regexes are enough

SQL is more expressive than a regular language, but the detectors only need a **coarse first filter** (statement kind or a keyword). The authors checked this against Table 1. The fine-grained work (predicates, data values, columns) is done afterwards on ψ(r) with an SQL parser.

### One more place where `find` is used

In Section 4.2.2, to map a column index to a column name for `SELECT *` queries, SAND uses `find` to locate the `CREATE TABLE` statement of the selected table in the app code.

### A caveat (my inference, not stated in the paper)

If a statement were entirely unknown, so that ψ(r) is just a bare placeholder, it could only match a pattern like `.*`. That would mean it is only visible to detectors such as VQ and PQ.

</details>


**Listing 1: Example program**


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


### 4.2 Other Abstractions

SAND provides an additional set of functions to identify the application/database relationships categorized in Section 4.2. These functions are expressive enough to specify all the required detection rules on the corresponding types of application/database relationships, and they help the detectors built on top of SAND effectively and efficiently analyze the database access code. For the ease of explanation, we illustrate the realization of the functions in the context of an intra-procedural analysis. In Section 4.4, we discuss how the analyses conducted by the functions work inter-procedurally and in the presence of activity lifecycle methods.

#### 4.2.1 Modeling External Inputs Used to Construct the SQL Statement

The sources of data used to construct a SQL statement are computed through the function `getDefSet : s ∈ S ↦ {⟨f, placeholder⟩ | f ∈ P, placeholder ∈ Σ*}`. It takes as an argument a silica s, and returns a set of tuples, each of the form ⟨f, placeholder⟩. The label placeholder represents an external input to the AUT that is concatenated to a SQL statement, and the program point f indicates one of the possible definition points of this input. For example, given the silica s at line 13 of Listing 1, getDefSet(s) = {⟨line7, X7⟩}, indicating that an external input, labeled as X7, is defined at the program point at line 7. The label placeholder is used to associate the external input with its position in a SQL statement. For instance, ψ(s.r) = {"INSERT INTO reg (id) VALUES (X7)"} and X7 is at the syntactical position of data values. This function enables a range of detection rules that reason about the input of a SQL statement. It is essential for the detection of three SQL antipatterns (Vulnerable-Query-1, Not-Using-Parameterized-Query-2, and Readable-Password-2).
<!-- TODO: not sure I understand this function, I understand what it suppose to return, I understand for instance line 7 which is the line of code in which the parameter, being plugged in is supplied from but I'm not sure I understand X7, is the number 7 in the X7 just a coincidence to co align with the line number of the code?, is the number 7 actually is derived from the tree of the IR, meaning the position, from left to right of nodes / leafs / elements in the tree representing the potioenital sql statements ? -->
<details style="color:blue;">

<summary>
In Depth --- What the placeholder name X7 encodes (the definition point, not a tree position) and how getDefSet uses it
</summary>
<p style="color:red;">
Q: Is the 7 in X7 a coincidence with line 7, or is it derived from the position of the leaf in the IR tree? How does getDefSet work?
</p>

**Short answer.** It is not a coincidence and it is not the leaf's position in the tree. The number encodes the **definition point** of the unknown value. The paper says: "The unique placeholder X7 indicates that the variable that is external to the analysis scope is defined at line 7", and "the position information about where the variables are defined is also incorporated in the placeholder."

### Evidence from the paper's own examples

| Placeholder | Where it appears | Where the variable is defined |
|-------------|------------------|-------------------------------|
| `X3` | in the model of the line 4 query (`name = X3`) | `userInput` is defined at line 3 |
| `X7` | in the model of the line 13 statement | `id` is defined at line 7 (`int id = cursor.getInt(0)`) |

If the number were the leaf's left-to-right position, `X7` (the second leaf of three in the line 13 tree) would be named something like `X2`.

In the real tool, the placeholder is a unique label tied to a definition *statement* in the Jimple code. The paper uses line numbers of Listing 1 as a readable stand-in.

### What "external to the analysis scope" means

Violist can resolve constants and string operations. It cannot resolve values that come from outside the analysis: user input (`text.getText()`), values read from the DB cursor (`cursor.getInt(0)`), network data, files, and so on. Each such value becomes a leaf placeholder.

### How getDefSet works, step by step

For a silica `s`, `getDefSet(s)` returns a set of pairs ⟨f, placeholder⟩:

1. Traverse the tree `r` and collect the placeholders in the leaves.
2. For each placeholder `h`, find the program point `f` where that value is defined. This is trivial because the definition point is encoded in the placeholder.
3. Add ⟨f, h⟩ to the result.

For line 13 of Listing 1: `getDefSet(s) = {⟨line 7, X7⟩}`.

The function itself is cheap because the heavy lifting (data flow through methods, loops and string operations) was already done by the string analysis when `r` was built. That is why the paper stresses that its approach is scalable, compared to symbolic execution approaches [4, 5].

### What the detectors do with the pairs

| Antipattern | What it checks about ⟨f, x⟩ |
|-------------|------------------------------|
| Vulnerable-Query (Eq. 4) | Does the statement `f` call a tainted (untrusted-source) API, such as one in the SuSi list [53]? |
| Not-Using-Parameterized-Query (Eq. 5) | Is the placeholder `x` at the syntactic position of a **data value** in the parsed SQL? |
| Readable-Password (Eq. 10) | Is `x` right after `password =`, and does `f` call an encryption API? |

A natural illustration (by the same naming scheme, so my reading and not an example in the paper): for the line 4 query, `getDefSet` would give ⟨line 3, X3⟩, where line 3 is `text.getText()`. That is a user-input source (a Vulnerable-Query candidate), and `X3` sits where a data value belongs (a Not-Using-Parameterized-Query candidate).

### Side note on the example

The `id` read at line 7 is itself output data of the first query. So in the category language of Table 2, it is an "output use" of the first silica and an "input def" of the second one.

</details>

Realizing this function requires SAND reasoning about the data flow of the variables that contribute to the construction of SQL statement. These inputs can follow different program paths across method boundaries and become parts of a SQL statements via complex string operations. Although there exist analyses that tried to identify syntactical positions of inputs in a SQL statement via symbolic execution [4, 5], the analyses could be inefficient and not scalable. To tackle the challenge, SAND utilizes its underlying full-power string analysis, which is a summary-based approach that is designed for high scalability. As described in Section 4.1, the string model r in the silica tuple ⟨p, r⟩ is an expression tree and it captures the data flow of variables. Every variable that is external to the analysis scope is represented by a unique placeholder in r. The position information about where the variables are defined is also incorporated in the placeholder. For instance, given the model r at line 13 of Listing 1, which is `+ "INSERT INTO reg (id) VALUES (" (+ X7 ")")`, the placeholder is X7 and the definition point is the program point at line 7. To implement the getDefSet function, SAND traverses the nodes in r and looks for the placeholders in the leaf nodes. For each identified placeholder h, SAND locates the program point f that corresponds to the definition point of this placeholder, and adds a tuple ⟨f, h⟩ to the return set of this function.

#### 4.2.2 Modeling Usage of Outputs Returned by the SQL Statement

The data flow of the output of a SQL statement is computed through the function `getUseSet : s ∈ S ↦ {⟨u, column⟩ | u ∈ P, column ∈ Σ*}`. This function takes as an argument a silica s, and returns a set of tuples, each of the form ⟨u, column⟩. The program point u indicates where the output data is used. The string label column associates u with the concrete column/expression of the output data. It represents one of the columns/expressions that are selected by the SQL query issued at s.p, and are used at the program point u. For instance, in Listing 1, given the silica at line 4, one of the return tuples is ⟨line8, id⟩. The tuple means that the id column is used at line 8. This function allows the detectors to reason about the output of a SQL statement, including where the output is used, how the output is used, and which columns are used. It lays the foundation for the detection of three SQL antipatterns, Loop-to-Join-2, Unnecessary-Column-Retrieval-3, Unnecessary-Row-Retrieval-2, and Unbounded-Query-2.

There are two challenges regarding the realization of this function. First, the output data of a query is stored in a complex object, the cursor. Identifying the use of data not only requires tracking this cursor object, but also requires tracing any column data that is retrieved from it. Second, the cursor APIs provide flexible ways (i.e., via the column index or column name), to retrieve a desired column from the cursor object, making it challenging for SAND to associate the use of data with the columns statically. If the column index is used, the mapping from the index to the name can depend on the query and the corresponding table, because of the "SELECT *" syntax in SQL. If the column name is used, identifying its value is also challenging as the name is a string parameter whose value can be constructed inter-procedurally via string operations. Although there exist techniques that tried to identify the retrieved columns, they did not address the aforementioned challenges. The existing techniques either fail to do it statically [12], or do not handle the mappings from the column index to the column name [14, 61].

To address the first challenge, SAND develops a static taint analysis to track the information flow with respect to the cursor object [3]. SAND treats the cursor object returned by the database read as a taint source. During the taint propagation, if a column is retrieved, SAND performs a column identification analysis, which will be explained in the next paragraph, and annotates the tainted variable with the column name. For example, the variable id is tainted by the cursor object at line 7 of Listing 1. SAND annotates the variable id with the column name id. If the program point simply uses the cursor object but not any specific column data, such as line 5 in Listing 1, the annotation is null.

SAND's column identification analysis addresses the second challenge. Given a silica s, and a program point u where a column retrieval API is invoked (e.g., line 7 of Listing 1), the analysis returns a set of strings that represent the possible columns retrieved at u. Depending on whether a column name or a column index is used as the parameter of the column retrieval API, SAND carries out two different approaches. If a column name is used, SAND leverages a string analysis [33] to identify the possible values of the name, and uses them directly as the output of this column identification analysis. If a column index is used, after identifying its values, SAND maps the index to the name as explained below.

The mapping from the column index to the column name is determined by the query issued at the program point of the given silica s. As there are two ways to select columns in SQL, SAND handles the mapping accordingly. If the query explicitly selects columns, the mapping can be done by analyzing the query itself. More specifically, SAND parses the SQL statement, extracts the selected columns in order, and matches the index value to the corresponding column. For instance, given a query "SELECT id, name, grade FROM students" and an index zero, the index zero maps to the column id. If the query implicitly selects columns, the mapping requires analyzing not only the query, but also the table structure. To do that, SAND first parses the SQL statement and identifies the selected table. It then searches for the corresponding table creation statement by leveraging the find function. Next, SAND obtains the column order by parsing the table creation statement. Lastly, SAND matches the index value to the column. Using an illustrative example, the column index zero maps to the column id if the query is "SELECT * FROM students" and the table creation statement is "CREATE TABLE students (id INT, name TEXT, grade TEXT)". SAND currently assumes that table creation is done in the shipped app code. However, if an app comes with pre-created database tables, SAND does not analyze those tables yet and would make use a placeholder for the column name, as explained in the next paragraph. As a part of the future work, SAND can look into the pre-created tables stored in the assets of an app.
<!-- TODO: for the function getUseSet, described in from the neighing of section 4.2.2, I generally understands this function but would like some more simplified explanation about how it is actually realised and creates the mapping it needs for both DB API use cases. Especially I need some explanations about the terms taint and annotates and how do they releate and used in the function realisition  -->
<details style="color:blue;">

<summary>
In Depth --- How getUseSet is realized: tracking the cursor with taint, annotating columns, and mapping index/name to column names
</summary>
<p style="color:red;">
Q: How is getUseSet actually implemented, in simple terms? What do "taint" and "annotate" mean, how do they relate, and how is the column mapping created for the different ways of reading and selecting columns?
</p>

### The goal in one sentence

For a query silica `s`, `getUseSet(s)` answers: **"Which columns of this query's result does the program use, and where?"** The answer is a set of pairs ⟨u, column⟩ (a use location and a column name).

### Why it is hard (the two challenges in the paper)

1. The result lives inside a **Cursor object**, so SAND has to follow the cursor and everything derived from it.
2. Columns are read **by index** (`getInt(0)`) or **by name**, so SAND has to figure out which column each read refers to.

### The two key terms

| Term | Plain meaning | In SAND |
|------|---------------|---------|
| **Taint** | A label saying "this value comes from the result of query `s`". The idea comes from security analysis, where data from a *source* is tracked until it reaches a *sink*. | The cursor returned by the query is the **taint source**. SAND follows the taint through assignments, method calls and returns (the paper uses the approach of FlowDroid [3]). |
| **Annotation** | Extra information attached to a tainted variable | The **column name** the variable holds. A variable that only holds the cursor has annotation `null`. |

How they relate: **taint says *which query* the data came from, and the annotation says *which column of it*.** A tuple ⟨u, column⟩ in the result is exactly "a use of a tainted variable at `u`, together with its annotation".

### Walkthrough on Listing 1 (line numbers as in the paper)

| Line | Code | What SAND does |
|------|------|----------------|
| 4 | `cursor = database.query(...)` | `cursor` becomes a **tainted** variable (the source) |
| 5 | `cursor.moveToNext()` | Uses the cursor but no column, so the annotation is `null` |
| 7 | `int id = cursor.getInt(0)` | A column is retrieved. SAND runs the **column identification** analysis (below), gets `id`, and marks the variable `id` as tainted and **annotated** with `id` |
| 8 | `if (id < 10)` | A use of the tainted `id`, so the tuple ⟨line 8, id⟩ is recorded (the paper's own example) |
| 13 | `... VALUES (" + id + ")` | Another use of `id`, which would presumably be recorded as well. The paper only says "one of the return tuples" is ⟨line 8, id⟩ |

Result: the used columns are only `id`. The query selected `name` and `grade` too, which is what Unnecessary-Column-Retrieval looks for.

### Column identification: how the mapping is created

The question is "which column does this retrieval call refer to?". The cases:

| How the code names the column | How the SQL selects columns | What SAND does | Example |
|-------------------------------|-----------------------------|----------------|---------|
| By **index** | **Explicit** list | Parse the SQL, extract the selected columns in order, pick the one at that index | `getInt(0)` with `SELECT id, name, grade FROM students` gives `id` |
| By **index** | **`SELECT *`** | Parse the SQL to get the table, use `find` to locate that table's `CREATE TABLE` statement, parse the column order, pick by index | `SELECT * FROM students` plus `CREATE TABLE students (id INT, name TEXT, grade TEXT)`: index 0 is `id` |
| By **name** (a string) | either | Use the string analysis (Violist) to compute the possible values of the name string and use them directly | A typical Android pattern is `cursor.getColumnIndex("name")` (my example, not from the paper) |
| Cannot be resolved | | Annotate with the unknown-column placeholder **ω** (see the ω answer) | A table that was pre-created outside the app code, or a name from an external source |

I read "both use cases" in your question as these two dimensions: reading by index vs by name, and selecting explicitly vs with `*`. The table covers all combinations.

### Why the mapping is needed

An index like `0` is meaningless for comparison. Detectors such as Unnecessary-Column-Retrieval compare the **names** of the selected columns against the names of the used columns, so every retrieval must be translated into a column name.

### Realization summary

Static taint analysis on the cursor, plus column identification (a string analysis, an SQL parser, and `find` for `CREATE TABLE`). The results per method are also cached (Section 4.3: the used columns and their use points are cached, keyed by the values of the tainted method parameters).

</details>

SAND annotates the tainted variable with a placeholder ω as the column name, when a column is selected but its name is unknown. Introducing the placeholder ω is necessary because of two reasons. First, the parameter of the column retrieval API can be derived from an external source. Second, the table creation statement is not in the app code, but identifying the column name requires analyzing the table. In those two cases, the column identification analysis is not able to determine the column name from code statically. The placeholder ω allows the detectors built on top of the abstraction to handle the unknown column based on their needs. For example, they can safely assume that all the columns are selected because this unknown column can potentially be any column.
<!-- TODO: I need some more simple explanation about this ω  -->
<details style="color:blue;">

<summary>
In Depth --- The placeholder ω: "a column was used but I cannot tell which one", and why it makes detectors conservative
</summary>
<p style="color:red;">
Q: What exactly is ω, in simple terms, and how is it used?
</p>

**Simple version.** ω is a **wildcard** meaning: *"The program definitely reads some column here, but SAND cannot determine its name."* Think of it as a sticky note with a question mark on a tainted variable.

### When SAND has to use ω (the two reasons in the paper)

1. The argument that names the column comes from an **external source**, so the string analysis cannot resolve it.
2. The query is `SELECT *` but the **table's creation statement is not in the app code** (for example the app ships with a pre-created database in its assets), so SAND cannot map an index to a name.

### A concrete scenario

An app ships a prebuilt database file and runs `SELECT * FROM users`. The code then calls `cursor.getString(2)`. SAND knows column index 2 is read, but without the `CREATE TABLE` statement it cannot say whether that is `email`, `phone`, or something else. So the variable is annotated with ω.

### How detectors treat ω: "assume it could be anything"

The paper says a detector can safely assume ω could be **any** column, including all of them. The clearest use is Unnecessary-Column-Retrieval (Equation 7):

- it reports a query if some selected column is not in the used-column set
- **and** no used column is ω (the condition `∄o ∈ O (o = ω)`)

If ω is present, SAND cannot claim that any column is unused, because the unknown column might be exactly the one it was about to flag. So the detector stays silent. This avoids false positives, which is part of why the paper reports 99.4% to 100% precision. The trade-off is that it may miss some true cases. The paper cannot measure recall, as it says in Section 6.1.1.

### ω versus the X placeholders: two different unknowns

| | X-style placeholders (X3, X7) | ω |
|---|-------------------------------|---|
| Lives in | The SQL string model `r` | The tuples returned by `getUseSet` |
| Stands for | An unknown **value** spliced into the SQL text (the *input* side) | An unknown **column name** read from the result (the *output* side) |
| Carries | The definition point of the value | Nothing, it is a single reserved symbol |
| Used by | `getDefSet`, VQ, PQ, RP | `getUseSet`, mainly UCR |

### Future work mentioned

The paper says SAND could later analyze pre-created tables stored in an app's assets, which would remove the second reason for ω.

</details>


#### 4.2.3 Modeling Reachability Relationships between SQL Statements

The reachability relationship is computed through the function `getReachableSet : p ∈ P ↦ {g | g ∈ P}`. Given a program point p, the function returns a set of program points, {g | g ∈ P}, that are reachable from p in the Control Flow Graph (CFG). It satisfies the need of determining whether one database interaction point can execute after another, which is required by the detection of four SQL antipatterns (i.e., Not-Merging-Projection-Predicates-2, Not-Merging-Selection-Predicates-2, Loop-to-Join-3, and Not-Caching-2). To realize this function, SAND conducts a reachability analysis [1]. The analysis iteratively propagates the nodes in the CFG to their successors and converges when no more nodes can propagate to a new node. The nodes that the given program point can propagate to are returned by getReachableSet.
<!-- TODO: Can I safely assume the CFG and the flow analysis are basically just already existing tools in the industry to see if one program point can reach another ? , I guess, as explained it tries the different branches and control flow to see if it can reach it?, and I guess it stops in boundary like a function body?, meaning if we reached the end of the function, the analysis stops ? , and if the are inner calls to inner functions I guess it the analysis tries to see if by excepting them it will reach the other point ? , am I getting this right ?  -->
<details style="color:blue;">

<summary>
In Depth --- CFG and reachability are standard compiler techniques: how getReachableSet treats branches, method boundaries and calls
</summary>
<p style="color:red;">
Q: Are the CFG and the reachability analysis standard existing techniques? Does the analysis try the different branches, stop at the end of a function body, and step into called functions?
</p>

**Short answer.** Yes, you can safely assume they are standard. A **control flow graph (CFG)** and **graph reachability** are textbook compiler concepts (the paper cites Aho et al., *Compilers: Principles, Techniques, and Tools* [1]). Soot builds the CFGs, and SAND applies the standard reachability computation to them. The paper's contribution is using it to answer database-specific questions. Your three guesses are right in spirit, with some refinements below.

### The two ingredients

- **CFG**: a graph where each node is a statement (or a block of statements) and each edge means "execution can go from here to there next". An `if` node has two outgoing edges. A loop has an edge going back to its header.
- **Reachability analysis**: start at `p` and repeatedly add the successors of every node found, until nothing new can be added. The paper describes this as "propagates the nodes in the CFG to their successors and converges when no more nodes can propagate to a new node" (a fixed-point computation). All nodes found are returned by `getReachableSet(p)`.

### Your questions one by one

| Your guess | Verdict | Refinement |
|------------|---------|------------|
| "It tries the different branches" | Right | It does not run the code or evaluate conditions. It follows **all** outgoing edges of every branch. The result means "can possibly run after", an over-approximation. Some listed paths may be impossible at runtime, and the analysis cannot tell. |
| "It stops at a function boundary" | Right for a single CFG | A method's CFG ends at its return. Section 4.2 is explained intra-procedurally (within one method) just for simplicity, as it says at the start of 4.2. |
| "If there are inner calls, it steps into them" | Right | Section 4.3: SAND uses a **Cloned Call Graph** so that calls are followed into the callee (a separate copy per calling context) and back. The paper says this makes the analyses work "the same as if applied to an intra-procedural CFG". |

### Example on Listing 1

- From the query at line 4, everything after it, including the `execSQL` at line 13, is reachable.
- From line 13, the loop back-edges make lines 5 to 13 reachable again, but the line 4 query is not (it is before the loop).

### Role in the big picture

Four antipatterns need to know whether "two reads can execute one after another": Not-Merging-Projection-Predicates, Not-Merging-Selection-Predicates, Loop-to-Join and Not-Caching. Their detectors test `s2.p ∈ getReachableSet(s1.p)` (Equations 2, 3, 6). Without it, you would compare every pair of queries in the app, including pairs that can never run in the same execution flow, which would create many false positives.

### Limits to keep in mind

- "Reachable" means *can*, not *will*.
- SAND treats each lifecycle or event callback as an independent entry point (Section 4.3 and 6.1.3), so reachability does not cross from one callback into another.

</details>


#### 4.2.4 Modeling Control Flow Relationships between SQL Statements and Loops

The control flow relationship with respect to loops is computed through the function `getLoopSet : p ∈ P ↦ {l | l ∈ P}`. It takes as an argument a program point p, and returns a set of program points, {l | l ∈ P}, which consists of the headers of the loops that enclose p. In Listing 1, the loops that contain the program point at line 13 have their headers at line 5 and line 11, respectively. This function addresses the need for expressing the detection rules of three SQL antipatterns (i.e., Unbatched-Writes-2, Loop-to-Join-4, and Unbounded-Query-3). To accurately identify nesting relationships between loops and the nodes that each loop contains, SAND employs a region-based analysis when realizing this function [1]. This analysis builds a Region Tree (RT) for each method by analyzing the dominators in a CFG. Each node in the RT represents a loop body and the nesting relationships between loops are modeled by the parent-child relationships in the RT.
<!-- TODO: am I right saying that the RT is basically an existing approach, not really heavily related to the sql anti patterns of this paper but rather just to describe loops ? , please provide a short explanation on this RT approach and how it relates to the function describes in section 4.2.4  -->
<details style="color:blue;">

<summary>
In Depth --- Region Trees (RT): a classical compiler technique for recovering loop nesting, and how getLoopSet uses it
</summary>
<p style="color:red;">
Q: Is the Region Tree (RT) an existing, non-SQL-specific technique used just to describe loops? What is it, and how does it relate to getLoopSet?
</p>

**Short answer.** Yes. Region-based analysis is a classical compiler technique (the paper cites Aho et al. [1]) and has nothing SQL-specific in it. SAND borrows it to compute which loops enclose a given program point. The database-specific part is only how the detectors use the answer.

### Why it is needed at all

SAND analyzes compiled code (Jimple), where there are no `for` or `while` keywords. A loop is just conditional jumps and `goto`s. So loops have to be **recovered from the shape of the CFG**.

### The idea in four concepts

| Concept | Meaning |
|---------|---------|
| Dominator | Node A dominates node B if every path from the method entry to B passes through A |
| Back edge | An edge from B to A where A dominates B, which signals a loop |
| Loop header and body | A is the header. The body is all nodes that can reach B without leaving through A |
| Region Tree | Loops become regions, and regions are nested: an inner loop is the child of the loop that contains it. The root is the whole method |

The paper says the RT is built "for each method by analyzing the dominators in a CFG", with each RT node representing a loop body and parent-child links representing nesting.

### How getLoopSet uses it (Section 4.2.4)

`getLoopSet(p)` finds the innermost region containing `p` and walks up to the root, collecting each loop's header.

For Listing 1:

- the `while` loop (header at line 5) contains the `if`, the `beginTransaction` call and the `for` loop
- the `for` loop (header at line 11) is nested inside it and contains line 13

```
method (root)
 └─ region: while, header line 5
     └─ region: for, header line 11   (contains line 13)
```

Walking up from line 13 gives `{line 11, line 5}`, which is what the paper says.

### Why a tree

- Nesting is naturally parent-child, so "all enclosing loops" is a simple walk up.
- It is built **once per method** and cached. Section 4.3 gives this very example: if `getLoopSet` is called on two points in the same method, the RT is built once and reused.

### Where the result is used

| Antipattern | Use of getLoopSet |
|-------------|-------------------|
| Unbatched-Writes (Eq. 1) | The write must be in some loop: `getLoopSet(s.p) ≠ ∅` |
| Loop-to-Join (Eq. 3) | The second query must be in a loop that iterates over the result of the first |
| Unbounded-Query (Eq. 9) | A loop must iterate over the unbounded query's result: `u1 ∈ getLoopSet(u2)` |

</details>


#### 4.2.5 Modeling Control Flow Relationships between SQL Statements and Conditional Statements

The control flow relationship with respect to conditional statements is computed through the function `getControlDependenceSet : p ∈ P ↦ {⟨c, i⟩ | c ∈ P, i ∈ Z}`. Given a program point p, this function returns a set of tuples, each of the form ⟨c, i⟩. The program point c, along with the integer i, represent which branch of an if/switch statement p is transitively control dependent on. For example, in Listing 1, line 13 is transitively control dependent on three conditional statements line 5, 8, and 11 when they evaluate to true. The return set is therefore {⟨line5, 1⟩, ⟨line8, 1⟩, ⟨line11, 1⟩}, where the true branch is represented by the value 1. This function is needed by the detection of Unnecessary-Row-Retrieval. The detector can apply this function to the program points where the read data is retrieved and used. If there is a tuple that exists in all the return sets, it means that the given program points are guarded by the same branch of a conditional statement. To realize this function, SAND employs a control dependence analysis [16], which identifies the nodes in the CFG that the given program point is control dependent on.
<!-- TODO: explain to me what is the meaning of the return set with respect to the program point, meaning explain to me what does the function returns in a little more simplified language and also remind me the need for this in our big picture of detecting the anti patterns -->
<details style="color:blue;">

<summary>
In Depth --- What getControlDependenceSet returns in plain language, and why Unnecessary-Row-Retrieval needs it
</summary>
<p style="color:red;">
Q: What does the set returned by getControlDependenceSet(p) mean in simple terms, and what is it needed for in detecting antipatterns?
</p>

### Plain-language meaning

For a program point `p`, the function returns **the list of decisions that must come out a certain way for `p` to run at all**. Each decision is a pair ⟨c, i⟩:

- `c` is the branching statement (an `if`, a `switch`, or a loop condition)
- `i` says which outcome is required (1 is the true branch, as in the paper's example)

It is **transitive**: it includes decisions that guard the guards.

### Listing 1 example (p = line 13)

Line 13 runs only if the `for` condition (line 11) is true. That loop is only reached if `if (id < 10)` (line 8) is true. That in turn is only reached if the `while` condition (line 5) is true. So:

`getControlDependenceSet(line 13) = {⟨line 5, 1⟩, ⟨line 8, 1⟩, ⟨line 11, 1⟩}`

The loop conditions are included because a loop condition is also a conditional.

### Control flow versus control dependence

| Idea | Question | Example |
|------|----------|---------|
| Control flow | What can execute next? | Line 20 can follow line 19 |
| Control dependence | Which decision determines whether this statement executes? | Line 20 only runs if the condition at line 18 was true |

SAND uses a standard control dependence analysis from the literature (Ferrante et al. [16]).

### Why it is needed: Unnecessary-Row-Retrieval (URR)

URR is the only antipattern using this category (Table 2). It looks for code that fetches rows and then filters them in the app, when the database could have filtered them. For example (illustrative, not from the paper):

```java
Cursor c = db.rawQuery("SELECT * FROM orders", null);
while (c.moveToNext()) {
    if (c.getInt(statusCol) == 1) {        // the filter
        process(c.getString(nameCol));     // every use of the data is under it
    }
}
```

Better: add `WHERE status = 1` to the query so the database never returns the other rows.

### How the detector uses the function (Section 5, Equation 8)

1. From `getUseSet(s)`, find a use `u0` that is an `if` statement reading a column.
2. For **every other use** `u` of the retrieved data, check that this `if` appears among the decisions in `getControlDependenceSet(u)`.
3. If it does for all of them, then every use of the data is guarded by the same branch of the same `if`. Rows failing the condition are fetched but never used, so the detector reports URR.

The paper phrases step 2 as: "If there is a tuple that exists in all the return sets, it means that the given program points are guarded by the same branch of a conditional statement." Equation 8 writes the check loosely as `u0 ∈ getControlDependenceSet(u)`. It means "u0 is the `c` component of one of the tuples".

</details>


#### 4.2.6 Modeling Transactions

To identify the transactions that enclose the given database interaction point, we define a function, `getTransactionSet : p ∈ D ↦ {t | t ∈ P}`. It takes an argument a database interaction point p, and returns a set of program points, {t | t ∈ P}, where the transactions that enclose the given program point are initiated. In Listing 1, the database interaction point at line 13 is enclosed by the transaction initiated at line 10. The flexible semantics of transaction control introduce great challenges to realizing the getTransactionSet function. Thematically, analyzing transaction open and close operations is similar to detecting resource leakage, e.g., [21, 51]. However, a key difference is that for resource leakage, once the resource-releasing API is called, the corresponding resource is released. This is not true for nested transactions. If multiple transactions are open in a nested manner, the only way to close them is to issue the exact same number of transaction close operations. To accurately and efficiently analyze transactions, SAND utilizes a static analysis technique that is specialized at modeling nested transaction control [39]. Given a program point that issues a SQL statement, the analysis propagates this program point backwards in CFG, and uses a counter to track the invocations to the transaction open and close operations along the path leading to the given program point. Using the counter value, the analysis is able to judge whether a transaction is open or close at a certain program point. With this analysis, SAND identifies the transactions that remain open when the given program point executes. The program points where these transactions are open are added to the result set.

### 4.3 Inter-procedural Analysis

SAND's inter-procedural analysis is precise and fast, which ensures the effectiveness and efficiency of detectors built on top of SAND. When performing inter-procedural analysis, SAND treats each activity lifecycle method as an entry point of the AUT. Within each activity lifecycle method, SAND uses the Cloned Call Graph (CCG) [45] of the AUT to perform the analyses inter-procedurally. In the CCG, every distinct calling context invokes a different instance of a method. This context-sensitive CCG improves precision and allows the analyses to work the same as if applied to an intra-procedural CFG. Although the CCG is generally quite large for even small programs, the design of the SAND allows it to prune the call graph of the AUT so that only the transitive callers of the silica containing methods and their transitive callees remain. The pruning process is done during the construction of silicas. After identifying the program point p in the silica tuple, SAND assumes that all abstractions can be used; it precomputes all related transitive callers and callees of the method that contains p. In our evaluation of 1,000 benchmarks, which are top-ranked apps in the Google Play App Store, we observed that unlike many other problem domains, local database accesses in Android applications often yield relatively sparse (albeit interprocedural) slices; this led to our analysis being able to prune 96% of the app's code (in our 1,000 subject apps), which made the control-flow and data-flow analysis more efficient.
<!-- TODO: I'm a bit confused by this section, 4.3 and I'd like you to explain it to me. The 4.2 sections I got, they were about helper functions to be used in the detection of the sql anti-pattern based on the relitship we categorised to 7 buckets. But this section, I'm a bit at a lost. Is this section basically talking about the fact that a real android app is not one big file of code, but the life cycle of the app determine if and when we will actually reach the DB interaction point?, please explain to me -->
<details style="color:blue;">

<summary>
In Depth --- Section 4.3: making the 4.2 functions work across method calls and Android entry points (call graph cloning, pruning, caching, IFDS)
</summary>
<p style="color:red;">
Q: What is Section 4.3 about, and is it about real apps being spread over many methods and lifecycle methods deciding if and when a DB interaction point is reached?
</p>

**Short answer.** Your intuition is **half right**. Section 4.3 is about scaling the 4.2 functions to a *whole real app*. Two real-app facts matter: code is spread over many methods, and Android apps have no `main()`. But SAND does **not** model *when or in what order* the lifecycle methods run. It treats each one as an independent starting point. The paper itself lists that as a source of false positives.

### How it relates to 4.2

Section 4.2 explains each function as if everything happened inside **one method** (the start of 4.2 says it is explained "in the context of an intra-procedural analysis"). Section 4.3 explains how those same functions work **inter-procedurally**, across method calls, over an entire app.

### The problems and SAND's answers

| Real-world issue | What SAND does | Why |
|------------------|----------------|-----|
| Android has no `main()`. The OS calls lifecycle methods (`onCreate`, `onStart`, `onResume`, ...) of each Activity. | Each **activity lifecycle method is treated as an entry point** of the app under test, and the analysis starts from each. | Nobody in the app code calls these methods, so they are the roots of the analysis |
| A DB call is reached through a chain of calls (94% of detected points were inter-procedural, with an average of 4 methods in the call chain, per Section 6.1.3) | Use the **Cloned Call Graph (CCG)**: every distinct calling context gets its own copy of the callee | Context sensitivity. Information from different callers is not mixed, and the analyses can run "as if" on one big intra-procedural CFG |
| The CCG gets huge | **Prune** it: keep only the transitive callers and callees of the methods that contain silicas | DB access is sparse in real apps, so 96% of the app's code could be pruned |
| 11 detectors would repeat the same work | **Cache** function outputs and intermediate CFG results (for example the region tree, or used columns per method) | Average run time is 41 s with caching versus 289 s without |
| An alternative framework exists (IFDS, Reps et al. [54]) | **Not used** | Not everything fits IFDS (nested transactions cannot be a finite set of data-flow facts), and SAND wants to stay extensible |

### Context sensitivity example (mine, not from the paper)

A helper `runQuery(String table)` is called from method A with `"students"` and from method B with `"teachers"`. Without cloning, the analysis would blend the two. With the CCG there are two copies, `runQuery@A` and `runQuery@B`, each analyzed with its own caller's information.

### Where your lifecycle intuition connects

Section 6.1.3 says SAND "treats each event handler callback and lifecycle callback as an entry point of the AUT and assumes that the callbacks are independent of each other". As a result:

- it cannot trace data that is used in a *different* lifecycle method than the one where it was read
- this causes false positives for Unnecessary-Column-Retrieval
- the authors call inter-callback analysis "an open problem" and point to related work ([63, 64], [8, 52], [3]) that could be plugged in

So the lifecycle is exactly the thing that matters in real apps, but SAND handles it by being conservative about it, not by modeling it.

### Terms

- **AUT**: the Application Under Test, i.e. the app being analyzed.
- **Call graph**: who calls whom. The **CCG** is a call graph in which each calling context has its own node for a method.

</details>

To further improve efficiency, SAND avoids redundant computation by caching analysis results. There are two kinds of caching mechanisms. First, the outputs of the functions are cached. The analysis results can be reused when multiple detectors that share a common set of functions and target silicas run on the same AUT. The second type of caching is to cache SAND's intermediate analysis result on the CFG. Several analyses that the functions are based on, such as region analysis, have the same analysis results given the same CFG. Such results can be cached and reused. For instance, if getLoopSet is called on two program points that are inside the same method, SAND can build the RT for this method once and reuse the RT. For another example, when computing getUseSet, after a method is visited, SAND caches the used columns and the program points that use them. The cached values are associated with the values of the tainted method parameters.

While it is possible to implement some of the abstractions with an IFDS approach [54], (e.g., we could compute some per-method data-flow facts based on all possible ⟨u, column⟩ pairs for getUseSet), we didn't use IFDS in SAND for the following reasons. First, not all the abstractions can be encoded as IFDS problems. For example, transactions cannot be converted to a finite set of data-flow facts due to the flexible semantics of transaction operations in Android. Second, our approach is extensible and can accommodate different realization choices that would strengthen the implementation of data-flow related abstractions. For example, adding support for branched analysis and inter-callback data-flow relationships could mitigate certain false positives, as discussed later in Section 6.1.

### 4.4 Implementation

We implemented the abstractions as Java types and methods. The reason is that, first, Java is a language with which many people are familiar. Users do not need to learn a new language in order to use SAND. Second, Java is Turing-complete. The abstractions and functions can be used in combination with Java to express all kinds of analyses.

The current implementation of SAND is targeted to Android application binaries and their default local database management system, SQLite [18]. This implementation choice allowed us to evaluate SAND on a large number of marketplace applications, where SQLite is widely used [38]. Note that the design of SAND is generalizable. It can be extended to analyze other languages for which it is possible to generate CFGs and CCGs. It can also be extended to analyze other database APIs where SQL statements are strings, such as JDBC.

The analyses conducted on the AUT, such as building the CFG and Call Graph (CG), are based on the Soot analysis framework [30]. Soot helped to convert the applications' binaries to its intermediate representation of bytecode, called Jimple. All the analyses conducted by SAND were based on the Jimple bytecode. Our implementation of SAND is available under the Apache Software License v2.0 from https://github.com/USC-SQL/SAND.
<!-- TODO: ok very important, I need to understand, what are the tools that are being used here for?, is the Soot here because the actors basically downloaded the AUT's directly from the google store and basically just have the binary and not the source code, like listing 1 ?, so the Soot converts it back to something resembles a source code?, which if I understand is still a bitcode called simple?, why doesn't it turn it back to java or kotlin ?  -->
<details style="color:blue;">

<summary>
In Depth --- Why SAND uses Soot and Jimple (analyzing compiled apps without source code), plus a map of every tool used in SAND
</summary>
<p style="color:red;">
Q: Why is Soot used, is it because the authors only have the compiled apps from Google Play and not the source code, what is Jimple, and why not convert back to Java or Kotlin? Also, what are the other tools in SAND used for?
</p>

**Short answer.** Yes, your reasoning is right. The 1,000 subject apps were downloaded from Google Play (Section 6), so they are compiled binaries (APKs) without source. Listing 1 is just an illustration of what the code does. SAND is "targeted to Android application binaries" (Section 4.4). Soot reads the binaries and turns them into **Jimple**, which looks like simplified Java but is not source code and not bytecode.

### What Soot and Jimple are

- **Soot** [30] is a framework for analyzing Java and Android programs. SAND uses it to convert the app's binary to Jimple and to build the **CFG** and the **call graph (CG)**.
- **Jimple** is an **intermediate representation**: typed, "simplified Java"-like three-address code. Each statement does at most one operation, there are explicit local variables, there is no stack, and there are only a handful of statement kinds. The name comes from "simple".

Roughly (approximate syntax) line 7 of Listing 1 looks like this in Jimple:

```
$i0 = interfaceinvoke $r2.<android.database.Cursor: int getInt(int)>(0);
```

Also, `"INSERT ..." + id + ")"` becomes a sequence of `StringBuilder.append(...)` calls. That is one reason a dedicated string analysis (Violist) is needed.

### Why not decompile back to Java or Kotlin?

1. **Decompilation is heuristic and lossy.** Real apps are often optimized or obfuscated, and decompilers can fail or produce wrong structure.
2. **Source languages are rich.** Java and Kotlin have many syntactic forms (lambdas, for-each, try-with-resources, and so on). An analysis would have to handle all of them. Jimple has a small, uniform set of statements.
3. **Java and Kotlin compile to the same kind of bytecode.** Analyzing at the Jimple level automatically covers both, and covers libraries too.
4. **The analyses need a clean structure** (statements, CFG, call graph, definitions and uses), and Soot produces exactly that.

So the answer to "something that resembles source code, a bitcode called simple?" is: Jimple resembles source but is an IR *of* the bytecode, not bytecode itself, and not Java.

### Map of the tools and techniques in SAND

| Tool or technique | What it is | Role in SAND | Where in the paper |
|-------------------|------------|--------------|--------------------|
| Soot [30] | Analysis framework | Binary to Jimple, CFGs, call graphs. About 42% of run time (about 18 s) | 4.4, 6.2 |
| Jimple | Code IR | All code analyses operate on it | 4.4 |
| Violist [33] | String analysis | String model `r`, ψ(r), placeholders, column-name resolution. About 14% of run time | 4.1.1, 4.2.1, 4.2.2 |
| JSqlParser [58] | SQL parser | Parses the strings in ψ(r) to extract predicates, data values, keywords, selected columns | 4.1.1, 4.2.2, 5 |
| Reachability analysis [1] | Compiler technique | `getReachableSet` | 4.2.3 |
| Region analysis, Region Tree [1] | Compiler technique | `getLoopSet` | 4.2.4 |
| Control dependence analysis [16] | Compiler technique | `getControlDependenceSet` | 4.2.5 |
| Static taint analysis (FlowDroid-style [3]) | Information-flow tracking | Following the cursor for `getUseSet` | 4.2.2 |
| Nested-transaction analysis [39] | Counter-based specialized analysis, from the RAT-TRAP work | `getTransactionSet` | 4.2.6 |
| Cloned Call Graph [45] | Context-sensitive call graph | Inter-procedural analysis | 4.3 |
| SuSi list [53] | List of untrusted-source APIs | The tainted-API list for the Vulnerable-Query detector | 5 |

Most of these are existing building blocks. The paper's contribution is the **abstractions** (silicas and the seven relationship functions) that package them for database-related antipatterns.

</details>

<!-- TODO: The explanation in details tags of section 4 are excellent regarding the different functions. Please let's have a nice table summerizing each function and it's purpose, what it does, what type of argument it takes and what type of a return value it has -->
<details style="color:blue;">

<summary>
In Depth --- Cheat-sheet table of every SAND function in Section 4: purpose, argument type, return type, example, users and realization
</summary>
<p style="color:red;">
Q: Can you summarize each SAND function in a table: its purpose, what it does, the type of its argument and the type of its return value?
</p>

**Notation legend** (from Section 4.1): `S` = all silicas ⟨p, r⟩ of the app under test (AUT). `R` = all string models. `D` = all database interaction points. `P` = all program statements (program points). `Σ*` = the set of all strings. `Z` = integers. The functions fall into two groups. The first group builds and finds silicas (4.1). The second group answers one question per application/database relationship category of Table 2 (4.2).

### Table A: signatures (what goes in, what comes out)

| # | Function (Section) | Argument | Return value | Table 2 category it serves |
|---|--------------------|----------|--------------|----------------------------|
| 1 | `getSQLModel` (4.1.1) | `p` ∈ D, a database interaction point | `r` ∈ R, one string model (an expression tree) | SQL statements (builds the model) |
| 2 | ψ(r) (4.1.1) | `r` ∈ R, a string model | a finite **set of strings** (placeholders stay inside the strings) | SQL statements (concrete text) |
| 3 | `find` (4.1.2) | a **regex** | a **set of silicas** (subset of S) | SQL statements (selects the silicas of interest) |
| 4 | `getDefSet` (4.2.1) | `s` ∈ S, a silica | set of pairs ⟨f, placeholder⟩, with f ∈ P and placeholder ∈ Σ* | Input def |
| 5 | `getUseSet` (4.2.2) | `s` ∈ S, a silica | set of pairs ⟨u, column⟩, with u ∈ P and column ∈ Σ* (or `null`, or ω) | Output use |
| 6 | `getReachableSet` (4.2.3) | `p` ∈ P, a program point | set of program points g ∈ P | Reach |
| 7 | `getLoopSet` (4.2.4) | `p` ∈ P, a program point | set of program points l ∈ P (loop **headers**) | Loop |
| 8 | `getControlDependenceSet` (4.2.5) | `p` ∈ P, a program point | set of pairs ⟨c, i⟩, with c ∈ P (a branching statement) and i ∈ Z (which branch) | Ctrl dep |
| 9 | `getTransactionSet` (4.2.6) | `p` ∈ D, a database interaction point | set of program points t ∈ P (where the enclosing transactions were opened) | Transaction |

The same signatures in the paper's own notation:

```text
getSQLModel             : p ∈ D  ↦  r ∈ R
ψ                       : r ∈ R  ↦  { finite strings }
find                    : regex  ↦  { s | s ∈ S }
getDefSet               : s ∈ S  ↦  { ⟨f, placeholder⟩ | f ∈ P, placeholder ∈ Σ* }
getUseSet               : s ∈ S  ↦  { ⟨u, column⟩      | u ∈ P, column ∈ Σ* }
getReachableSet         : p ∈ P  ↦  { g | g ∈ P }
getLoopSet              : p ∈ P  ↦  { l | l ∈ P }
getControlDependenceSet : p ∈ P  ↦  { ⟨c, i⟩ | c ∈ P, i ∈ Z }
getTransactionSet       : p ∈ D  ↦  { t | t ∈ P }
```

### Table B: what each function does

| # | Function | One-line purpose | Example on Listing 1 | Detectors that use it | How it is realized |
|---|----------|------------------|----------------------|-----------------------|--------------------|
| 1 | `getSQLModel` | Normalizes whatever DB API is called at `p` into one uniform model of the SQL that can be issued there | Line 13 gives `+ "INSERT INTO reg (id) VALUES (" (+ X7 ")")` | All of them, indirectly: it is how silicas are created | Violist's string IR, extended with the semantics of the different DB APIs |
| 2 | ψ(r) | Unfolds the tree into concrete SQL strings so they can be matched, parsed and compared | ψ(r at line 13) = {`INSERT INTO reg (id) VALUES (X7)`} | The seven antipatterns that need the concrete SQL (Table 1), plus `find` | Post-order traversal applying the string operations; the result is then parsed with JSqlParser |
| 3 | `find` | Picks the silicas of interest: those whose SQL can match a regex | `find("^select.*")` returns the line 4 silica. `find("^(insert\|update\|delete).*")` returns the line 13 silica | All 11, as the first step | Locate all DB API call sites, build `r` and ψ(r), keep a silica if at least one string matches |
| 4 | `getDefSet` | Where do the **external values** spliced into the SQL come from? | {⟨line 7, X7⟩} for the line 13 silica | VQ, PQ, RP | Walk the leaves of `r` and collect the placeholders with their definition points |
| 5 | `getUseSet` | Where, and which **columns** of the query result does the program use? | One tuple is ⟨line 8, id⟩ for the line 4 silica | LJ, UCR, URR, UQ | Static taint analysis on the cursor plus column identification (string analysis, SQL parser, `find` for `CREATE TABLE`) |
| 6 | `getReachableSet` | Which program points can execute **after** `p`? | The line 13 call is in `getReachableSet(line 4)` | MPP, MSP, LJ, NC | Standard CFG reachability (fixed-point propagation) |
| 7 | `getLoopSet` | Which loops **enclose** `p`? | `getLoopSet(line 13)` = {line 5, line 11} | UW, LJ, UQ | Region Tree built from dominators of the CFG |
| 8 | `getControlDependenceSet` | Which branch decisions must go a certain way for `p` to run? | `getControlDependenceSet(line 13)` = {⟨line 5, 1⟩, ⟨line 8, 1⟩, ⟨line 11, 1⟩} | URR | Standard control dependence analysis |
| 9 | `getTransactionSet` | Which transactions are **open** when `p` runs, and where were they opened? | `getTransactionSet(line 13)` = {line 10} | UW | Backward propagation in the CFG with a counter of begin/end calls (nested transactions) |

(In the row for `find`, the `\|` inside the regex is an escaped pipe, only needed so the Markdown table renders. The regex itself is `^(insert|update|delete).*`.)

### How the functions fit together

1. `find` (with `getSQLModel` and ψ underneath) produces the **silicas** a detector cares about.
2. For each silica `s`, the detector asks the relationship functions about it: `s.p` goes into the program-point functions (`getReachableSet`, `getLoopSet`, `getControlDependenceSet`, `getTransactionSet`), while `s` itself goes into `getDefSet` and `getUseSet`.
3. The detector combines the answers with ordinary Java logic. For example, Unbatched-Writes (Equation 1) is `find("^(insert|update|delete).*")`, plus `getLoopSet(s.p) ≠ ∅`, plus `getTransactionSet(s.p) = ∅`.

### Small details worth noting for your summary

* `getTransactionSet` is declared on `p` ∈ D (an interaction point), while the other three program-point functions are declared on `p` ∈ P. This is consistent with the paper's usage, because D is just the subset of P whose statements call a DB API.
* The tuple results mean different things despite the similar shape. In `getDefSet` the second component is a **placeholder name** (an unknown value going *in*). In `getUseSet` it is a **column name** (a value coming *out*). In `getControlDependenceSet` it is a **branch number**.
* `getUseSet` is described in the paper as needed by "three" antipatterns but four are listed (LJ, UCR, URR, UQ). Table 2 confirms four.
* `getLoopSet` returns the loop **headers**, not the loop bodies, and `getControlDependenceSet` also counts loop conditions as conditionals. That is why lines 5 and 11 appear in both results for line 13.

</details>

## 5 BUILDING SQL ANTIPATTERN DETECTORS USING SAND

To evaluate the efficacy of the abstractions powering SAND, and perform the most complete evaluation on our benchmark applications, we have implemented detectors for all the SQL antipatterns identified by a recent literature survey [37]. Real-world instances of these SQL antipatterns have been shown to significantly increase the resource consumption, or undermine the security of, mobile apps [37]. The detectors correspond to the rules listed in Table 1. In the remainder of this section, we discuss the differentiation between SAND detectors and existing detection techniques, and how it stems from the abstractions that we employ. Quantitative results and comparisons are provided in Section 6.1.

**Unbatched-Writes (UW).** For each silica that issues a database write, the script checks if the write is in a loop but not in a transaction, as shown in Equation (1). This SAND detector utilizes the detection logic proposed by the two techniques [11, 39]. However, both of the techniques cannot handle the dynamically constructed string-based SQL statements in mobile apps. Moreover, the technique by Chen et al. examines whether a database write is in a transaction by checking if an ORM annotation (Batch) exists [11]. This means that the technique cannot model the complex transaction operations in mobile apps as the SAND detector for Unbatched-Writes does.

```
(1)  T = {s | s ∈ find("^(insert|update|delete).*")
             ∧ getLoopSet(s.p) ≠ ∅
             ∧ getTransactionSet(s.p) = ∅}
```

**Not-Merging-Projection-Predicates (MPP).** The script first identifies the silicas that issue select queries and may execute one after another. For each pair of such silicas, the script then checks if the queries issued by the first and second silica in the pair are identical except for the projection predicates. It is done by string comparisons on the SQL statements returned by the ψ function. The set of instances of this antipattern is shown in Equation (2). The existing techniques for this antipattern either take the query log as an input and do not analyze the application code [2], or assume that the entire SQL statement is statically embedded at the database interaction point [40]. The SAND detector addresses these limitations.

```
(2)  T = {⟨s1, s2⟩ | s1, s2 ∈ find("^select.*")
             ∧ s2.p ∈ getReachableSet(s1.p)
             ∧ ∃q1, q2 (q1 ∈ ψ(s1.r) ∧ q2 ∈ ψ(s2.r)
               ∧ q1 and q2 are identical except for the projection predicates)}
```

**Not-Merging-Selection-Predicates (MSP).** The steps of detecting this antipattern is similar to the ones of detecting Not-Merging-Projection-Predicates. The difference is that in the detector, the script checks if the queries are identical except for the selection predicates. This detector addresses the same limitations of the existing techniques [2, 40] as discussed above.

**Loop-to-Join (LJ).** The script first identifies the pairs of silicas that issue select queries and may execute one after another. For each pair ⟨s1, s2⟩, the script then checks if there is a loop that contains s2.p and iterates using the result of s1, i.e., ∃l(l ∈ getLoopSet(s2.p) ∧ ∃⟨u0, c0⟩(⟨u0, c0⟩ ∈ getUseSet(s1) ∧ l = u0)). Lastly, the script checks if the output of s1 is used at s2, i.e., ∃⟨u1, c1⟩(⟨u1, c1⟩ ∈ getUseSet(s1) ∧ u1 = s2.p). The set of instances of this antipattern is shown in Equation (3). The existing techniques for this antipattern either assume that the application uses ORM [13, 15] or the SQL statement is hardcoded [40].

```
(3)  T = {⟨s1, s2⟩ | s1, s2 ∈ find("^select.*")
             ∧ s2.p ∈ getReachableSet(s1.p)
             ∧ ∃l(l ∈ getLoopSet(s2.p) ∧ ∃⟨p0, c0⟩(⟨u0, c0⟩ ∈ getUseSet(s1)
               ∧ l = u0))
             ∧ ∃⟨u1, c1⟩(⟨u1, c1⟩ ∈ getUseSet(s1) ∧ u1 = s2.p)}
```

**Vulnerable-Query (VQ).** The script first locates all the silicas by using the regex ".*", which represents any string. To identify if a tainted source is used to build the SQL statement, the script inspects each silica and checks if any input of the SQL statements represented the silica is returned by a tainted API. The set of instances of this antipattern is described in Equation (4). The script builder can decide the list of tainted APIs. For example, the list by Susi [53] can be used. It contains APIs whose returned values are considered to be untrusted. (This is also the list we use in our evaluation.)

<!-- TODO: explain to me a bit more about what this anti pattern and equation refers to when it talks about tainted API, does this mean like places in the AUT code where user input is entered, or other examples based on the list mentioned?, is this a standard list or it comes from a reference paper in this paper references?, how do the authors, or how ever conducting this SAND analysis is modelling this tainte API's in the code, basically just like a list of programsm points that are considered this AUT tainted API's ? -->
<details style="color:blue;">

<summary>
In Depth --- What a "tainted API" is in the Vulnerable-Query detector (Equation 4): a list of untrusted-source API methods (SuSi), matched against definition points
</summary>
<p style="color:red;">
Q: What does "tainted API" mean in the Vulnerable-Query (VQ) detector and Equation (4)? Is it user-input locations, is the list standard or from a referenced paper, and how does SAND model it in the code?
</p>

**Short answer.** A tainted API is a **method of an Android/Java library whose return value must be considered untrusted**, because an attacker can influence it (user input, network data, files, other apps). In taint-analysis language it is a **source**. The list is not invented by the SAND authors. They use the SuSi list, which comes from reference [53] in the paper. SAND does not keep a list of program points. It keeps a list of **API method signatures**, and the program points are found by matching.

### Where the paper says this

Section 5, Vulnerable-Query: "The script builder can decide the list of tainted APIs. For example, the list by Susi [53] can be used. It contains APIs whose returned values are considered to be untrusted. (This is also the list we use in our evaluation.)"

The source is reference [53]: Rasthofer, Arzt, Bodden. 2014. *A Machine-learning Approach for Classifying and Categorizing Android Sources and Sinks*. NDSS'14. This is the paper behind the SuSi ("Sources and Sinks") tool. It automatically classifies Android API methods as sources (they return data from outside the app, such as user input) or sinks (they send data out), and groups them into categories. SAND uses only the **sources** part.

The rule behind VQ in Table 1 comes from Livshits and Lam [36], *Finding Security Vulnerabilities in Java Applications with Static Analysis* (USENIX Security 2005), which is the classic "untrusted input flows into a query" idea.

### Reading Equation (4) piece by piece

```text
T = { s | s ∈ find(".*")
        ∧ ∃⟨f, placeholder⟩ ( ⟨f, placeholder⟩ ∈ getDefSet(s)
                              ∧ f invokes a tainted API ) }
```

| Part | Meaning |
|------|---------|
| `s ∈ find(".*")` | Take **every** silica (every DB interaction point), because any SQL statement could contain untrusted input |
| `⟨f, placeholder⟩ ∈ getDefSet(s)` | Take one external value that is spliced into this statement. `f` is the program statement where that value was defined |
| `f invokes a tainted API` | The statement `f` is a call to a method that is on the untrusted-source list |

So VQ reports a silica when **at least one external piece of its SQL string was produced by a call to a known untrusted-source API**.

### So is it "places in the AUT where user input enters"?

Yes, but with a precise meaning:

* The **list** is a fixed set of API signatures, such as methods that read text typed by the user, read intent extras, read network or file content, and so on. I have not checked the exact contents of the SuSi list, so I cannot say which specific methods are on it.
* The **program points** are the statements in the AUT whose invoked method is on that list. They are not stored anywhere in advance. They come out of `getDefSet`, which already tells SAND the definition statement `f` of every external value.
* The check "does `f` invoke a tainted API" is therefore just: *is the method called at statement `f` one of the signatures on the list?*

### Illustration on Listing 1 (my reading, not worked out in the paper)

* The line 4 query has `X3` in its model, defined at line 3: `String userInput = text.getText().toString();`. `getDefSet` gives ⟨line 3, X3⟩. If `getText()` on a text field is on the list, then the line 4 silica is a Vulnerable-Query.
* The line 13 statement has `X7`, defined at line 7: `cursor.getInt(0)`. Whether a database read counts as untrusted depends entirely on whether the chosen list contains it. The paper does not say, so treat that as open.

### Two different uses of the word "taint" in the paper

This is easy to mix up:

| Where | What "taint" means | How it is computed |
|-------|--------------------|--------------------|
| Section 4.2.2 (`getUseSet`) | The cursor returned by a query is a taint source, and SAND follows it forward to its uses | A static taint analysis in the style of FlowDroid [3] |
| Section 5, VQ (Equation 4) | A value is tainted if it was produced by an untrusted-source API | **No separate taint analysis.** The data flow was already captured by the string analysis (the placeholder in `r` remembers its definition point), so SAND only checks the definition point against the list |

### Why it is a configurable list

The authors stress that the script builder chooses the list. A detector for a specific app could add its own sources (for instance a custom class that wraps user input), or remove noisy ones. This is part of the paper's extensibility story: the abstractions give the definition points, and the detector supplies the domain knowledge.

### Limitations to keep in mind (my observations, not stated in the paper)

* The rule only checks that the value **comes from** a listed source. It does not check whether the value was sanitized or escaped before being concatenated.
* Detection is only as good as the list. A source that is missing from it will not be flagged.
* It is a different thing from Not-Using-Parameterized-Query (PQ), which flags any dynamically built data value regardless of where it came from.

</details>

```
(4)  T = {s | s ∈ find(".*")
             ∧ ∃⟨f, placeholder⟩(⟨f, placeholder⟩ ∈ getDefSet(s)
               ∧ f invokes a tainted API)}
```

**Not-Using-Parameterized-Query (PQ).** The detection of this antipattern starts with finding all the silicas. For each silica, the script checks if any substring at the syntactical positions of data values is defined externally. The set of instances of this antipattern is described in Equation (5). Identifying data values is done by parsing the SQL statement q with a SQL parser [58].
<!-- TODO: tell me a little about an SQL parser. Is this basically a standard tool to take an sql query string and extract from it the key-values of , like <column name-value inserted into column> ? -->
<details style="color:blue;">

<summary>
In Depth --- What an SQL parser is (JSqlParser in SAND) and how SAND uses it to pull tables, columns, predicates and data values out of SQL strings
</summary>
<p style="color:red;">
Q: What is an SQL parser? Is it a standard tool that takes an SQL string and extracts things like column names and the values inserted into them?
</p>

**Short answer.** Yes, it is a standard kind of tool, and your example is one small slice of what it does. An SQL parser reads an SQL string and turns it into a **structured tree** (an abstract syntax tree, AST) that represents the *grammar* of the statement. You then ask the tree for whatever you need: the statement type, the tables, the selected columns, the conditions, the inserted values, a `LIMIT`, and so on. It is the same idea as a compiler's front end, applied to SQL instead of to Java.

SAND uses an existing parser, **JSqlParser** (reference [58], a Java library). The authors did not write one.

### Why a parser and not just regexes

Regexes are enough for the coarse first filter (`find` only needs to know "does this start with select?", see Section 4.1.2). They are not enough for the fine-grained questions, because SQL has nested structure (sub-queries, parentheses, `AND`/`OR`, quoting). A parser handles that structure correctly.

### What it gives you, on the paper's own examples

| SQL string (from the paper) | What the parser exposes |
|-----------------------------|-------------------------|
| `INSERT INTO reg (id) VALUES (X7)` | Statement type: insert. Table: `reg`. Columns: `[id]`. Values: `[X7]` |
| `SELECT id, name, grade FROM students WHERE name = X3` | Statement type: select. Projection (selected columns, in order): `id, name, grade`. Table: `students`. Selection predicate: `name = X3`, with `name` on the left and the data value `X3` on the right |
| `SELECT * FROM students` | Selected "all columns" marker, table `students` |
| `CREATE TABLE students (id INT, name TEXT, grade TEXT)` | Table `students` and its column definitions **in order** |

So your picture of "column name and the value inserted into it" is exactly the first row. The parser also covers reads, conditions and table definitions.

### Where SAND uses it (all of this comes from the paper)

| Place | What SAND needs from the parser |
|-------|----------------------------------|
| Section 4.1.1 | Seven antipattern detectors (Table 1) need to analyze concrete SQL: projection predicates, selection predicates, data values, keywords. They parse the strings in ψ(r) with JSqlParser |
| Not-Using-Parameterized-Query (Equation 5) | Find the syntactical positions of **data values** in the query, then check whether the placeholder (an external value) sits at such a position |
| MPP and MSP (Equation 2 and its sibling) | Separate the projection part from the selection part so that "identical except for the projection predicates" (or the selection predicates) can be tested |
| Unbounded-Query (Equation 9) | Check whether the query is bounded, for example by a `LIMIT` clause |
| `getUseSet`, column identification (Section 4.2.2) | For an index like `getInt(0)`, extract the selected columns **in order** and pick the one at that index. For `SELECT *`, parse the `CREATE TABLE` statement to get the column order |

### How it copes with placeholders and invalid SQL

The strings in ψ(r) may contain placeholders such as `X3` and `X7`, and the paper states that "SAND does not require the concrete strings to be grammatically valid SQL". If the parser fails on a string, the detector has to decide what to do. For example, a detector that only needs to know whether a statement is a write can just look at the string prefix instead.

I would guess that placeholders usually parse like any identifier or literal in the position where they sit, which is what makes "is this placeholder at a data-value position?" answerable. The paper does not describe this mechanism, so take it as my inference.

### Standard tool?

Yes. SQL parsers exist for most languages, and they are typically built from a grammar. Two limits are worth knowing: SQL dialects differ (SQLite has its own quirks), and a parser only understands syntax. It does not know what the tables actually contain, which is why SAND needs `CREATE TABLE` statements for the `SELECT *` case.

</details>

```
(5)  T = {s | s ∈ find(".*")
             ∧ ∃⟨f, x⟩(⟨f, x⟩ ∈ getDefSet(s) ∧ q ∈ ψ(s.r)
               ∧ x is a data value of q)}
```

**Not-Caching (NC).** The script first identifies the pairs of silicas that issue select queries and may execute one after another. It then verifies if the SQL statements issued by the two silicas in the pair are identical. This is done by string comparison on the SQL statements returned by the ψ function. The set of instances of this antipattern is shown in Equation (6). The existing technique for this antipattern only analyzes ORM applications and cannot analyze string-based SQL statements [61].
<!-- TODO: I'd like to ask you something, for the purposes of my summary of the work done in this paper, I wonder, I feel as the process described in eq (6) might produce a lot of false positive, am I right?, what do you think?, I'm asking, cause maybe I didn't get it completely but it seems this is taking the set of strings that can be potentially the sql query at the interaction point and checking if it matches a string from the other set of the other silica, what do you think ?, does the paper mentions this as a source of a lot of false positives ?. You don't have to go a long with my thinking here, just tell me what you think and if it's not decisive you can say that also -->
<details style="color:blue;">

<summary>
In Depth --- Could Not-Caching (Equation 6) produce many false positives? What the paper reports, and what remains open
</summary>
<p style="color:red;">
Q: Equation (6) compares the possible SQL strings of two reachable queries and reports a match. Does that risk many false positives, and does the paper say so?
</p>

**Short answer.** Your reading of the equation is right, and the worry is reasonable in principle. But the paper's evidence says the problem is **small in practice**: 4 false positives out of 5,965 reported Not-Caching instances. The paper does acknowledge exactly the mechanism you suspect, though not under that name. Some other concerns I can think of are **not** discussed by the paper. I mark those clearly as my own reasoning, and I cannot settle them from the text alone.

### What Equation (6) says

```text
T = { ⟨s1, s2⟩ | s1, s2 ∈ find("^select.*")
               ∧ s2.p ∈ getReachableSet(s1.p)
               ∧ ∃q1, q2 ( q1 ∈ ψ(s1.r) ∧ q2 ∈ ψ(s2.r) ∧ q1 = q2 ) }
```

Two select silicas are reported if the second can run after the first **and** there exists one string in the first silica's set that is equal to one string in the second's. You read it correctly: it is an "exists a matching pair" test over two sets of alternatives.

### What the paper itself says

1. **The numbers (Table 3, Not-Caching).** SAND reports 5,961 true positives and 4 false positives. That is a precision of about 99.93%. The overall 99.4% to 100% range in the paper is dominated by other rows (MSP and UCR are the lowest).
2. **The cause it names (Section 6.1.3).** The string analysis "was safe but imprecise in handling conditional string values": if a branch decides the value of a string, all branches are treated as feasible. This "ultimately led to several false-positives in detecting Not-Caching and Not-Merging-Selection-Predicates". This is exactly the "set of alternatives" mechanism you spotted. If one of the alternatives in ψ(s1.r) equals one in ψ(s2.r) only through an infeasible path combination, the pair is reported although the two queries never really coincide.
3. **The comparison (Table 3, "Modified" column).** The authors' version restricted to hard-coded strings finds fewer Not-Caching instances (4,478 vs 5,961), with the same 4 false positives. So the extra string modeling gains true positives without adding false ones.

### Why the effect is small (the paper's evidence plus my reading)

* Most statements have a **single** string in ψ(r). The paper reports that only 13% of the interaction points have the whole SQL hard-coded, but a model with placeholders is still typically one string with unknowns, not many alternatives. Alternatives only arise when branches or choices change the SQL text itself.
* The two-sided equality is strict. Two strings must match completely, not just partly, so accidental matches are rare.
* Placeholders are unique per definition point (Section 4.2.1). Two queries that both contain `X3` really share the same definition site for that value.

### Concerns the paper does not discuss (my reasoning, not from the paper)

These are conceptual, so keep them labeled as such in your summary:

| Concern | Why it could matter |
|---------|---------------------|
| An **intervening write** | Two identical reads, with an `UPDATE` or `INSERT` between them, may legitimately return different data. Caching the first result would then be wrong. Equation (6) only checks reachability, not what happens in between |
| "Can run after" is not "will run after" | `getReachableSet` is an over-approximation, so some reported pairs may never execute in one flow |
| Same placeholder, different runtime value | The same definition site can yield different values at different times, for example inside a loop, so two textually identical queries may not return the same rows |
| How "true positive" is defined | Section 6.1.1 counts an instance as true when it "conformed to the definition of the corresponding SQL antipattern". That is a **definition-level** check. A pair with an intervening write might still count as a true positive, even if it is not worth fixing |

### What I think, and how decisive it is

* **Empirically**, the paper gives little reason to expect many false positives for NC. The measured rate is tiny.
* **Conceptually**, your instinct is sound that the rule is permissive. The reported precision is mostly a statement about **pattern conformance**, judged by the authors through manual inspection of decompiled code, not about whether each finding is a worthwhile fix.
* It is **not decisive** from the paper alone. Recall was not measured at all (Section 6.1.1), and the question "how many reported cases are actually harmful" was not studied.

A fair one-line wording for your summary: *"Not-Caching reports reachable pairs of select queries with an identical possible SQL string; the authors measured 4 false positives in 5,965 reports, attributing them to treating all string branches as feasible, while the paper does not examine side effects such as intervening writes."*

</details>

```
(6)  T = {⟨s1, s2⟩ | s1, s2 ∈ find("^select.*")
             ∧ s2.p ∈ getReachableSet(s1.p)
             ∧ ∃q1, q2 (q1 ∈ ψ(s1.r) ∧ q2 ∈ ψ(s2.r) ∧ q1 = q2)}
```

**Unnecessary-Column-Retrieval (UCR).** For each silica s that issues a select query, let C denote the columns selected by the query q where q ∈ ψ(s.r), and O denote the columns returned by getUseSet(s). The script investigates if there exists any retrieved column that is not used, i.e., ∃c ∈ C(c ∉ O) ∧ ∄o ∈ O(o = ω). The purpose of checking if there exists any unknown column name, i.e., ω, is to avoid false-positives; because an unknown column means any possible column can be used. The set of instances of this antipattern is shown in Equation (7). Comparing to the SAND detector, the two existing techniques cannot analyze string-based SQL statements [12, 61]. In addition, one of the techniques relies on dynamic analysis and cannot identified the used columns statically [12].

```
(7)  T = {s | s ∈ find("^select.*") ∧ ∃c ∈ C(c ∉ O) ∧ ∄o ∈ O(o = ω)}
```

**Unnecessary-Row-Retrieval (URR).** For each silica s that issues a select query, the script checks if the following case exists. A selected column is used in an if statement, i.e., ∃⟨u0, c0⟩(⟨u0, c0⟩ ∈ getUseSet(s) ∧ u0 is an If statement ∧ c0 ≠ null). The other program points that use the read data are control dependent on this if statement, i.e., ∀⟨u, c⟩(⟨u, c⟩ ∈ getUseSet(s) ∧ u ≠ u0 ⟹ u0 ∈ getControlDependenceSet(p)). The set of instances is described in Equation (8).
<!-- TODO: I have 2 questions. 1). It seems to be a small inconsistency between the equation (8) and the sentence "u ≠ u0 ⟹ u0 ∈ getControlDependenceSet(p)" in the paragraph above it. It seems that they used p inside getControlDependenceSet(p)and not u as in the equation. Am I right? And if so who is right?, I think the equation, what do you think?. 2). My second question is, can you please explain to me this part "∀⟨u, c⟩(⟨u, c⟩ ∈ getUseSet(s)
               ∧ u ≠ u0 ⟹ u0 ∈ getControlDependenceSet(u))" in the equation?  -->
<details style="color:blue;">

<summary>
In Depth --- Equation (8) for Unnecessary-Row-Retrieval: the p vs u inconsistency (the equation is right) and a line-by-line reading of the ∀ clause
</summary>
<p style="color:red;">
Q: (1) The prose before Equation (8) writes getControlDependenceSet(p) while the equation writes getControlDependenceSet(u). Is that an inconsistency, and which one is right? (2) What exactly does the clause ∀⟨u, c⟩(⟨u, c⟩ ∈ getUseSet(s) ∧ u ≠ u0 ⟹ u0 ∈ getControlDependenceSet(u)) mean?
</p>

### Question 1: p versus u

**You are right, and the equation is the correct one.** In the prose the formula is written as `∀⟨u, c⟩(⟨u, c⟩ ∈ getUseSet(s) ∧ u ≠ u0 ⟹ u0 ∈ getControlDependenceSet(p))`. In that formula, `u` is the variable being quantified, and `p` is **never introduced**. It is a free, undefined symbol there. In the rest of the paper `p` usually means the interaction point `s.p` of a silica, and using it here would test whether the `if` guards the **query call itself**, which is not what the antipattern is about. The equation writes `getControlDependenceSet(u)`, which asks the intended question: *is the `if` among the decisions guarding this particular use `u`?* So the prose has a typo (most likely a leftover of the symbol `p` from the function's definition in Section 4.2.5, where its parameter is named `p`).

A second, smaller looseness is in both versions: `getControlDependenceSet` returns **pairs** ⟨c, i⟩, but the formula writes `u0 ∈ getControlDependenceSet(...)` as if it returned statements. Read it as "u0 appears as the `c` component of some pair in the set". Section 4.2.5 says it more carefully: "If there is a tuple that exists in all the return sets, it means that the given program points are guarded by the same branch of a conditional statement". The equation does not force the **same branch number** `i` for all uses. For an `if` whose uses are all inside the true branch, that is what you would want, but the formula as written does not say it.

### Question 2: reading the ∀ clause

The full condition of Equation (8), in two parts:

```text
∃⟨u0, c0⟩ ( ⟨u0, c0⟩ ∈ getUseSet(s)  ∧  u0 is an If statement  ∧  c0 ≠ null
            ∧  ∀⟨u, c⟩ ( ⟨u, c⟩ ∈ getUseSet(s) ∧ u ≠ u0
                         ⟹  u0 ∈ getControlDependenceSet(u) ) )
```

**Part A (the ∃ part): find "the filter".** There is some use `u0` of the query result that is an `if` statement and reads an actual column (`c0 ≠ null`). This is the in-app filtering condition, for example `if (id < 10)`.

**Part B (the ∀ part): every other use is guarded by that filter.**

* `∀⟨u, c⟩ (...)` means: for **every** tuple ⟨u, c⟩ in the use set.
* Inside the parentheses, `A ∧ B ⟹ C` reads "if A and B, then C". Here A is `⟨u, c⟩ ∈ getUseSet(s)` (this is a use of the result), B is `u ≠ u0` (and it is not the `if` itself), and C is `u0 ∈ getControlDependenceSet(u)` (so the `if` is among the decisions that must go a certain way for `u` to execute).
* `u ≠ u0` is there because an `if` is not control dependent on itself.

In plain words: **there is one `if` that reads a column, and all other uses of the fetched data only run inside that `if`.** If so, rows that fail the `if` are fetched but never used, and the filter could have been put in the SQL `WHERE` clause. That is the Unnecessary-Row-Retrieval antipattern.

### Worked example

```java
Cursor c = db.rawQuery("SELECT * FROM orders", null);
while (c.moveToNext()) {
    if (c.getInt(statusCol) == 1) {          // u0: the if, uses column status
        process(c.getString(nameCol));       // u : guarded by u0, true branch
        audit(c.getString(idCol));           // u : guarded by u0, true branch
    }
}
```

Here `u0` is the `if`. Both other uses are control dependent on `⟨u0, 1⟩`, so the ∀ clause holds and the query is reported. If a third use, such as `log(c.getString(nameCol))`, sat **outside** the `if`, the ∀ clause would fail for that use, because that row's data is needed regardless of the filter. No report, which is correct.

### A subtlety I noticed (my observation; hedged because the equation and the real script may differ)

The ∀ ranges over **all** tuples in `getUseSet(s)`, and Section 4.2.2 says that a use of the cursor itself without a column, such as `cursor.moveToNext()` at line 5 of Listing 1, is also recorded, with annotation `null`. That use is in the `while` header and is **not** guarded by the `if` inside the loop. Read literally, the ∀ clause would then fail for every typical loop-over-cursor pattern, including the example above, and the antipattern would almost never fire.

The most likely explanation is that the actual detector script only considers column uses (`c ≠ null`), or treats the cursor-iteration calls differently, but the paper does not say. If this matters for your summary, the authors' implementation at `https://github.com/USC-SQL/SAND` would show what the script really does.

### Short version for your summary

URR (Equation 8) = "there is an `if` that reads a fetched column, and every other use of the fetched data is control dependent on that `if`". The `p` in the prose is a typo for `u`; the equation's `u` is correct.

</details>

```
(8)  T = {s | s ∈ find("^select.*")
             ∧ ∃⟨u0, c0⟩(⟨u0, c0⟩ ∈ getUseSet(s) ∧ u0 is an If statement
               ∧ c0 ≠ null ∧ ∀⟨u, c⟩(⟨u, c⟩ ∈ getUseSet(s)
               ∧ u ≠ u0 ⟹ u0 ∈ getControlDependenceSet(u)))}
```

**Unbounded-Query (UQ).** The script starts with finding the select queries that may retrieve unbounded number of records. This is done by finding the silicas that match certain patterns, such as not using the keyword LIMIT. For each such silica, the script tests if there is a loop that iterates over the read data. The set of instances is shown in Equation (9). The existing techniques for this antipattern only analyzes ORM applications and cannot analyze string-based SQL statements [61, 62].

```
(9)  T = {s | s ∈ find("^select.*")
             ∧ ∃q(q ∈ ψ(s.r) ∧ q is unbounded)
             ∧ ∃⟨u1, c1⟩, ⟨u2, c2⟩(⟨u1, c1⟩ ∈ getUseSet(s)
               ∧ ⟨u2, c2⟩ ∈ getUseSet(s) ∧ u1 ∈ getLoopSet(u2))}
```

**Readable-Password (RP).** To detect this antipattern, the script first identifies the SQL statements that may include sensitive information. Then it searches for password comparisons by using the regex ("​.*password = .*"). Lastly, it checks if the value of the password has been encrypted, as shown in Equation (10). The existing study proposes a rule to identify this antipattern [27], but there is no existing detection technique for this antipattern.
<!-- TODO: explain to me something cause I'm a bit confused, doesn't the set of the returned silicas for this anti pattern should check if the value of the password has not been encrypted ? , I mean, not being encrypted is the problem, no? -->
<details style="color:blue;">

<summary>
In Depth --- Readable-Password (Equation 10): why the equation as printed seems to have the opposite polarity, and what it should logically say
</summary>
<p style="color:red;">
Q: Readable-Password is about passwords that are NOT encrypted, so shouldn't Equation (10) check that the password value has not been encrypted? Why does it say "f invokes an encryption API"?
</p>

**Short answer.** You are right about the logic. The antipattern is a **readable** (unencrypted) password, so the detector must report a statement when the password value does **not** come from an encryption API. Read literally, Equation (10) as printed has the opposite condition: it selects silicas where the value **does** come from an encryption API, which are the *safe* ones. The most plausible explanation is a missing negation (`¬`) in the paper. This is my inference. The paper itself never states that polarity explicitly, so treat it as a probable typo, not a certainty.

### What the paper says

Prose in Section 5: the script "first identifies the SQL statements that may include sensitive information. Then it searches for password comparisons by using the regex `.*password = .*`. Lastly, it checks if the value of the password has been encrypted, as shown in Equation (10)." The sentence says the script **checks whether** the value was encrypted. It does not say whether it reports the encrypted case or the unencrypted case.

Table 1 words the rule the same way: "check this sensitive data has been encrypted". The antipattern, per Karwin [27] (the *SQL Antipatterns* book that defines Readable-Password), is storing or comparing passwords in plain, readable form.

The equation:

```text
(10)  T = { s | s ∈ find(".*password = .*")
              ∧ ∃⟨f, x⟩ ( ⟨f, x⟩ ∈ getDefSet(s)
                          ∧ x is at the position after "password ="
                          ∧ f invokes an encryption API ) }
```

and the sentence right before it says that the set of instances of the antipattern is described in Equation (10), so `T` is meant to be the set of **antipattern instances**.

### Reading it literally

* `find(".*password = .*")` gives all silicas with a password comparison.
* `⟨f, x⟩ ∈ getDefSet(s)` with `x` at the position after `password =` selects the external value being compared with the password column.
* `f invokes an encryption API` says that value was produced by an encryption call.

So `T` as printed = "password comparisons whose compared value **is** produced by an encryption API". That is the set of **good** cases.

### What it most likely should say

The logically consistent version negates the last condition:

```text
T = { s | s ∈ find(".*password = .*")
          ∧ ∃⟨f, x⟩ ( ⟨f, x⟩ ∈ getDefSet(s)
                      ∧ x is at the position after "password ="
                      ∧ ¬( f invokes an encryption API ) ) }
```

meaning "there is a value compared with the password column whose definition is **not** an encryption call". A stricter alternative would require that **no** definition point of that value is an encryption call. The paper does not say which variant the script uses. With the ∃ form, one unencrypted path is enough to report.

### Practical note for the earlier table in your document

In the answer about `getDefSet`, the row for Readable-Password describes the equation literally ("is `x` right after `password =`, and does `f` call an encryption API?"). That describes the **check**, which is right as a description of the equation, but the antipattern is reported when that check fails, not when it passes. Keep this in mind when you summarize.

### Two further caveats (my inference, not from the paper)

* If a password is **hard-coded** into the SQL, there is no placeholder and `getDefSet` has no matching pair. The existential form (with or without negation) would then not fire. The paper does not discuss this case.
* What counts as an "encryption API" must be defined by the script builder, as with the tainted-API list in Vulnerable-Query. Hashing and encryption APIs differ, and the paper does not say which methods are included.

### Why this does not threaten the paper's results

Table 3 reports 53 true positives and 0 false positives for Readable-Password, in 8 apps, and the authors inspected each reported instance manually (Section 6.1.1). If the script had really reported the encrypted cases, a manual inspection would have found them to be false positives. The clean result suggests the **implemented** detector has the right polarity and that the issue is in the printed equation. It is still just an inference, and the public implementation at `https://github.com/USC-SQL/SAND` would settle it.

</details> 

```
(10)  T = {s | s ∈ find(".*password = .*")
              ∧ ∃⟨f, x⟩(⟨f, x⟩ ∈ getDefSet(s)
                ∧ x is at the position after "password ="
                ∧ f invokes an encryption API)}
```

## 6 EVALUATION

To assess the effectiveness of SAND for SQL antipattern detection, we evaluated whether SAND can support a wide range of SQL antipattern detection tasks with concise scripts and good detection results. To assess the efficiency of SAND, we measured the time needed for the SAND detectors to run. We answered three research questions:

- **RQ1:** What is the accuracy of the SAND detectors?
- **RQ2:** How fast are the SAND detectors?
- **RQ3:** What is the complexity of the detection scripts?

In order to measure the detection accuracy and speed, we ran the detectors on a set of subject apps. The subject pool contained 1,000 different marketplace Android applications. To ensure diversity in the subject pool, we selected apps that were: (1) downloaded frequently; (2) designed with different functional purposes (so that they covered different kinds of local database usage); (3) varied in terms of the amount of code. We identified potential subjects from the Google Play app store [19], which is the dominant app store where Android users download their apps. For each of the 34 categories defined by the store, we downloaded the top-ranked apps in the category and confirmed that the apps worked with Soot. After obtaining 1,000 subject apps through this process, we computed the amount of code that they had. The results showed that 16% of these apps had less than 10K bytecodes, 48% of them had bytecode counts between 10K and 100K, and 36% of them had more than 100K bytecodes. These numbers suggested that the apps were varied in terms of the size of app code.

### 6.1 RQ1: Detection Accuracy

#### 6.1.1 Protocol

To answer RQ1, we focused on the true-positives and false-positives that the SAND detectors and existing techniques found in the subject apps. A detected instance is considered to be a true-positive if the instance conformed to the definition of the corresponding SQL antipattern. For instance, Unnecessary-Column-Retrieval defines an instance to be a database column being read without being used. A detected instance is considered to be a false-positive if all the read columns have been used. For each instance of a SQL antipattern detected, we decompiled the app and inspected the code of the methods in the call chain related to the detected instance so as to determine if the instance is a true-positive or false-positive. From the results of this analysis, we calculated the precision.

We were not able to obtain the number of false-negatives nor compute the recall. This is because different from calculating precision, calculating recall requires to analyze all of the bytecode to build the ground truth, instead of only examining the related code of the detected instances. It is extraordinarily difficult to accurately and manually analyze all of the bytecode for the large set of subject apps to build the ground truth.

As a baseline, we compared the accuracy of the SAND detectors against the original detector techniques defined in the literature. However, many of the original techniques did not make their tools available or targeted different programming languages (Ruby, PHP, Java, etc) and platforms. To address this issue, we modified SAND's underlying analyses to match the assumptions that the original techniques made about the characteristics of the database access code. For example, some SQL antipatterns detectors assumed that the SQL statements were defined as hard-coded strings or that there was a one-to-one mapping from the API to the SQL statement. We configured SAND as needed and ran these modified detectors on the same set of subject apps and compared the detection results with the full-featured SAND detectors. In this way, we were able to evaluate the value of the SAND design of the abstractions on the detection accuracy.
<!-- TODO: Can you please explain the #DB points column and the # Apps column in table 3 please.I understand the columns of TP vs FP. I understand one side of the / is the TP and the other side is the FP. But in columns #DB points and # Apps I don't understand the /  -->
<details style="color:blue;">

<summary>
In Depth --- Reading the "# DB points" and "# Apps" columns of Table 3: the same TP/FP split, but counting distinct interaction points and distinct apps instead of instances
</summary>
<p style="color:red;">
Q: In Table 3, what do the "# DB points" and "# Apps" columns mean, and what does the "/" in them separate?
</p>

**Short answer.** The "/" means the same thing in all three SAND columns: **left of the slash = the true-positive side, right of the slash = the false-positive side**. What changes is *what is being counted*:

| Column | What is counted | Left of "/" | Right of "/" |
|--------|-----------------|-------------|--------------|
| # TPs/FPs (SAND) | **Detected instances** of the antipattern | Instances judged true positives | Instances judged false positives |
| # DB points | **Distinct database interaction points** (the `p` of the silicas, i.e. the API call sites) involved in those instances | Distinct points involved in the true-positive instances | Distinct points involved in the false-positive instances |
| # Apps | **Distinct apps** (out of the 1,000) that contain those instances | Apps containing at least one true positive | Apps containing at least one false positive |

This is what Section 6.1.2 says in one sentence: "The table also lists the number of distinct database interaction points associated with these TPs and FPs and the number of apps that contain these TPs and FPs."

### Why instances and DB points can differ: what one "instance" is

Recall from Section 5 that an instance is either **one silica** or a **pair of silicas**:

| Kind of detector | Instance is | Antipatterns |
|------------------|-------------|--------------|
| Single-silica | One silica `s` (one interaction point) | UW, VQ, PQ, UCR, URR, UQ, RP |
| Pair-based | A pair ⟨s1, s2⟩ of two silicas | MPP, MSP, LJ, NC |

* For single-silica antipatterns, **one instance = one interaction point**, so the first two columns are identical. You can see that in the table: UW 990/990, VQ 2,398/2,398, PQ 1,748/1,748, UCR 2,939/2,939 (and 18/18 on the FP side), URR 108/108, UQ 1,517/1,517, RP 53/53.
* For pair-based antipatterns, an instance involves **two** points, and the same point can take part in many pairs. So the numbers differ:

| Antipattern | Instances (TPs) | Distinct DB points (TPs) | What it tells you |
|-------------|-----------------|--------------------------|-------------------|
| MPP | 262 | 156 | Fewer points than pairs: points are reused across pairs |
| MSP | 8,696 | 508 | Many queries that can each follow many others, so pairs multiply |
| NC | 5,961 | 1,144 | Same effect |
| LJ | 111 | 173 | More points than pairs, because each pair brings two points and only some are shared |

A way to see why pairs multiply: if 10 similar select queries can all execute one after another, that is up to 45 pairs but only 10 interaction points. The point count is the better measure of "how many places in the code are affected", and the instance count is the better measure of "how many times the rule fired".

### A sanity check that the false-positive side works the same way

Not-Caching has 4 false-positive pairs and **8** distinct points on the FP side (4 pairs × 2 points each, with no sharing). Single-silica rows behave the other way: UCR has 18 FPs and 18 points.

### Reading the "# Apps" column

* "151/0" for UW means 151 apps contain at least one true Unbatched-Writes instance and **0** apps contain a false one.
* "270/6" for UCR means 270 apps contain at least one true instance and 6 apps contain at least one false instance.
* The two sides of the slash are **not a partition of apps**. An app can appear on both sides (it may have true and false instances), so you cannot add them up to get a number of apps.
* The column also cannot be summed **down** the rows. The TP side adds up to 1,186, but only 383 apps in total contain at least one antipattern (Section 6.1.3, 38% of the 1,000 apps). The same app is counted once per antipattern it contains, so affected apps contain about three different antipatterns on average (1,186 / 383, my calculation).

### What you can read out of these columns for your summary

* **Concentration:** MSP has 8,696 true instances but only 21 apps and 508 points. So a small number of apps account for a very large number of pairs (my inference from the ratios). UQ, by contrast, is the most widespread: 319 apps, nearly a third of the whole benchmark.
* **Precision is only reported at the instance level.** The 99.4% to 100% range in the paper is computed from the first column. If you compute the same ratio on distinct points, MSP is 508 true points against 32 false ones, about 94% (my calculation), because its false positives are spread over relatively many points compared with how heavily the true instances are duplicated through pairs. The paper does not report this view, so it is only a way of looking at the table, not a claim by the authors.
* **The false positives are localized:** MSP's 48 false instances come from a single app, NC's 4 from 4 apps, and UCR's 18 from 6 apps.

### Two other details about the table

* **"# TPs/FPs (Modified)"** is the same instance count for the restricted versions of the detectors (the ones configured with the assumptions of the original techniques, see Section 6.1.1). It has no points or apps breakdown. "N/A" marks antipatterns whose original technique made no assumption about how SQL is built, so there is nothing to compare.
* **An apparent inconsistency to be aware of (my arithmetic):** Section 4.1.1 says that "among 13,418 different database interaction points associated with the detected instances", 44% had a placeholder. But summing the "# DB points" column of Table 3 gives 11,734 on the TP side and 58 on the FP side, about 11,800 in total. The number of **distinct** points over all antipatterns cannot exceed this sum, and in fact should be lower, since the same point can be flagged by several antipatterns (for example, VQ and PQ both look at every silica). The 13,418 may count something slightly different, and the paper does not explain it, so do not rely on the two figures together without checking.

</details>

**Table 3: Analysis results**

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

#### 6.1.2 Result

The detection results are summarized in Table 3. For each SQL antipattern, this table provides the number of detected SAND detectors and the modified versions. If the original detector techniques for a SQL antipattern did not make assumptions about how SQL statements are constructed, we marked "N/A" in the column, as there would be no difference in detection accuracy. The table also lists the number of distinct database interaction points associated with these TPs and FPs and the number of apps that contain these TPs and FPs.

#### 6.1.3 Discussion

Overall, the SAND's detection precision ranged from 99.4% to 100%. In total, 383 out of the 1,000 subjects contained at least one SQL antipattern. These results demonstrate SAND's effectiveness in accurately detecting SQL antipatterns.

In addition to showing the accuracy of the SAND based detectors, the results also show the usefulness of the design of the analyses that underpin the SAND abstractions. This can be seen in the significantly better detection results the full-featured detectors had versus the implementations representing the original detector analyses. For example, the full-featured SAND detector identified 262 instances of Not-Merging-Projection-Predicates. The original defined version assumed all queries would be hard-coded strings [40], and only identified 54 instances (almost 80% less). The reason for the good performance of the full-featured SAND detectors is that the abstractions were well designed and can handle the complex database access code in mobile apps. The statistics we collected based on the subject apps showed that 94% of the database interaction points associated with the detected instances were inter-procedural and had an average of 4 methods involved in the call chain. In addition, only 13% of detected database interaction points have the entire SQL statement hard coded as a raw string. In most cases, the full-featured detectors performed significantly better. The only exception to this was Unbatched-Writes. This was due to the fact that the rule only needed to know whether a database write was performed when it reasoned about SQL statements [39]. In Android SQLite, usually it is sufficient to analyze the signature of the API to determine whether the API issues a database write or not. Therefore, even if the original version of the detector could not analyze raw-string SQL statements, it did not identify fewer instances.

To better understand the limitations of SAND, we investigated cases where the precision was less than 100%. We found that these false-positives were due to two limitations of SAND's underlying techniques. The first limitation is that SAND does not model inter-callback control-flow and inter-callback data-flow relationships. SAND treats each event handler callback and lifecycle callback as an entry point of the AUT and assumes that the callbacks are independent of each other. As a result of this, the detectors could not trace data that was used in another lifecycle method, which led to false-positives while detecting Unnecessary-Column-Retrieval. Analyzing relationships between callbacks is still an open problem in program analysis. Existing research efforts focus on determining the execution orders between GUI-related callbacks [63, 64], constructing callback summaries based on Android API methods [8, 52], or assuming that callbacks can be executed in any arbitrary order [3]. The results of these analyses could be integrated into SAND so as to further improve the detection results. Second, the string analysis that SAND used was safe but imprecise in handling conditional string values. For example, if there was a branch statement that could provide a value of a string, the string analysis considered all the possible branches as feasible. This imprecision ultimately led to several false-positives in detecting Not-Caching and Not-Merging-Selection-Predicates. If the string analysis were to be extended in a way that could eliminate infeasible paths, such false-positives would be eliminated.

### 6.2 RQ2: Analysis Time of the SAND Detectors

To evaluate the speed of the SAND detectors in finding SQL antipatterns, we calculated the execution time of the eleven detectors running on the subject apps. This execution time included the entire detection process from converting the apps' bytecode to conducting various analyses. To validate the contribution of the caching mechanism in improving the execution time of SAND detectors, we ran the detectors on the same set of apps while disabling the caching mechanism. The experiment result showed that the average and median execution time of running all the SAND detectors on one app were 41 seconds and 21 seconds, respectively. For 92% of the apps, all the detection analyses were finished within 60 seconds. When breaking down the total execution time, we found that 42% of the total time (18 seconds on average) was consumed by Soot converting bytecodes, and 14% of the total time (6 seconds on average) was consumed by Violist conducting the string analysis. If the caching mechanism was disabled, the average execution time of running all detectors went up to 289 seconds, seven times longer than the execution time of running the detectors with caching enabled. The median execution time was similar (22 seconds). Taken together these numbers suggest that the SAND detectors were efficient in analyzing modern marketplace mobile apps. The caching mechanism had played an important role in ensuring the efficiency of the SAND detectors. The time consumed by Violist demonstrated that this full power string analysis used by SAND helped the detectors identify more true-positives of various SQL antipatterns (as shown in Section 6.1); but it did not come at the cost of significant runtime overhead.

**Table 4: Statistics of detection scripts**

| Antipattern | # Predicates | LOC | Complexity |
|-------------|-------------|-----|------------|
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

### 6.3 RQ3: Code Complexity of SAND Detectors

To answer RQ3, for each of the SAND detector, we counted the number of predicates needed for specifying the detection rules, the number of lines of Java code (LOC) in the script, and the cyclomatic complexity of the code in the script [42].

The results are summarized in Table 4. The number of predicates ranges from 3 to 7. The LOC of the SAND scripts range from 12 to 74. The mean of the LOC is 32 and the median is 25. Among the 11 scripts, 10/11 of them have less than or near 50 LOC. The detector of Unbounded-Query requires 74 LOC because the detection rules proposed by the technique check several properties on the query itself in order to determine that the query is unbounded [61]. Processing the query string needed around 40 lines of code. In addition to being compact, the code also has low complexity. Studies on cyclomatic complexity suggest different values (10, 15, and 20) as the thresholds between acceptable and complex [42, 60, 65]. As shown in Table 4, 6/11 of the scripts have complexity values within 10; 10/11 of the scripts have complexity values within 15; and all of the scripts have complexity values within 20. These numbers demonstrate that the complexity values of most of the scripts are within or close to the threshold. Although there is one script that exceeds the threshold of 10 and 15, we found that the high complexity is due to the processing code of the query string when detecting Unbounded-Query. If we do not take into account this part of the code when computing the cyclomatic complexity, the complexity value of the Unbounded-Query detector would be 9. Based on these results, the detection rules can be compactly expressed using SAND's abstractions.

## 7 THREATS TO VALIDITY

The effectiveness of SAND in expressing SQL antipattern detection tasks is based on the assumption that the list of SQL antipatterns we used is representative. In order to avoid biases, and maximize the completeness of the list, we used all SQL antipatterns presented in a recent literature survey [37], which followed best practices in literature review [29] to explore the current knowledge about SQL antipatterns.

SAND is extensible, so missed or future SQL antipatterns can be added in the future as long as our vocabulary of abstractions is adequate. Our ability to achieve high precision on all these known rules is encouraging. It serves as evidence that the abstractions are effective and expressive, and also indicates that rules themselves are well defined.

## 8 RELATED WORK

The most similar work to ours is the work by Dasgupta et al. [14]. Their approach provides a set of services that analyze the database applications. Our approach is different from theirs in the following aspects. First, their approach analyzes a subset of application/database relationships that SAND analyzes. The reachability relationships, loops, transactions, etc, which are essential to the detection of many SQL antipatterns, are not provided in their approach. This may due to the lack of the process of distilling application/database relationships from a comprehensive list of SQL antipatterns and detectors in their approach. Second, their approach only handles string concatenation and simple control flow, while ours supports all of the string operations in the Java API and various complex control flow.

There are many approaches that first extract SQL statements from a program, then carry out different kinds of detection or repair on the extracted SQL statements. For example, Nagy et al. proposed searching mechanisms on the SQL statements [48], and proposed analyses to identify code smells in the queries [46, 47]. Guo et al. identified opportunities to repair SQL faults [22, 23]. Vásquez et al. and Li et al. proposed analyses to identify violations of schema constraints [31, 35]. SAND is different from these approaches in two main aspects. First, their approaches cannot model complex string operations and control flow. Second they mainly focus on SQL statements while SAND targets a variety of application/database relationships in addition to the SQL statements.

A variety of program analysis frameworks have been proposed to help people conduct sophisticated program analyses. The aims of these frameworks include but are not limit to symbolic execution [6], refactoring [59], instrumentation [25], detecting privacy leaks [28], and checking design rules [41, 44]. However, these frameworks do not target application-DMBS relationships.

Researchers and practitioners have focused on helping developers detect SQL antipatterns in their applications. One group of detectors relies on dynamic profiling and logging, e.g., [2, 9, 12, 43, 57]. These techniques analyze the logged SQL statements and other useful information to identify the occurrence of certain SQL antipatterns. SAND is a static analysis approach and thus it is different from this group of detectors. Another group of detectors leverages static analyses, e.g., [10, 11, 13, 15, 20, 40, 49, 61]. The difference between SAND and these static detectors is that SAND is an extensible approach and is not tailored towards specific antipatterns.

## 9 CONCLUSIONS

Ensuring proper usage of local database operations is critical for mobile apps. In the paper, we propose a static analysis approach, SAND, to detect SQL antipatterns in mobile apps. SAND features novel abstractions for common forms of application/database interactions, which enables concise and precise specification of the SQL antipatterns that SAND checks for. We evaluated eleven detectors built on top of SAND on a set of 1,000 marketplace Android apps. The detectors finished the analyses in 41 seconds with a detection precision of at least 99%.

## ACKNOWLEDGMENTS

This work was supported, in part, by the Office of Naval Research under grant number N00014-17-1-2896.

## REFERENCES

[1] Alfred V. Aho, Monica S. Lam, Ravi Sethi, and Jeffrey D. Ullman. 2006. Compilers: Principles, Techniques, and Tools (2Nd Edition). Addison-Wesley Longman Publishing Co., Inc., Boston, MA, USA.

[2] N. Arzamasova, M. Schäler, and K. Böhm. 2018. Cleaning Antipatterns in an SQL Query Log. IEEE Transactions on Knowledge and Data Engineering 30, 3 (March 2018), 421–434. https://doi.org/10.1109/TKDE.2017.2772252

[3] Steven Arzt, Siegfried Rasthofer, Christian Fritz, Eric Bodden, Alexandre Bartel, Jacques Klein, Yves Le Traon, Damien Octeau, and Patrick McDaniel. 2014. FlowDroid: Precise Context, Flow, Field, Object-sensitive and Lifecycle-aware Taint Analysis for Android Apps. In Proceedings of the 35th ACM SIGPLAN Conference on Programming Language Design and Implementation (Edinburgh, United Kingdom) (PLDI '14). ACM, New York, NY, USA, 259–269. https://doi.org/10.1145/2594291.2594299

[4] Prithvi Bisht, A Prasad Sistla, and VN Venkatakrishnan. 2010. Automatically preparing safe SQL queries. In International Conference on Financial Cryptography and Data Security. Springer, 272–288.

[5] Prithvi Bisht, A. Prasad Sistla, and V. N. Venkatakrishnan. 2010. TAPS: Automatically Preparing Safe SQL Queries. In Proceedings of the 17th ACM Conference on Computer and Communications Security (Chicago, Illinois, USA) (CCS '10). ACM, New York, NY, USA, 645–647. https://doi.org/10.1145/1866307.1866384

[6] Bernd Burgstaller, Bernhard Scholz, and Johann Blieberger. 2012. A symbolic analysis framework for static analysis of imperative programming languages. Journal of Systems and Software 85, 6 (2012), 1418–1439.

[7] Wei Cao and Dennis Shasha. 2013. AppSleuth: a tool for database tuning at the application level. In Proceedings of the 16th International Conference on Extending Database Technology. ACM, 589–600.

[8] Yinzhi Cao, Yanick Fratantonio, Antonio Bianchi, Manuel Egele, Christopher Kruegel, Giovanni Vigna, and Yan Chen. 2015. EdgeMiner: Automatically Detecting Implicit Control Flow Transitions through the Android Framework. In 22nd Annual Network and Distributed System Security Symposium, NDSS 2015, San Diego, California, USA, February 8-11, 2015. The Internet Society.

[9] Surajit Chaudhuri, Vivek Narasayya, and Manoj Syamala. 2007. Bridging the Application and DBMS Profiling Divide for Database Application Developers. In VLDB. Very Large Data Bases Endowment Inc.

[10] Tse-Hsun Chen, Weiyi Shang, Ahmed E Hassan, Mohamed Nasser, and Parminder Flora. 2016. CacheOptimizer: Helping developers configure caching frameworks for Hibernate-based database-centric web applications. In Proceedings of the 2016 24th ACM SIGSOFT International Symposium on Foundations of Software Engineering. ACM, 666–677.

[11] Tse-Hsun Chen, Weiyi Shang, Zhen Ming Jiang, Ahmed E. Hassan, Mohamed Nasser, and Parminder Flora. 2014. Detecting Performance Anti-patterns for Applications Developed Using Object-relational Mapping. In Proceedings of the 36th International Conference on Software Engineering (Hyderabad, India) (ICSE 2014). ACM, New York, NY, USA, 1001–1012. https://doi.org/10.1145/2568225.2568259

[12] T. H. Chen, W. Shang, Z. M. Jiang, A. E. Hassan, M. Nasser, and P. Flora. 2016. Finding and Evaluating the Performance Impact of Redundant Data Access for Applications that are Developed Using Object-Relational Mapping Frameworks. IEEE Transactions on Software Engineering 42, 12 (Dec 2016), 1148–1161. https://doi.org/10.1109/TSE.2016.2553039

[13] Alvin Cheung, Armando Solar-Lezama, and Samuel Madden. 2013. Optimizing Database-backed Applications with Query Synthesis. In Proceedings of the 34th ACM SIGPLAN Conference on Programming Language Design and Implementation (Seattle, Washington, USA) (PLDI '13). ACM, New York, NY, USA, 3–14. https://doi.org/10.1145/2491956.2462180

[14] Arjun Dasgupta, Vivek Narasayya, and Manoj Syamala. 2009. A Static Analysis Framework for Database Applications. In Proceedings of the 2009 IEEE International Conference on Data Engineering (ICDE '09). IEEE Computer Society, Washington, DC, USA, 1403–1414. https://doi.org/10.1109/ICDE.2009.98

[15] K. Venkatesh Emani, Tejas Deshpande, Karthik Ramachandra, and S. Sudarshan. 2017. DBridge: Translating Imperative Code to SQL. In Proceedings of the 2017 ACM International Conference on Management of Data (Chicago, Illinois, USA) (SIGMOD '17). ACM, New York, NY, USA, 1663–1666. https://doi.org/10.1145/3035918.3058747

[16] Jeanne Ferrante, Karl J. Ottenstein, and Joe D. Warren. 1987. The Program Dependence Graph and Its Use in Optimization. ACM Trans. Program. Lang. Syst. 9, 3 (July 1987), 319–349. https://doi.org/10.1145/24039.24041

[17] Github. 2020. RAT-TRAP: A Tool of Automated Optimization of Resource Inefficient Database Writes for Mobile Applications. https://github.com/USC-SQL/RAT-TRAP.

[18] Google. 2019. Android SQLite Documentation. https://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.html.

[19] Google. 2019. Gooogle Play App Store. https://play.google.com/store/apps.

[20] Carl Gould, Zhendong Su, and Premkumar Devanbu. 2004. JDBC Checker: A Static Analysis Tool for SQL/JDBC Applications. In Proceedings of the 26th International Conference on Software Engineering (ICSE '04). IEEE Computer Society, Washington, DC, USA, 697–698.

[21] Chaorong Guo, Jian Zhang, Jun Yan, Zhiqiang Zhang, and Yanli Zhang. 2013. Characterizing and detecting resource leaks in Android applications. In Automated Software Engineering (ASE), 2013 IEEE/ACM 28th International Conference on. 389–398. https://doi.org/10.1109/ASE.2013.6693097

[22] Y. Guo. 2017. Localizing and Fixing Faults in SQL Predicates. In 2017 IEEE International Conference on Software Testing, Verification and Validation (ICST). 555–556. https://doi.org/10.1109/ICST.2017.72

[23] Y. Guo, N. Li, J. Offutt, and A. Motro. 2018. Automatically Repairing SQL Faults. In 2018 IEEE International Conference on Software Quality, Reliability and Security (QRS). 500–511. https://doi.org/10.1109/QRS.2018.00063

[24] William G. J. Halfond and Alessandro Orso. 2006. Preventing SQL Injection Attacks Using AMNESIA. In Proceedings of the 28th International Conference on Software Engineering (Shanghai, China) (ICSE '06). ACM, New York, NY, USA, 795–798. https://doi.org/10.1145/1134285.1134416

[25] Shuai Hao, Ding Li, William G. J. Halfond, and Ramesh Govindan. 2013. SIF: A Selective Instrumentation Framework for Mobile Applications. In Proceedings of the 11th International Conference on Mobile Systems, Applications and Services (MobiSys).

[26] Roee Hay, Omer Tripp, and Marco Pistoia. 2015. Dynamic Detection of Inter-application Communication Vulnerabilities in Android. In Proceedings of the 2015 International Symposium on Software Testing and Analysis (Baltimore, MD, USA) (ISSTA 2015). ACM, 118–128.

[27] Bill Karwin. 2010. SQL Antipatterns: Avoiding the Pitfalls of Database Programming (1st ed.). Pragmatic Bookshelf.

[28] Jinyung Kim, Yongho Yoon, and Kwangkeun Yi. 2012. SCANDAL: Static Analyzer for Detecting Privacy Leaks in Android Applications.

[29] Barbara Kitchenham. 2004. Procedures for Performing Systematic Reviews. 33 (08 2004).

[30] Patrick Lam, Eric Bodden, Ondrej Lhoták, and Laurie Hendren. 2011. The Soot framework for Java program analysis: a retrospective. In Cetus Users and Compiler Infastructure Workshop (CETUS 2011).

[31] B. Li, D. Poshyvanyk, and M. Grechanik. 2017. Automatically Detecting Integrity Violations in Database-Centric Applications. In 2017 IEEE/ACM 25th International Conference on Program Comprehension (ICPC). 251–262. https://doi.org/10.1109/ICPC.2017.37

[32] Ding Li, Shuai Hao, Jiaping Gui, and William G.J. Halfond. 2014. An Empirical Study of the Energy Consumption of Android Applications. In Proceedings of the International Conference on Software Maintenance and Evolution (ICSME).

[33] Ding Li, Yingjun Lyu, Mian Wan, and William G. J. Halfond. 2015. String Analysis for Java and Android Applications. In Proceedings of the 2015 10th Joint Meeting on Foundations of Software Engineering (Bergamo, Italy) (ESEC/FSE 2015). ACM, New York, NY, USA, 661–672. https://doi.org/10.1145/2786805.2786879

[34] Mario Linares-Vásquez, Gabriele Bavota, Carlos Bernal-Cárdenas, Rocco Oliveto, Massimiliano Di Penta, and Denys Poshyvanyk. 2014. Mining energy-greedy API usage patterns in Android apps: an empirical study. In Proceedings of the 11th Working Conference on Mining Software Repositories (MSR).

[35] Mario Linares-Vásquez, Boyang Li, Christopher Vendome, and Denys Poshyvanyk. 2016. Documenting Database Usages and Schema Constraints in Database-Centric Applications. In Proceedings of the 25th International Symposium on Software Testing and Analysis (Saarbrücken, Germany) (ISSTA 2016). Association for Computing Machinery, New York, NY, USA, 270–281. https://doi.org/10.1145/2931037.2931072

[36] V. Benjamin Livshits and Monica S. Lam. 2005. Finding Security Vulnerabilities in Java Applications with Static Analysis. In Proceedings of the 14th Conference on USENIX Security Symposium - Volume 14 (Baltimore, MD) (SSYM'05). USENIX Association, Berkeley, CA, USA, 18–18.

[37] Y. Lyu, A. Alotaibi, and W. G. J. Halfond. 2019. Quantifying the Performance Impact of SQL Antipatterns on Mobile Applications. In 2019 IEEE International Conference on Software Maintenance and Evolution (ICSME). 53–64.

[38] Yingjun Lyu, Jiaping Gui, Mian Wan, and William G. J. Halfond. 2017. An Empirical Study of Local Database Usage in Android Applications. In 2017 IEEE International Conference on Software Maintenance and Evolution (ICSME). 444–455. https://doi.org/10.1109/ICSME.2017.75

[39] Yingjun Lyu, Ding Li, and William G. J. Halfond. 2018. Remove RATs from Your Code: Automated Optimization of Resource Inefficient Database Writes for Mobile Applications. In Proceedings of the 27th ACM SIGSOFT International Symposium on Software Testing and Analysis (Amsterdam, Netherlands) (ISSTA 2018). ACM, New York, NY, USA, 310–321. https://doi.org/10.1145/3213846.3213865

[40] A. Manjhi, C. Garrod, B. M. Maggs, T. C. Mowry, and A. Tomasic. 2009. Holistic Query Transformations for Dynamic Web Applications. In 2009 IEEE 25th International Conference on Data Engineering. 1175–1178. https://doi.org/10.1109/ICDE.2009.194

[41] Michael Martin, Benjamin Livshits, and Monica S. Lam. 2005. Finding Application Errors and Security Flaws Using PQL: A Program Query Language. In Proceedings of the 20th Annual ACM SIGPLAN Conference on Object-oriented Programming, Systems, Languages, and Applications (San Diego, CA, USA) (OOPSLA '05). ACM, New York, NY, USA, 365–383. https://doi.org/10.1145/1094811.1094840

[42] Thomas J McCabe. 1976. A complexity measure. IEEE Transactions on software Engineering 4 (1976), 308–320.

[43] Phil Mcminn, Chris J. Wright, and Gregory M. Kapfhammer. 2015. The Effectiveness of Test Coverage Criteria for Relational Database Schema Integrity Constraints. ACM Trans. Softw. Eng. Methodol. 25, 1, Article 8 (Dec. 2015), 49 pages. https://doi.org/10.1145/2818639

[44] Clint Morgan, Kris De Volder, and Eric Wohlstadter. 2007. A Static Aspect Language for Checking Design Rules. In Proceedings of the 6th International Conference on Aspect-oriented Software Development (Vancouver, British Columbia, Canada) (AOSD '07). ACM, New York, NY, USA, 63–72. https://doi.org/10.1145/1218563.1218571

[45] Steven S. Muchnick. 1997. Advanced Compiler Design Implementation. Morgan Kaufmann.

[46] C. Nagy and A. Cleve. 2017. A Static Code Smell Detector for SQL Queries Embedded in Java Code. In 2017 IEEE 17th International Working Conference on Source Code Analysis and Manipulation (SCAM). 147–152. https://doi.org/10.1109/SCAM.2017.19

[47] C. Nagy and A. Cleve. 2018. SQLInspect: A Static Analyzer to Inspect Database Usage in Java Applications. In 2018 IEEE/ACM 40th International Conference on Software Engineering: Companion (ICSE-Companion). 93–96.

[48] C. Nagy, L. Meurice, and A. Cleve. 2015. Where was this SQL query executed? a static concept location approach. In 2015 IEEE 22nd International Conference on Software Analysis, Evolution, and Reengineering (SANER). 580–584. https://doi.org/10.1109/SANER.2015.7081881

[49] Oswaldo Olivo, Isil Dillig, and Calvin Lin. 2015. Detecting and Exploiting Second Order Denial-of-Service Vulnerabilities in Web Applications. In Proceedings of the 22Nd ACM SIGSAC Conference on Computer and Communications Security (Denver, Colorado, USA) (CCS '15). ACM, New York, NY, USA, 616–628. https://doi.org/10.1145/2810103.2813680

[50] Stack Overflow. 2018. 2018 Survey of StackOverflow. https://insights.stackoverflow.com/survey/2018.

[51] Abhinav Pathak, Abhilash Jindal, Y Charlie Hu, and Samuel P Midkiff. 2012. What is keeping my phone awake?: characterizing and detecting no-sleep energy bugs in smartphone apps. In MobiSys.

[52] Danilo Dominguez Perez and Wei Le. 2017. Generating Predicate Callback Summaries for the Android Framework. In Proceedings of the 4th International Conference on Mobile Software Engineering and Systems (Buenos Aires, Argentina) (MOBILESoft '17). IEEE Press, 68–78. https://doi.org/10.1109/MOBILESoft.2017.28

[53] Siegfried Rasthofer, Steven Arzt, and Eric Bodden. 2014. A Machine-learning Approach for Classifying and Categorizing Android Sources and Sinks. In Proceedings of the 21th Annual Network and Distributed System Security Symposium (NDSS'14). San Diego, CA.

[54] Thomas Reps, Susan Horwitz, and Mooly Sagiv. 1995. Precise Interprocedural Dataflow Analysis via Graph Reachability. In Proceedings of the 22nd ACM SIGPLAN-SIGACT Symposium on Principles of Programming Languages (San Francisco, California, USA) (POPL '95). Association for Computing Machinery, New York, NY, USA, 49–61. https://doi.org/10.1145/199448.199462

[55] Ziv Scully and Adam Chlipala. 2017. A program optimization for automatic database result caching. ACM SIGPLAN Notices 52, 1 (2017), 271–284.

[56] Tushar Sharma, Marios Fragkoulis, Stamatia Rizou, Magiel Bruntink, and Diomidis Spinellis. 2018. Smelly Relations: Measuring and Understanding Database Schema Quality. (2018).

[57] Juan M. Tamayo, Alex Aiken, Nathan Bronson, and Mooly Sagiv. 2012. Understanding the Behavior of Database Operations Under Program Control. In Proceedings of the ACM International Conference on Object Oriented Programming Systems Languages and Applications (Tucson, Arizona, USA) (OOPSLA '12). ACM, New York, NY, USA, 983–996. https://doi.org/10.1145/2384616.2384688

[58] Tobias. 2017. JSQLParser. https://github.com/JSQLParser/JSqlParser.

[59] Mathieu Verbaere, Ran Ettinger, and Oege de Moor. 2006. JunGL: A Scripting Language for Refactoring. In Proceedings of the 28th International Conference on Software Engineering (Shanghai, China) (ICSE '06). ACM, New York, NY, USA, 172–181. https://doi.org/10.1145/1134285.1134311

[60] Arthur Henry Watson, Dolores R Wallace, and Thomas J McCabe. 1996. Structured testing: A testing methodology using the cyclomatic complexity metric. Vol. 500. US Department of Commerce, Technology Administration, National Institute of ....

[61] Cong Yan, Alvin Cheung, Junwen Yang, and Shan Lu. 2017. Understanding Database Performance Inefficiencies in Real-world Web Applications. In Proceedings of the 2017 ACM on Conference on Information and Knowledge Management (Singapore, Singapore) (CIKM '17). ACM, New York, NY, USA, 1299–1308. https://doi.org/10.1145/3132847.3132954

[62] Junwen Yang, Cong Yan, Chengcheng Wan, Shan Lu, and Alvin Cheung. 2019. View-centric Performance Optimization for Database-backed Web Applications. In Proceedings of the 41st International Conference on Software Engineering (Montreal, Quebec, Canada) (ICSE '19). IEEE Press, Piscataway, NJ, USA, 994–1004. https://doi.org/10.1109/ICSE.2019.00104

[63] Shengqian Yang, Haowei Wu, Hailong Zhang, Yan Wang, Chandrasekar Swaminathan, Dacong Yan, and Atanas Rountev. 2018. Static Window Transition Graphs for Android. Automated Software Engg. 25, 4 (Dec. 2018), 833–873.

[64] Shengqian Yang, Dacong Yan, Haowei Wu, Yan Wang, and Atanas Rountev. 2015. Static Control-Flow Analysis of User-Driven Callbacks in Android Applications. In Proceedings of the 37th International Conference on Software Engineering - Volume 1 (Florence, Italy) (ICSE '15). IEEE Press, 89–99.

[65] Sheng Yu and Shijie Zhou. 2010. A survey on metric of software complexity. In 2010 2nd IEEE International Conference on Information Management and Engineering. IEEE, 352–356.

[66] Mu Zhang and Heng Yin. 2014. AppSealer: Automatic Generation of Vulnerability-Specific Patches for Preventing Component Hijacking Attacks in Android Applications. In Proceedings of the 21th Annual Network and Distributed System Security Symposium (NDSS'14). San Diego, CA.
