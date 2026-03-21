# ROWID Pseudocolumn

ROWID is a unique physical address of a row in an Oracle table.

It tells Oracle exactly where the row is stored on disk.
* Every row has a ROWID
* It is automatically generated
* It is the fastest way to access a row
--------------------------------------------------------------------------------------
* For each row in the database, the ROWID pseudocolumn returns the address of the row.
* Every table in an Oracle database has a pseudocolumn named ROWID.

* Oracle Database rowid values contain information necessary to locate a row:
   *  The data object number of the object
   *  The data block in the data file in which the row resides
   *  The position of the row in the data block (first row is 0)
   *  The data file in which the row resides (first file is 1). The file number is relative to the tablespace.
---------------------------------------------------------------------------------------

##  Visual understanding of ROWID

<img width="1400" height="777" alt="image" src="https://github.com/user-attachments/assets/6393161a-7063-4937-bef7-8ffc6f1fd2f8" />

##  Why ROWID is Important

`SELECT ROWID, empno, ename FROM emp;`

<img width="642" height="469" alt="image" src="https://github.com/user-attachments/assets/77f57de3-c7a9-4add-97d7-974a59bd0cf6" />

* Fastest Access
* This is faster than using index or full table scan

`SELECT * FROM emp WHERE ROWID ='AAAR4tAAHAAAAFvAAA';`

<img width="977" height="176" alt="image" src="https://github.com/user-attachments/assets/50de5014-062d-467f-8aaf-ca77002f943d" />

* A pseudocolumn behaves like a table column, but is not actually stored in the table. You can select from pseudocolumns, but you cannot insert, update, or delete their values. A pseudocolumn is also similar to a SQL function without arguments.


## Types of ROWID

### 1. Restricted ROWID (Old)
* Used in older versions
* Limited size

### 2. Extended ROWID (Modern Oracle)
* Current format
* More scalable

## Internal Working flow 

1. You run query
2. Index gives ROWID
3. Oracle goes directly to:
  * Datafile
      * Block
          * Row

## Important Points

* ROWID can change when:
  * Row migration
  * Table rebuild
  * Export/Import
  * Move table


# ROWNUM Pseudocolumn

ROWNUM is a pseudo column in Oracle that assigns a number to rows as they are fetched.
provides superior support for ordering the results of a query.

It starts from 1 and increases sequentially.
* Not stored in table
* Generated at runtime
* Assigned before ORDER BY


## Visual understanding of ROWNUM

<img width="1400" height="795" alt="image" src="https://github.com/user-attachments/assets/ed7de9e1-4318-44d4-b669-5336bce30213" />

##  Why ROWNUM is Important

`SELECT ROWNUM, empno, ename FROM emp;`

<img width="818" height="413" alt="image" src="https://github.com/user-attachments/assets/8b4106c1-19ef-4600-b5be-c804044c9132" />

* Conditions testing for ROWNUM values greater than a positive integer are always false.
* For example, this query returns no rows:

`select * from emp where rownum>5;`

<img width="630" height="96" alt="image" src="https://github.com/user-attachments/assets/7f3f80d7-2e25-4184-a62f-b35534079f6d" />

* Correct Way (Using Subquery)

` SELECT * FROM (SELECT ROWNUM r, emp.* FROM emp) WHERE r > 5;`

<img width="1101" height="305" alt="image" src="https://github.com/user-attachments/assets/05f17f2a-7f2b-46eb-8134-b663c681c4c9" />

