# ASH Report Generation in Oracle Database

# What is ASH?

ASH (Active Session History) is a performance diagnostic feature in Oracle Database that collects information about active sessions every second.
* It helps DBAs analyze
  * database performance issues
  * waits
  * CPU usage
  * SQL execution problems


#  Why ASH Report is Used

ASH report is mainly used for:

* Identifying **performance bottlenecks**
* Finding **top wait events**
* Analyzing **high CPU usage sessions**
* Identifying **problematic SQL queries**
* Troubleshooting **database slowdowns**

# Important Sections in ASH Report

Key sections to analyze:

* **Top Active Sessions**
* **Top Wait Events**
* **Top SQL Statements**
* **Top Sessions**
* **Top Objects**
* **Activity Over Time**

These sections help identify the **root cause of performance issues**.

# To generate ASH Report we have to run ASH Report Script

```sql
@?/rdbms/admin/ashrpt.sql
```

<img width="775" height="532" alt="image" src="https://github.com/user-attachments/assets/67cac5ca-fe6a-46f9-b851-758b95438186" />


<img width="831" height="543" alt="image" src="https://github.com/user-attachments/assets/de818a42-2816-402b-83e1-d38a23f6cd93" />


<img width="666" height="576" alt="image" src="https://github.com/user-attachments/assets/75b709d8-63fb-40b7-8091-a7725794936b" />

### If you want the report for the last 15 minutes
Just press Enter (the default value is already -15 minutes).

`Enter value for begin_time:
<Press Enter>`

### If you want the report for the last 30 minutes

`Enter value for begin_time: -30`

This means current time – 30 minutes.

### If you want the report for the last 1 hour

`Enter value for begin_time: -1:00`

This means current time – 1 hour.

### If you want to specify an exact time

Example:

`Enter value for begin_time: 07-Mar-26 16:30`

<img width="975" height="489" alt="image" src="https://github.com/user-attachments/assets/eb4ed072-f533-49ab-a4de-6b3f71062cf6" />


<img width="977" height="581" alt="image" src="https://github.com/user-attachments/assets/8279c2b9-25f6-46f5-835c-69d060a7dbd5" />


# ASH Report For ZOHO/zoho :-

</h1>
<p />
<table border="1" width="500" summary="This table displays information about the DB/Instance  for which the ASH report is generated.">
<tr><th class="awrbg" scope="col">DB Name</th><th class="awrbg" scope="col">DB Id</th><th class="awrbg" scope="col">Instance</th><th class="awrbg" scope="col">Inst num</th><th class="awrbg" scope="col">Release</th><th class="awrbg" scope="col">RAC</th><th class="awrbg" scope="col">Host</th></tr>
<tr><td class='awrnc'>ZOHO</td><td align="right" class='awrnc'>1758719930</td><td class='awrnc'>zoho</td><td align="right" class='awrnc'>1</td><td class='awrnc'>19.0.0.0.0</td><td class='awrnc'>NO</td><td class='awrnc'>localhost.localdomain</td></tr>
</table>
<p />
<p />
<table border="1" width="500" summary="This table displays the CPU and memory configuration of the DB/Instance">
<tr><th class="awrbg" scope="col">CPUs</th><th class="awrbg" scope="col">SGA Size</th><th class="awrbg" scope="col">Buffer Cache</th><th class="awrbg" scope="col">Shared Pool</th><th class="awrbg" scope="col">ASH Buffer Size</th><th class="awrbg" scope="col">In-memory Area Size</th></tr>
<tr><td align="right" class='awrnc'>1</td><td align="right" class='awrnc'>1,440M (100%)</td><td align="right" class='awrnc'>208M (14.4%)</td><td align="right" class='awrnc'>336M (23.3%)</td><td align="right" class='awrnc'>2.0M (0.1%)</td><td align="right" class='awrnc'>0.0M (0.0%)</td></tr>
</table>
<p />
<p />
<table border="1" width="500" summary="This table displays information about the ASH report  such as begin and end time, sample count">
<tr><th class="awrnobg" scope="col"></th><th class="awrbg" scope="col">Sample Time</th><th class="awrbg" scope="col">Data Source</th></tr>
<tr><td class='awrc'>Analysis Begin Time:</td><td align="right" class='awrc'>07-Mar-26 17:13:20</td><td align="center" class='awrc'>V$ACTIVE_SESSION_HISTORY</td></tr>
<tr><td class='awrnc'>Analysis End Time:</td><td align="right" class='awrnc'>07-Mar-26 17:29:31</td><td align="center" class='awrnc'>V$ACTIVE_SESSION_HISTORY</td></tr>
<tr><td class='awrc'>Elapsed Time:</td><td align="right" class='awrc'>      16.2 (mins) </td><td align="center" class='awrc'>&#160;</td></tr>
<tr><td class='awrnc'>Sample Count:</td><td align="right" class='awrnc'>          8</td><td class='awrnc'>&#160;</td></tr>
<tr><td class='awrc'>Average Active Sessions:</td><td align="right" class='awrc'>       0.01</td><td class='awrc'>&#160;</td></tr>
<tr><td class='awrnc'>Avg. Active Session per CPU:</td><td align="right" class='awrnc'>       0.01</td><td class='awrnc'>&#160;</td></tr>
<tr><td class='awrnc'>Report Target:</td><td align="right" class='awrnc'>None specified</td><td align="center" class='awrnc'>&#160;</td></tr>
</table>
<p />
<a class="awr" name="top"></a>
<h2 class="awr">
ASH Report
</h2>
<ul>
<li class="awr"><a class="awr" href="#101">Top Events</a></li>
<li class="awr"><a class="awr" href="#102">Load Profile</a></li>
<li class="awr"><a class="awr" href="#104">Top SQL</a></li>
<li class="awr"><a class="awr" href="#10380">Top PL/SQL</a></li>
<li class="awr"><a class="awr" href="#10390">Top Java</a></li>
<li class="awr"><a class="awr" href="#10391">Top Call Types</a></li>
<li class="awr"><a class="awr" href="#105">Top Sessions</a></li>
<li class="awr"><a class="awr" href="#106">Top Objects/Files/Latches</a></li>
<li class="awr"><a class="awr" href="#10200">Activity Over Time</a></li>
</ul>
<br /><a class="awr" href="#top">Back to Top</a><hr /><p />
<a class="awr" name="101"></a>
<h2 class="awr">
Top Events
</h2>
<ul>
<li class="awr"><a class="awr" href="#10010">Top User Events</a></li>
<li class="awr"><a class="awr" href="#10020">Top Background Events</a></li>
<li class="awr"><a class="awr" href="#10030">Top Event P1/P2/P3 Values</a></li>
</ul>
<a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10010"></a>
<h3 class="awr">Top User Events</h3>

<p />
                  No data exists for this section of the report.
<p />
<a class="awr" href="#101">Back to Top Events</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10020"></a>
<h3 class="awr">Top Background Events</h3>
<ul>
</ul>
<table border="1" summary="Top Background Events"><tr><th class="awrbg" scope="col">Event</th><th class="awrbg" scope="col">Event Class</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Avg Active Sessions</th></tr>
<tr><td scope="row" class='awrc'>CPU + Wait for CPU</td><td class='awrc'>CPU</td><td align="right" class='awrc'>25.00</td><td align="right" class='awrc'>0.00</td></tr>
<tr><td scope="row" class='awrnc'>log file parallel write</td><td class='awrnc'>System I/O</td><td align="right" class='awrnc'>25.00</td><td align="right" class='awrnc'>0.00</td></tr>
<tr><td scope="row" class='awrc'>db file async I/O submit</td><td class='awrc'>System I/O</td><td align="right" class='awrc'>12.50</td><td align="right" class='awrc'>0.00</td></tr>
<tr><td scope="row" class='awrnc'>enq: CR - block range reuse ckpt</td><td class='awrnc'>Other</td><td align="right" class='awrnc'>12.50</td><td align="right" class='awrnc'>0.00</td></tr>
<tr><td scope="row" class='awrc'>oracle thread bootstrap</td><td class='awrc'>Other</td><td align="right" class='awrc'>12.50</td><td align="right" class='awrc'>0.00</td></tr>
</table><p />
<a class="awr" href="#101">Back to Top Events</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10030"></a>
<h3 class="awr">Top Event P1/P2/P3 Values</h3>
<ul>
</ul>
<table border="1" summary="Top Event P1/P2/P3 Values"><tr><th class="awrbg" scope="col">Event</th><th class="awrbg" scope="col">% Event</th><th class="awrbg" scope="col">P1 Value, P2 Value, P3 Value</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Parameter 1</th><th class="awrbg" scope="col">Parameter 2</th><th class="awrbg" scope="col">Parameter 3</th></tr>
<tr><td scope="row" class='awrc'>log file parallel write</td><td align="right" class='awrc'>25.00</td><td align="right" class='awrc'>&quot;1&quot;,&quot;3&quot;,&quot;1&quot;</td><td align="right" class='awrc'>12.50</td>
<td class='awrc'>files</td><td class='awrc'>blocks</td><td class='awrc'>requests</td></tr>
<tr><td scope="row" class='awrnc'><div class="hidden">log file parallel write</div></td><td align="right" class='awrnc'><div class="hidden">25</div></td><td align="right" class='awrnc'>&quot;1&quot;,&quot;71&quot;,&quot;1&quot;</td><td align="right" class='awrnc'>12.50</td>
<td class='awrnc'><div class="hidden">files</div></td><td class='awrnc'><div class="hidden">blocks</div></td><td class='awrnc'><div class="hidden">requests</div></td></tr>
<tr><td scope="row" class='awrc'>db file async I/O submit</td><td align="right" class='awrc'>12.50</td><td align="right" class='awrc'>&quot;1&quot;,&quot;0&quot;,&quot;0&quot;</td><td align="right" class='awrc'>12.50</td>
<td class='awrc'>requests</td><td class='awrc'>interrupt</td><td class='awrc'>timeout</td></tr>
<tr><td scope="row" class='awrnc'>enq: CR - block range reuse ckpt</td><td align="right" class='awrnc'>12.50</td><td align="right" class='awrnc'>&quot;1129447430&quot;,&quot;65585&quot;,&quot;1&quot;</td><td align="right" class='awrnc'>12.50</td>
<td class='awrnc'>name|mode</td><td class='awrnc'>2</td><td class='awrnc'>0</td></tr>
<tr><td scope="row" class='awrc'>oracle thread bootstrap</td><td align="right" class='awrc'>12.50</td><td align="right" class='awrc'>&quot;5910576&quot;,&quot;0&quot;,&quot;0&quot;</td><td align="right" class='awrc'>12.50</td>
<td class='awrc'>pname</td><td class='awrc'>NOT DEFINED</td><td class='awrc'>NOT DEFINED</td></tr>
<tr><td scope="row" class='awrnc'>os thread creation</td><td align="right" class='awrnc'>12.50</td><td align="right" class='awrnc'>&quot;1297756208&quot;,&quot;1&quot;,&quot;0&quot;</td><td align="right" class='awrnc'>12.50</td>
<td class='awrnc'>pname</td><td class='awrnc'>is_process</td><td class='awrnc'>NOT DEFINED</td></tr>
</table><p />
<a class="awr" href="#101">Back to Top Events</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<p />
<a class="awr" name="102"></a>
<h2 class="awr">
Load Profile
</h2>
<ul>
<li class="awr"><a class="awr" href="#10392">Top Containers</a></li>
<li class="awr"><a class="awr" href="#10100">Top Service/Module</a></li>
<li class="awr"><a class="awr" href="#10110">Top Client IDs</a></li>
<li class="awr"><a class="awr" href="#10120">Top SQL Command Types</a></li>
<li class="awr"><a class="awr" href="#10130">Top Phases of Execution</a></li>
</ul>
<a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10392"></a>
<h3 class="awr">Top Containers</h3>
<ul>
</ul>
<table border="1" summary="Top Containers"><tr><th class="awrbg" scope="col">Container Name</th><th class="awrbg" scope="col">Count</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Avg Active Sessions</th></tr>
<tr><td scope="row" class='awrc'>zoho</td><td align="right" class='awrc'>8</td><td align="right" class='awrc'>100.00</td><td align="right" class='awrc'>0.01</td></tr>
</table><p />
<a class="awr" href="#102">Back to Load Profile</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10100"></a>
<h3 class="awr">Top Service/Module</h3>
<ul>
</ul>
<table border="1" summary="Top Service/Module"><tr><th class="awrbg" scope="col">Service</th><th class="awrbg" scope="col">Module</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Action</th><th class="awrbg" scope="col">% Action</th></tr>
<tr><td class='awrc'>SYS$BACKGROUND</td><td class='awrc'>UNNAMED</td><td align="right" class='awrc'>62.50</td><td class='awrc'>UNNAMED</td><td align="right" class='awrc'>62.50</td></tr>
<tr><td class='awrnc'><div class="hidden">SYS$BACKGROUND</div></td><td class='awrnc'>MMON_SLAVE</td><td align="right" class='awrnc'>37.50</td><td class='awrnc'>AWR Auto-Purge Slave Action</td><td align="right" class='awrnc'>25.00</td></tr>
<tr><td class='awrc'><div class="hidden">SYS$BACKGROUND</div></td><td class='awrc'><div class="hidden">MMON_SLAVE</div></td><td align="right" class='awrc'><div class="hidden">37.5</div></td><td class='awrc'>Monitor FRA Space</td><td align="right" class='awrc'>12.50</td></tr>
</table><p />
<a class="awr" href="#102">Back to Load Profile</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10110"></a>
<h3 class="awr">Top Client IDs</h3>

<p />
                  No data exists for this section of the report.
<p />
<a class="awr" href="#102">Back to Load Profile</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10120"></a>
<h3 class="awr">Top SQL Command Types</h3>
<ul>
<li class="awr"> 'Distinct SQLIDs' is the count of the distinct number of SQLIDs       with the given SQL Command Type found over all the ASH samples       in the analysis period</li>
</ul>
<table border="1" summary="Top SQL Command Types. . 'Distinct SQLIDs' is the count of the distinct number of SQLIDs with the given SQL Command Type found over all the ASH samples in the analysis period"><tr><th class="awrbg" scope="col">SQL Command Type</th><th class="awrbg" scope="col">Distinct SQLIDs</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Avg Active Sessions</th></tr>
<tr><td scope="row" class='awrc'>CREATE TABLE</td><td align="right" class='awrc'>1</td><td align="right" class='awrc'>12.50</td><td align="right" class='awrc'>0.00</td></tr>
<tr><td scope="row" class='awrnc'>SELECT</td><td align="right" class='awrnc'>1</td><td align="right" class='awrnc'>12.50</td><td align="right" class='awrnc'>0.00</td></tr>
<tr><td scope="row" class='awrc'>ALTER TABLE</td><td align="right" class='awrc'>1</td><td align="right" class='awrc'>12.50</td><td align="right" class='awrc'>0.00</td></tr>
</table><p />
<a class="awr" href="#102">Back to Load Profile</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10130"></a>
<h3 class="awr">Top Phases of Execution</h3>

<p />
                  No data exists for this section of the report.
<p />
<a class="awr" href="#102">Back to Load Profile</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<p />
<a class="awr" name="104"></a>
<h2 class="awr">
Top SQL
</h2>
<ul>
<li class="awr"><a class="awr" href="#10300">Top SQL with Top Events</a></li>
<li class="awr"><a class="awr" href="#10305">Top SQL with Top Row Sources</a></li>
<li class="awr"><a class="awr" href="#10370">Top SQL using literals</a></li>
<li class="awr"><a class="awr" href="#10375">Top Parsing Module/Action</a></li>
<li class="awr"><a class="awr" href="#99997">Complete List of SQL Text</a></li>
</ul>
<a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10300"></a>
<h3 class="awr">Top SQL with Top Events</h3>
<ul>
</ul>
<table border="1" summary="Top SQL with Top Events"><tr><th class="awrbg" scope="col">SQL ID</th><th class="awrbg" scope="col">FullPlanhash</th><th class="awrbg" scope="col">Planhash</th><th class="awrbg" scope="col">Sampled # of Executions</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Event</th><th class="awrbg" scope="col">% Event</th><th class="awrbg" scope="col">Top Row Source</th><th class="awrbg" scope="col">% RwSrc</th><th class="awrbg" scope="col">SQL Text</th><th class="awrbg" scope="col">Container Name</th></tr>
<tr><td align="right" class='awrc'><a class="awr" href="#22356bkgsdcnh">22356bkgsdcnh</a></td><td align="right" class='awrc'>1024884034</td><td align="right" class='awrc'>585200625</td>
<td align="right" class='awrc'>1</td><td align="right" class='awrc'>12.50</td><td class='awrc'>CPU + Wait for CPU</td>
<td align="right" class='awrc'>12.50</td><td class='awrc'>FIXED TABLE - FIXED INDEX</td><td align="right" class='awrc'>12.50</td>
<td class='awrc'>SELECT COUNT(*) FROM X$KSPPI A...</td><td align="right" class='awrc'>zoho</td></tr>
<tr><td align="right" class='awrnc'><a class="awr" href="#5y9kdkqnjgk24">5y9kdkqnjgk24</a></td><td align="right" class='awrnc'>3981651865</td><td align="right" class='awrnc'>344483844</td>
<td align="right" class='awrnc'>1</td><td align="right" class='awrnc'>12.50</td><td class='awrnc'>enq: CR - block range reuse ckpt</td>
<td align="right" class='awrnc'>12.50</td><td class='awrnc'>CREATE TABLE STATEMENT</td><td align="right" class='awrnc'>12.50</td>
<td class='awrnc'>** SQL Text Not Available **</td><td align="right" class='awrnc'>zoho</td></tr>
<tr><td align="right" class='awrc'><a class="awr" href="#adqv19k77z675">adqv19k77z675</a></td><td align="right" class='awrc'>398100910</td><td align="right" class='awrc'>3247703998</td>
<td align="right" class='awrc'>0</td><td align="right" class='awrc'>12.50</td><td class='awrc'>CPU + Wait for CPU</td>
<td align="right" class='awrc'>12.50</td><td class='awrc'>** Row Source Not Available **</td><td align="right" class='awrc'>12.50</td>
<td class='awrc'>** SQL Text Not Available **</td><td align="right" class='awrc'>zoho</td></tr>
</table><p />
<a class="awr" href="#104">Back to Top SQL</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10305"></a>
<h3 class="awr">Top SQL with Top Row Sources</h3>
<ul>
</ul>
<table border="1" summary="Top SQL with Top Row Sources"><tr><th class="awrbg" scope="col">SQL ID</th><th class="awrbg" scope="col">FullPlanHash</th><th class="awrbg" scope="col">PlanHash</th><th class="awrbg" scope="col">Sampled # of Executions</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Row Source</th><th class="awrbg" scope="col">% RwSrc</th><th class="awrbg" scope="col">Top Event</th><th class="awrbg" scope="col">% Event</th><th class="awrbg" scope="col">SQL Text</th><th class="awrbg" scope="col">Container Name</th></tr>
<tr><td align="right" class='awrc'><a class="awr" href="#22356bkgsdcnh">22356bkgsdcnh</a></td><td align="right" class='awrc'>1024884034</td><td align="right" class='awrc'>585200625</td>
<td align="right" class='awrc'>1</td><td align="right" class='awrc'>12.50</td>
<td class='awrc'>FIXED TABLE - FIXED INDEX</td><td align="right" class='awrc'>12.50</td><td class='awrc'>CPU + Wait for CPU</td><td align="right" class='awrc'>12.50</td>
<td class='awrc'>SELECT COUNT(*) FROM X$KSPPI A...</td><td align="right" class='awrc'>zoho</td></tr>
<tr><td align="right" class='awrnc'><a class="awr" href="#5y9kdkqnjgk24">5y9kdkqnjgk24</a></td><td align="right" class='awrnc'>3981651865</td><td align="right" class='awrnc'>344483844</td>
<td align="right" class='awrnc'>1</td><td align="right" class='awrnc'>12.50</td>
<td class='awrnc'>CREATE TABLE STATEMENT</td><td align="right" class='awrnc'>12.50</td><td class='awrnc'>enq: CR - block range reuse ckpt</td><td align="right" class='awrnc'>12.50</td>
<td class='awrnc'>** SQL Text Not Available **</td><td align="right" class='awrnc'>zoho</td></tr>
<tr><td align="right" class='awrc'><a class="awr" href="#adqv19k77z675">adqv19k77z675</a></td><td align="right" class='awrc'>398100910</td><td align="right" class='awrc'>3247703998</td>
<td align="right" class='awrc'>0</td><td align="right" class='awrc'>12.50</td>
<td class='awrc'>** Row Source Not Available **</td><td align="right" class='awrc'>12.50</td><td class='awrc'>CPU + Wait for CPU</td><td align="right" class='awrc'>12.50</td>
<td class='awrc'>** SQL Text Not Available **</td><td align="right" class='awrc'>zoho</td></tr>
</table><p />
<a class="awr" href="#104">Back to Top SQL</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10370"></a>
<h3 class="awr">Top SQL using literals</h3>

<p />
                  No data exists for this section of the report.
<p />
<a class="awr" href="#104">Back to Top SQL</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10375"></a>
<h3 class="awr">Top Parsing Module/Action</h3>

<p />
                  No data exists for this section of the report.
<p />
<a class="awr" href="#104">Back to Top SQL</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="99997"></a>
<p />
<h3 class="awr">Complete List of SQL Text</h3><p />
<table border="1" summary="This table displays the text of the SQL statements which have been
      referred to in the report">

<tr><th class="awrbg" scope="col">SQL Id</th><th class="awrbg" scope="col">SQL Text</th></tr>
<tr><td scope="row" class='awrc'><a class="awr" name="22356bkgsdcnh"></a>22356bkgsdcnh</td><td class='awrc'><pre_sqltext class="awr">SELECT COUNT(*) FROM X$KSPPI A,  X$KSPPCV2 B WHERE A.INDX + 1 = KSPFTCTXPN AND KSPPINM = '_deferred_log_dest_is_valid' AND UPPER(KSPFTCTXVL)='TRUE'</pre_sqltext></td></tr>
<tr><td scope="row" class='awrnc'><a class="awr" name="5y9kdkqnjgk24"></a>5y9kdkqnjgk24</td><td class='awrnc'><pre_sqltext class="awr">** SQL Text Not Available **</pre_sqltext></td></tr>
<tr><td scope="row" class='awrc'><a class="awr" name="adqv19k77z675"></a>adqv19k77z675</td><td class='awrc'><pre_sqltext class="awr">** SQL Text Not Available **</pre_sqltext></td></tr>
</table>
<p />
<a class="awr" href="#104">Back to Top SQL</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<p />
<a class="awr" name="10380"></a>
<h3 class="awr">Top PL/SQL Procedures</h3>
<ul>
<li class="awr"> 'PL/SQL entry subprogram' represents the application's top-level        entry-point(procedure, function, trigger, package initialization       or RPC call) into PL/SQL. </li>
<li class="awr"> 'PL/SQL current subprogram' is the pl/sql subprogram being executed        at the point of sampling . If the value is 'SQL', it represents        the percentage of time spent executing SQL for the particular        plsql entry subprogram</li>
</ul>
<table border="1" summary="Top PL/SQL Procedures. . 'PL/SQL entry subprogram' represents the application's top-level entry-point(procedure, function, trigger, package initialization or RPC call) into PL/SQL.. 'PL/SQL current subprogram' is the pl/sql subprogram being executed at the point of sampling . If the value is 'SQL', it represents the percentage of time spent executing SQL for the particular plsql entry subprogram"><tr><th class="awrbg" scope="col">PLSQL Entry Subprogram</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">PLSQL Current Subprogram</th><th class="awrbg" scope="col">% Current</th><th class="awrbg" scope="col">Container Name</th></tr>
<tr><td scope="row" class='awrc'>SYS.DBMS_RCVMAN.RESETALL</td><td align="right" class='awrc'>12.50</td>
<td class='awrc'>SQL</td><td align="right" class='awrc'>12.50</td>
<td align="right" class='awrc'>zoho</td></tr>
</table><p />
<br /><a class="awr" href="#top">Back to Top</a><p />
<p />
<a class="awr" name="10390"></a>
<h3 class="awr">Top Java Workload</h3>

<p />
                  No data exists for this section of the report.
<p />
<br /><a class="awr" href="#top">Back to Top</a><p />
<p />
<a class="awr" name="10391"></a>
<h3 class="awr">Top Call Types</h3>
<ul>
</ul>
<table border="1" summary="Top Call Types"><tr><th class="awrbg" scope="col">Call Type</th><th class="awrbg" scope="col">Count</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Avg Active Sessions</th></tr>
<tr><td scope="row" class='awrc'>LOB/FILE operations</td><td align="right" class='awrc'>3</td><td align="right" class='awrc'>37.50</td><td align="right" class='awrc'>0.00</td></tr>
</table><p />
<br /><a class="awr" href="#top">Back to Top</a><p />
<p />
<a class="awr" name="105"></a>
<h2 class="awr">
Top Sessions
</h2>
<ul>
<li class="awr"><a class="awr" href="#10310">Top Sessions</a></li>
<li class="awr"><a class="awr" href="#10320">Top Blocking Sessions</a></li>
<li class="awr"><a class="awr" href="#10330">Top Sessions running PQs</a></li>
</ul>
<a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10310"></a>
<h3 class="awr">Top Sessions</h3>
<ul>
<li class="awr"> '# Samples Active' shows the number of ASH samples in which the session        was found waiting for that particular event. The percentage shown       in this column is calculated with respect to wall clock time       and not total database activity. </li>
<li class="awr"> 'XIDs' shows the number of distinct transaction IDs sampled in ASH        when the session was waiting for that particular event </li>
<li class="awr"> For sessions running Parallel Queries, this section will NOT aggregate        the PQ slave activity into the session issuing the PQ. Refer to        the 'Top Sessions running PQs' section for such statistics.</li>
</ul>
<table border="1" summary="Top Sessions. . '# Samples Active' shows the number of ASH samples in which the session was found waiting for that particular event. The percentage shown in this column is calculated with respect to wall clock time and not total database activity.. 'XIDs' shows the number of distinct transaction IDs sampled in ASH when the session was waiting for that particular event. For sessions running Parallel Queries, this section will NOT aggregate the PQ slave activity into the session issuing the PQ. Refer to the 'Top Sessions running PQs' section for such statistics."><tr><th class="awrbg" scope="col">Sid, Serial#</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Event</th><th class="awrbg" scope="col">% Event</th><th class="awrbg" scope="col">User</th><th class="awrbg" scope="col">Program</th><th class="awrbg" scope="col"># Samples Active</th><th class="awrbg" scope="col">XIDs</th></tr>
<tr><td align="right" scope="row" class='awrc'>19,30969</td><td align="right" class='awrc'>25.00</td><td class='awrc'>log file parallel write</td><td align="right" class='awrc'>25.00</td>
<td class='awrc'>SYS</td><td class='awrc'>oracle@localho...domain (LGWR)</td><td align="right" class='awrc'>2/971 [  0%]</td><td align="right" class='awrc'>0</td></tr>
<tr><td align="right" scope="row" class='awrnc'>80,64543</td><td align="right" class='awrnc'>25.00</td><td class='awrnc'>CPU + Wait for CPU</td><td align="right" class='awrnc'>12.50</td>
<td class='awrnc'>SYS</td><td class='awrnc'>oracle@localho...domain (M001)</td><td align="right" class='awrnc'>1/971 [  0%]</td><td align="right" class='awrnc'>0</td></tr>
<tr><td align="right" scope="row" class='awrc'><div class="hidden">80,64543</div></td><td align="right" class='awrc'><div class="hidden">25</div></td><td class='awrc'>enq: CR - block range reuse ckpt</td><td align="right" class='awrc'>12.50</td>
<td class='awrc'><div class="hidden">SYS</div></td><td class='awrc'><div class="hidden">oracle@localho...domain (M001)</div></td><td align="right" class='awrc'>1/971 [  0%]</td><td align="right" class='awrc'>0</td></tr>
<tr><td align="right" scope="row" class='awrnc'>4,19306</td><td align="right" class='awrnc'>12.50</td><td class='awrnc'>os thread creation</td><td align="right" class='awrnc'>12.50</td>
<td class='awrnc'>SYS</td><td class='awrnc'>oracle@localho...domain (PSP0)</td><td align="right" class='awrnc'>1/971 [  0%]</td><td align="right" class='awrnc'>0</td></tr>
<tr><td align="right" scope="row" class='awrc'>18,24708</td><td align="right" class='awrc'>12.50</td><td class='awrc'>db file async I/O submit</td><td align="right" class='awrc'>12.50</td>
<td class='awrc'>SYS</td><td class='awrc'>oracle@localho...domain (DBW0)</td><td align="right" class='awrc'>1/971 [  0%]</td><td align="right" class='awrc'>0</td></tr>
<tr><td align="right" scope="row" class='awrnc'>31,48266</td><td align="right" class='awrnc'>12.50</td><td class='awrnc'>oracle thread bootstrap</td><td align="right" class='awrnc'>12.50</td>
<td class='awrnc'>SYS</td><td class='awrnc'>oracle@localho...domain (MMON)</td><td align="right" class='awrnc'>1/971 [  0%]</td><td align="right" class='awrnc'>0</td></tr>
</table><p />
<a class="awr" href="#105">Back to Top Sessions</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10320"></a>
<h3 class="awr">Top Blocking Sessions</h3>
<ul>
<li class="awr"> Blocking session activity percentages are calculated with respect to        waits on enqueues, latches and &quot;buffer busy&quot; only  </li>
<li class="awr"> '% Activity' represents the load on the database caused by        a particular blocking session </li>
<li class="awr"> '# Samples Active' shows the number of ASH samples in which the        blocking session was found active. </li>
<li class="awr"> 'XIDs' shows the number of distinct transaction IDs sampled in ASH        when the blocking session was found active.</li>
</ul>
<table border="1" summary="Top Blocking Sessions. . Blocking session activity percentages are calculated with respect to waits on enqueues, latches and &quot;buffer busy&quot; only . '% Activity' represents the load on the database caused by a particular blocking session. '# Samples Active' shows the number of ASH samples in which the blocking session was found active.. 'XIDs' shows the number of distinct transaction IDs sampled in ASH when the blocking session was found active."><tr><th class="awrbg" scope="col">Blocking Sid (Inst)</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Event Caused</th><th class="awrbg" scope="col">% Event</th><th class="awrbg" scope="col">User</th><th class="awrbg" scope="col">Program</th><th class="awrbg" scope="col"># Samples Active</th><th class="awrbg" scope="col">XIDs</th></tr>
<tr><td align="right" scope="row" class='awrc'>20,21102(     1)</td><td align="right" class='awrc'>12.50</td><td class='awrc'>enq: CR - block range reuse ckpt</td><td align="right" class='awrc'>12.50</td>
<td class='awrc'>** NOT FOUND **</td><td class='awrc'>BLOCKING SESSION NOT FOUND</td><td align="right" class='awrc'>0/971 [  0%]</td><td align="right" class='awrc'>&#160;</td></tr>
</table><p />
<a class="awr" href="#105">Back to Top Sessions</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10330"></a>
<h3 class="awr">Top Sessions running PQs</h3>

<p />
                  No data exists for this section of the report.
<p />
<a class="awr" href="#105">Back to Top Sessions</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<p />
<a class="awr" name="106"></a>
<h2 class="awr">
Top Objects/Files/Latches
</h2>
<ul>
<li class="awr"><a class="awr" href="#10340">Top DB Objects</a></li>
<li class="awr"><a class="awr" href="#10350">Top DB Files</a></li>
<li class="awr"><a class="awr" href="#10360">Top Latches</a></li>
</ul>
<a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10340"></a>
<h3 class="awr">Top DB Objects</h3>

<p />
                  No data exists for this section of the report.
<p />
<a class="awr" href="#106">Back to Top Objects/Files/Latches</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10350"></a>
<h3 class="awr">Top DB Files</h3>

<p />
                  No data exists for this section of the report.
<p />
<a class="awr" href="#106">Back to Top Objects/Files/Latches</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10360"></a>
<h3 class="awr">Top Latches</h3>

<p />
                  No data exists for this section of the report.
<p />
<a class="awr" href="#106">Back to Top Objects/Files/Latches</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<p />
<a class="awr" name="10200"></a>
<h3 class="awr">Activity Over Time</h3>
<ul>
<li class="awr"> Analysis period is divided into smaller time slots </li>
<li class="awr"> Top 3 events are reported in each of those slots </li>
<li class="awr"> 'Slot Count' shows the number of ASH samples in that slot </li>
<li class="awr"> 'Event Count' shows the number of ASH samples waiting for    that event in that slot </li>
<li class="awr"> '% Event' is 'Event Count' over all ASH samples in the analysis period</li>
</ul>
<table border="1" summary="Activity Over Time. . Analysis period is divided into smaller time slots. Top 3 events are reported in each of those slots. 'Slot Count' shows the number of ASH samples in that slot. 'Event Count' shows the number of ASH samples waiting for that event in that slot. '% Event' is 'Event Count' over all ASH samples in the analysis period"><tr><th class="awrbg" scope="col">Slot Time (Duration)</th><th class="awrbg" scope="col">Slot Count</th><th class="awrbg" scope="col">Event</th><th class="awrbg" scope="col">Event Count</th><th class="awrbg" scope="col">% Event</th></tr>
<tr><td align="right" class='awrc'>17:18:00   (2.0 min)</td><td align="right" class='awrc'>7</td><td class='awrc'>CPU + Wait for CPU</td><td align="right" class='awrc'>2</td><td align="right" class='awrc'>25.00</td></tr>
<tr><td align="right" class='awrnc'><div class="hidden">17:18:00   (2.0 min)</div></td><td align="right" class='awrnc'><div class="hidden">7</div></td><td class='awrnc'>log file parallel write</td><td align="right" class='awrnc'>2</td><td align="right" class='awrnc'>25.00</td></tr>
<tr><td align="right" class='awrc'><div class="hidden">17:18:00   (2.0 min)</div></td><td align="right" class='awrc'><div class="hidden">7</div></td><td class='awrc'>enq: CR - block range reuse ckpt</td><td align="right" class='awrc'>1</td><td align="right" class='awrc'>12.50</td></tr>
<tr><td align="right" class='awrnc'>17:24:00   (2.0 min)</td><td align="right" class='awrnc'>1</td><td class='awrnc'>db file async I/O submit</td><td align="right" class='awrnc'>1</td><td align="right" class='awrnc'>12.50</td></tr>
</table><p />
<br /><a class="awr" href="#top">Back to Top</a><p />
<p />
End of Report
</body></html>


















