# Optimizer Statistics in Oracle 19c

## Introduction to Optimizer

* optimizerr is just a program that is formated by `PSQL` code. with the help of with this optimizer the best plan has been selected.
* it is a program or procesioer which is intact with the oracle database while installation of oracle database optimizer is in-built inside it which helps us to select the best plan and to make the querry efficient.
* it is a brain of a database
* The Optimizer in Oracle is a component that decides:

**_How should this SQL query run in the fastest way_**

>  **In case optimizer is selecting the bad plan it means optimizer is missguided and database efficiency will be degraded**

## Query Tuning Approach

<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/d5232848-624f-446a-9433-2a7aa389fdf9" />


### 1. First, I capture the actual execution plan (not just explain plan)
### 2. Compare estimated vs actual rows (cardinality mismatch)
### 3. Identify expensive operations:
* Full Table Scan
* Nested Loop / Hash Join behavior

### 4. Verify index usage:
* Index missing?
* Wrong index?
* Function blocking index?

### 5. Check filter conditions & predicates:
* Are they sargable?
* Any unnecessary conversions?

### 6. Analyze statistics:
* Table stats up-to-date?
* Histogram needed?

### 7. Look at joins:
* Join order correct?
* Join type optimal (NL vs Hash vs Merge)?

### 8. Evaluate cost vs performance reality:
* High cost ≠ always slow
* Check actual execution time

### 9. Check I/O & memory usage:
* Logical reads
* Physical reads
* Temp usage

### 10. Consider improvements:
* Index creation / rebuild
* Query rewrite
* Hint usage (only if needed)

**Finally**
* * Test multiple plans & choose most stable and scalable plan


## How optimizer works 

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/41753029-0b17-4459-9a4a-1ed4b06090ec" />

### 1. SQL Query Input

When a user runs a query like:

<pre>SELECT * FROM employees WHERE department_id = 10;</pre>

Oracle begins processing it.

### 2. Parsing Phase

Before optimization, Oracle performs parsing:

* Syntax Check → Is the query written correctly?
* Semantic Check → Do tables/columns exist?
* Shared Pool Check → Has this query already been executed?

If yes → Oracle may reuse the existing execution plan (faster)

### 3. Query Transformer

* Rewrites the query for better performance
* with the help of operators `UNION` `JOIN`

Examples:
* Subquery → Join

### 4. Estimator

The estimator calculates:

* Cost (I/O, CPU)
* Number of rows (cardinality)
* Selectivity of conditions

**It relies on table and index statistics**

**If statistics are wrong → optimizer may choose a bad plan**

### 5. Plan Generator

* Generates multiple possible execution plans
* Compares them (full scan, index scan, join methods, etc.)
* Chooses the lowest cost plan

### 6. Final Execution Plan

* The best plan is selected
* This becomes the roadmap for execution
* Oracle follows this plan to fetch data


## Who Influences Optimizer 

* `SQL` is performing bad because optimizer is missguided by:
  * statistics calculation
  * init parameter
  * user 
  * SQL profile
  * Hints
  * Management

## Controling behaviour of the optimizer

Init parameter are the one who contro optimizer behaviour
* optimizer mode 
* cursor sharing
* optimizer dynamic sampling 
* optimizer feature enable
* optimizer index coding
* optimizer index cost adj
* DB file multiback read count
* start transform enable
* optimizer use pending statistics
* optimizer use sql plan baseline

# Introduction to Optimizer Statistics

Statistics are information related to specific topic/area. In Database it's related to DB component like:
* Database object
  * Table
  * Column
  * Index
  * Schema

* Oracle Optimizer uses these stats to:
  * Estimate rows (cardinality)
   * Calculate cost
   * Choose the best execution plan
        *  Without stats → Optimizer is blind 

* optimizer is dependent on statistics
* if stat is good then optimizer will create good plan 

* **_using statistics optimizer can create select execution plan to get a querry at a faster way._**

Example:

If a table (Employees) actually contain 40,000 rows, but statistics available only 10,000 rows
* Then optimizer will create plan on 10,000 rows 
   * Optimizer assumes less data
   * Chooses inefficient execution plan
   * Query performance degrades

> After stat gather
   > > Optimizer will create plan on 40,000 rows coz now it has 40,0000 data record
   
> > Now it will Generates better plan

## Why does the optimizer need statistics ?

* it's help to generate Explain plan
* Boost querry performance
* Reduce cost
* Capture better Cardinality

## Optimizer need to know 

* Type of data 
* Data distribution 
* Approx Number of Rows
* Null/Distinct values
* Clustring factors
**_These all are statstics_**

## Types of Optimizer Statistics

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/df0d5278-060f-499b-be0d-d814030de204" />

*  **_Mostly we use to gather `TABLESTATS` or `INDEXSTATS` coz single schema is having end no of tables and indexes it will take end no of time resources and effect performance_**

## How to Gather Statistics 

* We use to gather statistics with `DBMS_STATS` package and procedure those are given below

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/ec509cee-83e7-440f-ac07-1343fe7a9e7d" />

## Gather Statistics job taking more time how to make it fast 

Run gather statistics with following option

1. In Parallel with `AUTO_DEGREE` parameter 
2. Concurrently with  `CONCURRENT` parameter
3. Concurrently and in parallel with parallel with `CONCURRENT` and `AUTO_DEGREE` parameter 

**_This will be decided by company,team leads,Organization_**

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/da12ed3e-2ec6-4c32-8a04-bac5aa7cea5e" />

# Now we will do some practicals to demonstrate stale_stats and use of gather statistics.

## 1. create a user

`create user dhiraj identified by oracle account unlock;`

<img width="869" height="114" alt="image" src="https://github.com/user-attachments/assets/fcfada50-6d35-4ddd-9ca8-b041baa21dc6" />

## 2. grant privs

`grant dba, connect to dhiraj;`

<img width="761" height="78" alt="image" src="https://github.com/user-attachments/assets/1e0a74df-8bc2-4c03-8b33-71faae697a4d" />

## 3. conn with that user 

`conn dhiraj/oracle`

<img width="492" height="48" alt="image" src="https://github.com/user-attachments/assets/2ab7348b-fe90-49e2-8fdb-82e30bf4f9c4" />

## 4. create a table 

`CREATE TABLE employees (
    emp_id      NUMBER PRIMARY KEY,
    emp_name    VARCHAR2(50),
    department  VARCHAR2(30),
    salary      NUMBER(10,2),
    hire_date   DATE
);`

<img width="768" height="223" alt="image" src="https://github.com/user-attachments/assets/b3111761-0922-438a-bd38-dce59d4d6b67" />

## 5. insert data 

<img width="1153" height="536" alt="image" src="https://github.com/user-attachments/assets/9c103840-df61-4c48-b9d4-106ef9e440a2" />

## 6. verify data 

`SELECT COUNT(*) FROM employees;`

<img width="670" height="113" alt="image" src="https://github.com/user-attachments/assets/0f54fb5e-2f2d-42d6-8a11-fa38e59908fc" />

## 7. Check the `Stal_Stats` of the table

`SELECT owner,
       table_name,
       num_rows,
       blocks,
       avg_row_len,
       last_analyzed,
       stale_stats
FROM dba_tab_statistics
WHERE table_name = 'EMPLOYEES'
AND owner = 'DHIRAJ';`

<img width="1230" height="355" alt="image" src="https://github.com/user-attachments/assets/4ba3577c-880a-4dfd-a940-f813fb0d6b5c" />

**optimizer is not aware of this data that's why it will create bad plan**

## 8. we have to stat gather for this particular table 

`EXEC DBMS_STATS.GATHER_TABLE_STATS('DHIRAJ','EMPLOYEES');`

<img width="878" height="100" alt="image" src="https://github.com/user-attachments/assets/20a3fe5a-e987-40ff-a739-2835a5e231ad" />

## 9. Verify again `Stal_Stats`

<img width="1191" height="362" alt="image" src="https://github.com/user-attachments/assets/87509d8c-e6ab-419c-b7a5-347667dd484b" />

* `NO` - All records are up to date 
* `YES` - Stat gather required 

## 10. lets insert some more data in table 

<img width="1081" height="649" alt="image" src="https://github.com/user-attachments/assets/7225d6fb-b3ff-48bb-b549-02bfecfd2dc2" />

## 11. Again check `Stal_Stats`

<img width="1303" height="350" alt="image" src="https://github.com/user-attachments/assets/4c9ce915-8526-437c-aa8d-f95ed741be80" />

* `YES` - Stat gather required 

## 12. we have to stat gather again 

<img width="863" height="98" alt="image" src="https://github.com/user-attachments/assets/c6c824c9-6d22-4304-b33c-bf38e84bc7de" />

## 13. Verify again `Stal_Stats`

<img width="1161" height="135" alt="image" src="https://github.com/user-attachments/assets/24b8ff8b-c57e-40c2-87e8-904f974b82b1" />

* `NO` - All records are up to date 















