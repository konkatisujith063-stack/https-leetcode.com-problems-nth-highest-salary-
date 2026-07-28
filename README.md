# 💼 Nth Highest Salary (MySQL)

<p align="center">
  <img src="https://img.shields.io/badge/Language-SQL-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Database-MySQL-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/Difficulty-Easy-success?style=for-the-badge">
  <img src="https://img.shields.io/badge/LeetCode-177-yellow?style=for-the-badge">
</p>

---

## 📖 Overview

This project implements a MySQL stored function that returns the **Nth highest distinct salary** from the `Employee` table.

The function works by:

- Converting the input `N` into a zero-based index.
- Sorting salaries in descending order.
- Removing duplicate salary values.
- Returning the salary at the requested position.

If the requested salary does not exist, the function returns **NULL**.

---

## 🧠 Problem Statement

Given an `Employee` table:

| id | salary |
|----|--------|
| 1 | 100 |
| 2 | 200 |
| 3 | 300 |

Write a SQL function:

```sql
getNthHighestSalary(N)
```

that returns the **Nth highest distinct salary**.

Example:

| Input | Output |
|--------|--------|
| N = 2 | 200 |

---

## 📂 SQL Solution

```sql
CREATE FUNCTION getNthHighestSalary(N INT) RETURNS INT
BEGIN
    SET N = N - 1;

    RETURN (
        SELECT DISTINCT salary
        FROM Employee
        ORDER BY salary DESC
        LIMIT N, 1
    );
END;
```

---

## ⚙️ How It Works

### Step 1

Convert `N` into a zero-based index.

```sql
SET N = N - 1;
```

Example:

| Requested | SQL Offset |
|------------|------------|
| 1st | 0 |
| 2nd | 1 |
| 3rd | 2 |

---

### Step 2

Remove duplicate salaries.

```sql
SELECT DISTINCT salary
```

Example:

Before:

```
300
300
200
100
```

After:

```
300
200
100
```

---

### Step 3

Sort salaries.

```sql
ORDER BY salary DESC
```

Output:

```
300
200
100
```

---

### Step 4

Fetch the required salary.

```sql
LIMIT N,1
```

Example:

For `N = 2`

```
LIMIT 1,1
```

returns

```
200
```

---

## ✅ Time Complexity

| Operation | Complexity |
|-----------|------------|
| DISTINCT | O(n) |
| Sorting | O(n log n) |
| LIMIT | O(1) |

Overall Complexity:

```
O(n log n)
```

---

## 📌 Example

Employee Table

| id | salary |
|----|--------|
|1|100|
|2|200|
|3|300|

Function Call

```sql
SELECT getNthHighestSalary(2);
```

Output

```text
200
```

---

## 📁 Project Structure

```
.
├── README.md
└── solution.sql
```

---

## 🚀 Features

- ✔ Uses MySQL Stored Function
- ✔ Handles duplicate salaries
- ✔ Returns NULL when N exceeds available salaries
- ✔ Compact and efficient implementation
- ✔ Easy to understand

---

## 🛠 Technologies Used

- MySQL
- SQL
- Stored Functions

---

## 📚 Concepts Covered

- SQL Functions
- DISTINCT
- ORDER BY
- LIMIT
- MySQL Stored Procedures
- Database Query Optimization

---

## ⭐ If you found this helpful

Consider giving this repository a ⭐ on GitHub!

Happy Coding! 🚀
