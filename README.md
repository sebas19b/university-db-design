# 🎓 University Database Design — Normalized to 3NF

> Relational database for a university system, designed and normalized to Third Normal Form (3NF). Built with PostgreSQL, it covers students, instructors, courses, enrollments, and academic scheduling.

---

## 📋 Table of Contents
- [Overview](#overview)
- [Database Schema](#database-schema)
- [Normalization](#normalization)
- [Advanced Queries](#advanced-queries)
- [How to Run](#how-to-run)
- [Tools](#tools)

---

## 🔍 Overview

This project demonstrates the design of a fully normalized relational database for a university environment. It includes real-world entities such as students, instructors, courses, sections, and enrollments, all connected through properly defined relationships and constraints.

**Key highlights:**
- 11 related tables with primary and foreign keys
- Normalized to 3NF (eliminates redundancy and transitive dependencies)
- Recursive relationship for course prerequisites
- N:M relationship resolved with an intermediate table
- Sample data included for immediate testing
- 5 advanced analytical queries

---

## 🗂️ Database Schema

### Lookup / Reference Tables

| Table         | Description                              |
|---------------|------------------------------------------|
| `countries`   | Country catalog with ISO code            |
| `cities`      | Cities linked to countries               |
| `departments` | Academic departments (CS, MATH, BUS...)  |
| `classrooms`  | Rooms with building and capacity         |
| `semesters`   | Academic periods with start/end dates    |

### Main Entities

| Table         | Description                                      |
|---------------|--------------------------------------------------|
| `students`    | Student profiles linked to city and department   |
| `instructors` | Instructor profiles with department and salary   |
| `courses`     | Course catalog with credits and department       |

### Relationship Tables

| Table                  | Description                                          |
|------------------------|------------------------------------------------------|
| `sections`             | Course instance: who teaches it, when, and where     |
| `enrollments`          | N:M between students and sections (includes grade)   |
| `course_prerequisites` | Recursive N:M — prerequisite courses per course      |

---

## 📐 Normalization

### First Normal Form (1NF)
- Every column holds atomic values (no lists or groups)
- Each row is unique, identified by a primary key

### Second Normal Form (2NF)
- Satisfies 1NF
- All non-key attributes depend on the **full** primary key
- Eliminates partial dependencies (e.g. department info moved to its own table)

### Third Normal Form (3NF)
- Satisfies 2NF
- No transitive dependencies: no non-key attribute depends on another non-key attribute
- Example: city and country separated into their own tables instead of stored directly on the student record

---

## 🔎 Advanced Queries

### 1. Average GPA per Academic Department
Groups student grades by department and calculates average, min, and max GPA.
> Techniques: `JOIN`, `AVG`, `ROUND`, `GROUP BY`, `FILTER`

### 2. Section Occupancy Rate per Semester
Shows how full each course section is as a percentage of max capacity.
> Techniques: `LEFT JOIN`, `COUNT`, percentage formula, `GROUP BY`

### 3. Complete Academic History per Student
Summarizes courses taken, current GPA, and credits completed for each student.
> Techniques: `CTE (WITH)`, `AVG FILTER`, `SUM FILTER`, multiple `JOIN`

### 4. Instructor Workload per Semester
Lists how many sections each instructor teaches and which courses they cover.
> Techniques: `STRING_AGG`, `COUNT`, `GROUP BY`, multiple `JOIN`

### 5. Missing Prerequisites Validation
Detects students enrolled in courses without having approved the required prerequisites.
> Techniques: `NOT EXISTS`, correlated subquery, multiple `JOIN`

---

## ▶️ How to Run

### Requirements
- PostgreSQL 13 or higher
- pgAdmin 4 (optional, for visual ERD)

### Steps

**Option A — Terminal:**
```bash
psql -U your_user -d your_database -f university_database_design.sql
```

**Option B — pgAdmin:**
1. Open pgAdmin → Query Tool
2. Open the file `university_database_design.sql`
3. Press **F5** to run

> The script creates all tables, inserts sample data, and includes all analytical queries ready to execute.

---

## 🛠️ Tools

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=databricks&logoColor=white)

| Tool       | Version  | Purpose                        |
|------------|----------|--------------------------------|
| PostgreSQL | 15+      | Database engine                |
| pgAdmin 4  | 7+       | Visual design and ERD          |
| SQL        | Standard | Schema design and queries      |

---

## 👤 Author

**Sebastian B.**
Systems Engineer | SQL & Database | AI Data Specialist

[![Upwork](https://img.shields.io/badge/Upwork-6FDA44?style=for-the-badge&logo=upwork&logoColor=white)](https://www.upwork.com/freelancers/~01d09f78f6a9e636c9)

---

*Feel free to use this project as a reference. If you have questions or want to collaborate, reach out via Upwork.*
