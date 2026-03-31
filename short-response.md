# Short Response: SQL Basics

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a database? Why do we use one instead of storing data in a JavaScript array on your server?

**Your answer:**
A database is a structured collection of data. We use a database instead of storing in a JavaScript array because a database is persistent. This means the data will save changes across server restarts.

---

## Question 2

What is a primary key? Why does every table need one?

**Your answer:**
A primary key is a unique identifier for each entry in a table. Each table needs one to differentiate between entries with the same values.

---

## Question 3

In one sentence, describe what this query does in plain English:

```sql
SELECT * FROM books WHERE genre = 'fiction' ORDER BY year DESC LIMIT 5;
```

Aim for something like: _"It returns the 5 most recently published fiction books."_

**Your answer:**
Reads from the books database and gets the 5 newest fiction books.

---

## Question 4

Why is it dangerous to run `DELETE FROM books` without a `WHERE` clause? What does it actually do?

**Your answer:**
It's dangerous to run `DELETE FROM books` without a `WHERE` clause because without defining which row to delete, sql will default to deleting all rows in the table. This means all data inside of the table will be hard to recover, leading to loss of possibly sensitive data.

---

## Question 5

What is the difference between `ORDER BY` and `LIMIT`? Could you use one without the other? Give an example to support your answer.

**Your answer:**
The difference between `ORDER BY` and `LIMIT` is, `ORDER BY` will allow you to order the rows by one of the values of the column. `LIMIT` allows you to get the top results when using `ORDER BY`. You can use `LIMIT` and `ORDER BY` without each other, but using limit without order by can be unpredicable.

Example:

```sql
--Gets the 3 worst rated books--
SELECT * FROM books ORDER BY rating ASC LIMIT 3;

--Gets books sorted by rating from highest to lowest--
SELECT * FROM books ORDER BY rating DESC;

--Unpredictable in whats returned--
SELECT * FROM books LIMIT 3;
```
