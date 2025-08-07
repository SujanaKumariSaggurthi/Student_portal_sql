#  Student Portal Database Schema

This repository contains the database schema designed for the **SQL Developer Internship - Task 1** under the domain **Student Portal**.

---

## Task Description

**Objective:**  
Create a normalized relational database schema using SQL DDL for a student portal system that tracks students, courses, teachers, departments, and results.

---

##  Tools Used

- MySQL Workbench
- GitHub for version control
- Markdown for documentation

---

##  Tables Created

1. **Department**  
   Stores department names.

2. **Student**  
   Stores student personal details and their associated department.

3. **Teacher**  
   Stores teacher information and their department.

4. **Course**  
   Stores course data including the assigned teacher and department.

5. **Enrollment**  
   Tracks which students are enrolled in which courses.

6. **Result**  
   Stores the grades of students for enrolled courses.

---

##  Keys and Constraints

- All tables use **primary keys** for unique identification.
- **Foreign keys** are used to establish relationships between:
  - `Student` → `Department`
  - `Teacher` → `Department`
  - `Course` → `Teacher`, `Department`
  - `Enrollment` → `Student`, `Course`
  - `Result` → `Enrollment`

---

## Normalization

The schema follows **3rd Normal Form (3NF)**:
- No repeating groups
- All non-key attributes fully functionally dependent on the primary key
- No transitive dependencies

---

##  Files Included

- `schema.sql` – Contains all the `CREATE TABLE` statements
- `README.md` – Documentation and explanation of the task

---

## Example Relationships

- One **Department** has many **Students** and **Teachers**
- One **Teacher** can teach many **Courses**
- One **Course** can be taken by many **Students** (via `Enrollment`)
- Each **Enrollment** may have one **Result** (grade)

---

##  Output

- Executable SQL DDL script
- Ready for import into any MySQL-compatible database
- Can be extended with `INSERT`, `SELECT`, and JOIN queries

---

##  Submission

This project is submitted as part of **Task 1** for the SQL Developer Internship.  
The GitHub repository link has been submitted via the official form.

 
