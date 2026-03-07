# ADDM Report Generation in Oracle Database

# What is ADDM?

**ADDM (Automatic Database Diagnostic Monitor)** is a performance diagnostic tool in **Oracle Database** that automatically analyzes **AWR (Automatic Workload Repository)** data and identifies performance problems in the database.

ADDM provides recommendations to improve database performance such as:

* SQL tuning
* Memory configuration
* I/O performance improvement
* CPU usage optimization

# Why ADDM Report is Used

ADDM report helps DBAs to:

* Identify **performance bottlenecks**
* Detect **top resource-consuming SQL**
* Find **CPU or I/O related issues**
* Analyze **database workload problems**
* Get **automatic tuning recommendations**


# Important Sections in ADDM Report

Key sections include:

* **Database Time Distribution**
* **Top SQL Statements**
* **Top Wait Events**
* **I/O Issues**
* **Memory Recommendations**
* **SQL Tuning Recommendations**

These sections help DBAs identify **root cause of performance problems**.

# Important Background Process

ADDM is triggered by the Oracle background process:

* MMON process
   * This process:
        * Creates AWR snapshots
        * Runs ADDM analysis automatically






# Use Case Example

Suppose users report **database slowness between 2:00 PM – 3:00 PM**.

DBA workflow:

1. Generate **AWR Report**
2. Analyze workload
3. Run **ADDM Report**
4. Follow ADDM recommendations

This helps identify:

* problematic SQL
* CPU bottlenecks
* memory issues
* I/O waits


# To generate ASH Report we have to run ASH Report Script

```sql
@?/rdbms/admin/addmrpt.sql
```

# ADDM Report for Task 'TASK_171'



<img width="816" height="588" alt="image" src="https://github.com/user-attachments/assets/1dbae0bc-873f-456b-8bfc-d389270a894e" />


<img width="722" height="596" alt="image" src="https://github.com/user-attachments/assets/625a53c8-91b6-4913-8faa-8823f4e460ec" />


<img width="757" height="584" alt="image" src="https://github.com/user-attachments/assets/55f2caea-af7f-4173-957b-27a53411926e" />


<img width="818" height="587" alt="image" src="https://github.com/user-attachments/assets/636d3c69-8b66-48b0-92f7-f913bd973414" />


<img width="838" height="504" alt="image" src="https://github.com/user-attachments/assets/af9f144a-32e8-480b-80a3-c601d01b0306" />


# There are no findings to report.

This means:
* ADDM did not detect any performance problems.


# There was no significant database activity to run the ADDM.

Meaning:
  * Database workload was very low
  * Very few SQL queries were executed
  * CPU and waits were minimal
  * Because of this, ADDM had nothing to analyze.




