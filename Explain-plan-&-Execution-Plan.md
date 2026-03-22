# Explain plan

it is a prediction what database or optimizer is using 
* EXPLAIN PLAN shows how Oracle will execute your SQL query internally.

Think of it like:
* You ask: “Get data from table”
* Oracle decides: “I will use index, then join, then filter…”

_That decision = **Execution Plan**_

## Why is it important

* Because:
  * Same query → multiple ways to execute
  * Some are fast 
  * Some are very slow 

* EXPLAIN PLAN helps you:
   * Understand performance
   * Tune queries
   * Identify bottlenecks


## How to check the querry statics and Explain plan 

## Method :- 1 

`set autotrace on explain statistics`
`select count(*) from employees;`

<img width="881" height="650" alt="image" src="https://github.com/user-attachments/assets/673a362d-e41b-4d11-8f75-855046212cd9" />

## Method :- 2 

`explain plan for select count(*) from employees;`

`SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);`

<img width="931" height="521" alt="image" src="https://github.com/user-attachments/assets/2eb464b4-77a0-42c4-8712-953b710f51cf" />


## Now we will create an index and analyze the difference

`CREATE INDEX dhiraj.emp_name_idx ON dhiraj.employees(emp_name);`

<img width="538" height="124" alt="image" src="https://github.com/user-attachments/assets/c3f2bae6-4e4d-43d1-9ff8-00188f89d0bd" />

<img width="795" height="581" alt="image" src="https://github.com/user-attachments/assets/8e949ac8-fbc7-4bc4-8416-b5bf1a909326" />

* Here we can see clearly after index scan the CPU consumption is decreases

# Execution Plan

**_Execution Plan = roadmap_**

* Execution plan is something which is created by optimizer and which is decided by optimizer which is best or not.
* optimizer used to select best execution plan 
   * Based on :-  
       * Low cost
       * Less resources
       * Low cardinality

## Core Logic

𝐶
𝑜
𝑠
𝑡
≈
𝐼
/
𝑂
+
𝐶
𝑃
𝑈

* Lower cost = better plan

## SQL query execution flow in Oracle

<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/94ed584a-82a4-4296-b542-31f7286fb424" />

**_Good statistics = Good execution plan = Good performance_**
