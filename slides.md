---
# try also 'default' to start simple
theme: seriph
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: https://cover.sli.dev
# some information about your slides (markdown enabled)
title: CST 363
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
# transition: slide-left
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
---

# Midterm Review

CST 363


---


## Exam Questions


- Questions about material covered in lectures, assigned reading and quizzes.
- Questions asking you to write SQL
  - writing parts of queries (mostly)
  - writing parts of schemas

- Can bring three physical page 8.5 x 11 (both sides) or a 6 page Google Doc 
  - (You will submit this as a lab)


---


## Relational Model



![](/images/relational-model.png){class="w-150"}





---


## DDL (Data Definition)

<div class="p-5">

```sql
CREATE TABLE employees (
   id          INTEGER,
   name        TEXT,
   job_role    VARCHAR(50),
   age         INTEGER
);
```

<br>

```sql
-- specifying all attribute values
INSERT INTO employees VALUES (101, 'John', 'developer', 25);


-- specifying selected attribute values
INSERT INTO employees (id, name) VALUES (102, 'Smith');
```

</div>


---

## Primary Key Constraints

<div class="p-5">


- Max 1 primary key
- Cannot be NULL
- FK constraints are only applicable to PKs* in referenced table

```sql
-- PK constraint for one attribute
CREATE TABLE teams (
   employee_id INTEGER PRIMARY KEY,
   ...
);
```

```sql
-- PK constraint for multiple attributes
CREATE TABLE teams (
   employee_id     INTEGER,
   proj_name       VARCHAR(100),
   PRIMARY KEY (employee_id, proj_name)
);
```


*Unique Key (UNIQUE constraint)


</div>


---


## Foreign Key Constraints

<div class="p-5">


- For tables R and S, 
  - R.sid → S.id : R.sid is a FK referencing PK id in S


```sql
CREATE TABLE teams (
   employee_id INTEGER,
   proj_name VARCHAR(100),
   PRIMARY KEY (employee_id, proj_name),
   FOREIGN KEY (employee_id) REFERENCES employees (id),
   FOREIGN KEY (proj_name) REFERENCES projects (name)
);
```


</div>



---

## Check Constraints


<div class="p-5">


- specifies that values in a column (or across columns in a single row) must satisfy a Boolean condition (expression that evaluates to TRUE).
- applies within one table and is evaluated per row when data is inserted or updated
- enforces data integrity

```sql
CREATE TABLE teams (
   employee_id INTEGER,
   hours INTEGER CHECK (hours > 0)
);
```

</div>


---

## SELECT clause

<div class="p-5">


- wildcard $*$ --- include all attributes
- `expr BETWEEN <lower> AND <upper>` ---  basic value range conditions
- `SELECT DISTINCT` --- remove duplicates

```sql
SELECT *
FROM countries
WHERE (continent = 'Asia' OR continent = 'Europe')
   AND (population BETWEEN 500 AND 600);
```

</div>


---


## WHERE clause

<div class="p-5">



- Used to filter rows before grouping or aggregation.
- IS (NOT) NULL checks for null values
- NULL IS NULL → true
- NULL = NULL or NULL <> NULL → unknown (not true)
- (NOT) LIKE for pattern matching
  - _ matches one character
  - % matches zero or more characters

</div>


---

## Nulls

<div class="p-5">


- What is 5 + null?
- What is 5 * null?

```sql
SELECT * FROM temp WHERE b = 2;
```

```sql
SELECT COUNT(b) FROM temp;
```



![](/images/table1.png){class="w-40"}



</div>

---

## Simple SQL Queries: Examples

<div class="p-5">


- what are the birth dates of all patients?
- show all data for the patient with ID 234
- show all data for patients whose last name starts with "J"
- show all data for patients in ward 6 or 3



![](/images/table2.png){class="w-120"}




</div>

<!--

-- what is the smallest ward number?
SELECT MIN(ward) FROM patient;

-- what are the unique ward numbers?
SELECT DISTINCT ward FROM patient;

-- how many female patients?
SELECT COUNT(*) FROM patient WHERE sex = 'F';

-- what are the ward, sex values that appear in the data?
SELECT ward, sex FROM patient ORDER BY ward, sex;

-->



---



## Inner Joins


Explicit version


```sql
SELECT name, course_id
FROM instructor
INNER JOIN teaches
ON instructor.ID = teaches.ID;
```


Natural version



```sql
SELECT ID, course_id
FROM instructor
NATURAL JOIN teaches;
```

```sql
SELECT name, building, room_number
FROM teaches
NATURAL JOIN section
NATURAL JOIN instructor;
```


---


## How joins work


<div class="grid grid-cols-2 gap-8">

<div>

<br>

<v-click>

![](/images/inst_course.png){class="w-80"}

</v-click>


<v-click>


```sql
SELECT i.name, c.course
FROM instructor i
INNER JOIN course c ON i.id = c.id;
```

</v-click>

<br>

<v-click>


<div class="pl-6">

1. Cartesian product
2. Selection (σ)
3. Projection (π)


</div>


</v-click>



</div>

<div>

<v-click>

<br><br><br>

![](/images/join1.png){class="w-70"}
</v-click>


</div>

</div>


<!-- 

* Use the three-step relational algebra story:

  1. Cartesian product (all combinations)
  2. Selection σ (apply join predicate)
  3. Projection π (choose output columns)
* Walk the audience through the diagram: first big combined table, then highlight only matching id rows, then output just name/course.
* Practical caution: in real schemas, you join on meaningful keys (e.g., `course.instructor_id = instructor.id`), not “same-named id” unless that’s truly the relationship.

 -->





---


## Explicit vs. Natural joins


<div class="grid grid-cols-2 gap-8">

<div>

**Explicit**

```sql
SELECT _________
FROM t1
INNER JOIN t2 on ____________
WHERE _________;
```

<br>

**Natural**

```sql
SELECT _________
FROM t1 
NATURAL JOIN t2
WHERE _________;
```


</div>


<div>

**Explicit**


```sql
SELECT name
FROM student
INNER JOIN takes ON student.ID = takes.ID
WHERE year = 2016;
```

<br>

**Natural**

```sql
SELECT name
FROM student
NATURAL JOIN takes
WHERE year = 2016;
```


</div>

</div>


---


## Exercise: LEFT OUTER JOIN


```sql
SELECT s.id, s.name, t.course, t.time
FROM student s
LEFT JOIN takes t  ON s.id = t.id;
```


---

## What does the FULL OUTER JOIN do?

<div class="p-5">


<div class="grid grid-cols-4 gap-8">

<div>



<CsvTable
src="/data/t1.csv"
caption="t1"
:max-rows="12"
max-height="45vh"
cell-max-width="36ch"
/>

</div>

<div>


<CsvTable
src="/data/t2.csv"
caption="t2"
:max-rows="12"
max-height="45vh"
cell-max-width="36ch"
/>

</div>


<div></div>

<div></div>

</div>


<br>


<div class="grid grid-cols-2 gap-8">

<div>

```sql
SELECT t1.a, t1.b, t2.c
FROM t1
FULL JOIN t2 ON t1.b = t2.b;
```

</div>
<div></div>
</div>

<br>

<CsvTable
src="/data/t3.csv"
caption="t3"
:max-rows="12"
max-height="45vh"
cell-max-width="36ch"
/>


</div>

---


## Aggregation

<div class="p-5">


<div class="grid grid-cols-2 gap-8">


<div>

```
instructor (ID, name, dept_name, salary)
course (course_id, title, dept_name, credits)
```

</div>

<div></div>

</div>


<br>


- What is the average salary of instructors?
- What is the minimum salary of instructors?
- How many courses are offered by department?
- What is the average salary of instructors per department?


</div>

<!-- 

What is the average salary of instructors?
SELECT AVG(salary) FROM instructor;


What is the minimum salary of instructors?
		SELECT MIN(salary) FROM instructor;


How many courses are offered by department?
SELECT dept_name, COUNT(*) 
	FROM course 
	GROUP BY dept_name;


What is the average salary of instructors per department?
SELECT dept_name, ROUND(AVG(salary)) 
FROM instructor 
GROUP BY dept_name;


 -->


---


## GROUP BY


- Performs a logical partitioning of a relation (table) into groups of tuples that share the same values for one or more specified attributes
- For each group, the system produces one result tuple


```sql
SELECT continent,
   MIN(population) AS lowest,
   MAX(population) AS highest,
   SUM(population) AS overall,
   COUNT(*)        AS number_of_countries
FROM countries
GROUP BY continent;
```

<!-- 

Groups rows by each continent.


For each group, calculates:
lowest population (MIN)
highest population (MAX)
overall total population (SUM)
number_of_countries (COUNT)


 -->



---

## HAVING

- applies conditions to each group formed by the GROUP BY clause.
  - filters groups, not individual rows.

```sql
-- find all routes served by >12 airlines
SELECT from_code, to_code, COUNT(*) AS num_airlines
FROM routes
GROUP BY from_code, to_code
HAVING COUNT(*) > 12;
```



---


## Subqueries


- (NOT) IN — returns true if expr matches any subquery row


```sql
SELECT name FROM countries
WHERE name IN (SELECT name FROM cities)
  OR name IN ('Singapore', 'Hong Kong');
```

- EXISTS — returns true if the subquery returns at least one tuple

```sql
SELECT n.name FROM countries n
WHERE NOT EXISTS (SELECT * FROM cities c
                 WHERE c.country_iso2 = n.iso2);
                 -- n from outer query
```









---


## Nested Subqueries (Example 1)

```
section(course_id, sec_id, semester,
 	year, building, room_number,
	time_slot_it)
```

What courses are taught in Fall 2009 but not Spring 2010?

```sql
SELECT DISTINCT course_id
FROM section
WHERE semester = 'Fall'
 AND year = 2009
 AND course_id NOT IN (
     SELECT course_id
     FROM section
     WHERE semester = 'Spring'
       AND year = 2010
);
```





---

## Rewritten using Common Table Expression (CTE)

```sql
WITH spring_courses AS (
   SELECT course_id
   FROM section
   WHERE semester = 'Spring'
     AND year = 2010
)

SELECT DISTINCT course_id
FROM section
WHERE semester = 'Fall'
 AND year = 2009
 AND course_id NOT IN (SELECT course_id FROM spring_courses);
```

<!-- 

spring_courses in the WITH clause is still treated as a “table” (a derived table/CTE), not as a literal list of values. In a NOT IN (or IN) condition, SQL expects either:
	1.	A parenthesized list of scalar values, e.g. NOT IN ('CS101', 'CS102'), or
	2.	A subquery that returns a single column of values, e.g. NOT IN ( SELECT course_id FROM spring_courses ).

In a NOT IN context, SQL does not allow you to simply reference the CTE name. Instead, SQL requires a list of scalar values or a subquery that returns a single column.


 -->



---


## Nested Subqueries (Example 2)

What are the average instructors’ salaries in departments where the average salary is > $42,000?


```sql
SELECT dept_name, ROUND(avg_salary)
FROM (
   SELECT dept_name, AVG(salary) AS avg_salary
   FROM instructor
   GROUP BY dept_name
) AS subquery
WHERE avg_salary > 42000;
```

<!-- 

every derived table (subquery in the FROM clause) must have an alias—even if that alias is never explicitly used afterward. The SQL language standard requires giving a “name” to any “table” (including a subquery) in the FROM clause.

 -->


---

## Rewritten Using CTE



```sql
WITH avg_salaries AS (
   SELECT dept_name, AVG(salary) AS avg_salary
   FROM instructor
   GROUP BY dept_name
)


SELECT dept_name, ROUND(avg_salary)
FROM avg_salaries
WHERE avg_salary > 42000;
```

<!-- 

In an ANSI‐standard SQL FROM clause, you can directly reference a table, view, or CTE (common table expression). When you say FROM avg_salaries, SQL interprets avg_salaries as a table‐like object, which it can query directly.



 -->



---

## How to practice SQL

- Given an English question, write the SQL query.
- Given an SQL query, describe what the goal is in English.
- Think of your own data questions and write SQL.


