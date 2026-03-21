# 1. Row Chaining

Row chaining occurs when a single row cannot fit into one data block, so Oracle splits it across multiple blocks.

Example
* Block size = 8KB
* Row size = 12KB
   * Row cannot fit in one block
   * Stored in multiple blocks → Row Chaining

* Oracle breaks row into row pieces
* Each piece contains a pointer to the next
* Works like a linked list of row pieces


# Types of Row Chaining

1. Intra-block chaining
* Row stored in pieces within the same block
2. Inter-block chaining
* Row spans across multiple blocks

# Visual Understanding of Row Chaining

<img width="987" height="452" alt="image" src="https://github.com/user-attachments/assets/76202dd7-b9be-410c-bc9a-47d0b0109ad8" />
  
# How to Fix Row Chaining

* Increase block size (if possible)
* Redesign table structure
 
> Row Chaining → Row too big → stored in multiple blocks

# How to Check

Analyze table for chained rows

`ANALYZE TABLE table_name LIST CHAINED ROWS;`

View chained rows

`SELECT * FROM chained_rows;`


# 2. Row Migration 

Row migration happens when a row originally fits in a block, but after an UPDATE it becomes too large.

* No space left in the original block
* Oracle moves the row to a new block
* Leaves a pointer in the old block

_This is called Row Migration_

# Causes

Row Migration:
* Frequent updates increasing row size
* Low `PCTFREE` value


# Visual Understanding of Row Migration

<img width="831" height="343" alt="image" src="https://github.com/user-attachments/assets/c9bd5588-7c3f-480c-8f2e-b7123b8e2569" />

# How to Fix Row Migration:

`ALTER TABLE emp MOVE;`

Rebuild indexes after move:

`ALTER INDEX index_name REBUILD;`


## Some important points

* When a row is chained or migrated, performance associated with this row decreases because Oracle must scan more than one data block to retrieve the information for that row.

* INSERT and UPDATE statements that cause migration and chaining perform poorly, because they perform additional processing.

* SELECT(s) that use an index to select migrated or chained rows must perform additional I/Os.

# Performance Impact


Both chaining and migration cause:

* Extra block reads (more I/O)
* Slower query performance
* More logical and physical reads

Because Oracle must follow pointers across blocks

# How to Detect

Migrated and chained rows in a table or cluster can be identified by using the ANALYZE command with the LIST CHAINED ROWS option. This command collects information about each migrated or chained row and places this information into a specified output table. To create the table that holds the chained rows, execute script `UTLCHAIN.SQL`


## You can also detect migrated and chained rows by checking the 'table fetch continued row' statistic in the v$sysstat view.

`SELECT name, value FROM v$sysstat WHERE name = 'table fetch continued row';`

<img width="1210" height="149" alt="image" src="https://github.com/user-attachments/assets/5e11a762-b574-40c3-bb05-49d562c2430e" />



## SQL Script to eliminate row migration:

<pre>
-- Get the name of the table with migrated rows:
ACCEPT table_name PROMPT 'Enter the name of the table with migrated rows: '
 
-- Clean up from last execution
set echo off
DROP TABLE migrated_rows;
DROP TABLE chained_rows;
 
-- Create the CHAINED_ROWS table
@$ORACLE_HOME/rdbms/admin/utlchain.sql
set echo on
spool fix_mig
-- List the chained and migrated rows
ANALYZE TABLE &amp;amp;table_name LIST CHAINED ROWS;
 
-- Copy the chained/migrated rows to another table
create table migrated_rows as
SELECT orig.*
FROM &amp;amp;table_name orig, chained_rows cr
WHERE orig.rowid = cr.head_rowid
AND cr.table_name = upper('&amp;amp;table_name');
 
-- Delete the chained/migrated rows from the original table
DELETE FROM &amp;amp;table_name WHERE rowid IN (SELECT head_rowid FROM chained_rows);
 
-- Copy the chained/migrated rows back into the original table
INSERT INTO &amp;amp;table_name SELECT * FROM migrated_rows;
 
spool off
</pre>

## Alternative methods to eliminate the migrated rows are:

`alter table <table_name> move <tablespace>;`

`table level export / import`

## Please note that these methods will rebuild the entire table rather then re-inserting the migrated rows.

<pre>
col owner_name format a10
col table_name format a20
col head_rowid format a20
select owner_name, table_name, head_rowid from chained_rows;
</pre>




