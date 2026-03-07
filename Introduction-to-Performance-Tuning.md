**The Oracle performance method is based on identifying and eliminating bottlenecks in the database, and developing efficient SQL statements.**

Applying the Oracle performance method involves the following tasks:

* Performing pre-tuning preparations
* Tuning the database proactively on a regular basis
* Tuning the database reactively when users report performance problems
* Identifying, tuning, and optimizing high-load SQL statements

## Performance Tuning is a Collaborative Activity

**it is not a single DBA job. Everyone should come in the single page and Collaboratly work on the optimization of the full application services.**

##  _performance tunning is **finding the root cause** not blindly increasing resources._


# Oracle Performance Tuning Overview
<img width="1536" height="1024" alt="288e07af-28c3-4c01-9074-b5daf9de6ca5" src="https://github.com/user-attachments/assets/7dbfbcee-d29e-414c-b57c-89cff6544e3a" />


# Who tunes the Database ?

1. **Database Administrators (DBAs)------Database tuning, backup, performance**
2. **System Administrators (Linux team)-----Server, OS, CPU, Memory**
3. **Storage Administrators-------Disk, SAN storage**
4. **Network Administrators-----Connectivity**
5. **Application Architects**
6. **Application Developers**


## For SQL tuning, the storage team may also be involved

SQL -----> Datafile------> ASM-------> Disk group------> Disk ( Managed by storage team )


# What does the DBA Tune ?

<img width="1536" height="1024" alt="df950763-7b3e-447c-873b-4e5e961b9aae" src="https://github.com/user-attachments/assets/bc9bd234-04db-4e43-9001-6610df1e51a0" />

# Types of Performance Tuning 

## 1. Server Tuning
* CPU
* memory
* IO
* swap
* disk
* network

## 2. Instance Tuning

* SGA
* PGA
* Shared Pool
* large pool
* Java pool
* DB Buffer Cache
* Redo log Buffer Cache
* Background processes

## 3. Database Object Tuning

* Tables
* views/Materialized Views
* Indexes(bitmap , b-tree)
* partitioning
* purging
* capacity planning
* segmentation(FRA tablespace monitoring)
* fragmentation
* stale stats
* rebuilding

## 4. SQL Tuning

* Inefficient SQL queries.

# How to Tune Database ?

## 1. Basic Dignostics:

* Dynamic Performance View (example : v$session, long running query: v$session_longops)
* statistics
* Metrics
* Enterprise Manager pages

<img width="1536" height="1024" alt="2fddd61d-cb3e-41f5-ac79-3ea7d617ebcf" src="https://github.com/user-attachments/assets/a0cc5012-1822-4bb0-adae-7340333632d5" />

> Health check, Datafile, top, Alert logs 

## Depending on the issue we will create Report


## 2. AWR/Statspack
## 3. Automatic Database Dignostic Monitor(ADDM)
## 4. ASH (Active Session History)
## 5. Statspack
## 6. SQL Tuning Advisor
**workflow :--**
```
Slow SQL detected
        ↓
SQL Tuning Advisor run
        ↓
SQL Tuning Advisory Report generated
        ↓
DBA reviews recommendations
        ↓
Apply tuning actions
```

## DBA will take time to Analyze and find the solution 

* if querry execution is taking to much time --------- pin a plan 
* Once the solution has been implimented at the database layer Database performance will be improve

# _This is the Hierarchy_




