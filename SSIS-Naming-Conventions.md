In 2006 [Jamie Thomson](http://sqlblog.com/blogs/jamie_thomson/) came up with [naming conventions](http://sqlblog.com/blogs/jamie_thomson/archive/2012/01/29/suggested-best-practises-and-naming-conventions.aspx) for SSIS tasks and data flow components. These naming conventions makes your packages and logs more readable. Five versions and a decade later a few tasks and components disappeared, but there are also almost 40 new tasks and components by Microsoft. This page show a new complete list with prefix suggestions for all new tasks and components (marked with *).

**Tasks and Containers**
* FLC      For Loop Container 
* FELC     Foreach Loop Container 
* SEQC     Sequence Container 
* AXS      ActiveX Script 
* ASE      Analysis Services Execute DDL Task 
* ASP      Analysis Services Processing Task 
* ADT      Azure Blob Download Task *
* AUT      Azure Blob Upload Task *
* ACCT     Azure HDInsight Create Cluster Task *
* ACDT     Azure HDInsight Delete Cluster Task *
* AHT      Azure HDInsight Hive Task *
* APT      Azure HDInsight Pig Task *
* BACKUP   Back Up Database Task *
* BLK      Bulk Insert Task 
* CDC      CDC Control Task *
* CHECKDB  Check Database Integrity Task *
* DFT      Data Flow Task 
* DMQ      Data Mining Query Task 
* DPT      Data Profiling Task *
* EPT      Execute Package Task 
* EPR      Execute Process Task 
* AGENT    Execute SQL Server Agent Job Task *
* SQL      Execute SQL Task 
* TSQL     Execute T-SQL Statement Task *
* EXPR     Expression Task 
* FSYS     File System Task 
* FTP      FTP Task 
* HFSYS    Hadoop File System Task *
* HIVE     Hadoop Hive Task *
* PIG      Hadoop Pig Task *
* HISTCT   History Cleanup Task *
* MAINCT   Maintenance Cleanup Task *
* MSMQ     Message Queue Task 
* NOT      Notify Operator Task *
* REBIT    Rebuild Index Task *
* REOIT    Reorganize Index Task *
* SCR      Script Task 
* SMT      Send Mail Task 
* SHRINKDB Shrink Database Task *
* TDB      Transfer Database Task 
* TEM      Transfer Error Messages Task 
* TJT      Transfer Jobs Task 
* TLT      Transfer Logins Task 
* TSP      Transfer Master Stored Procedures Task 
* TSO      Transfer SQL Server Objects Task 
* STAT     Update Statistics Task *
* WST      Web Service Task 
* WMID     WMI Data Reader Task 
* WMIE     WMI Event Watcher Task 
* XML      XML Task 


**Data Flow Components**
* ADO_SRC   ADO NET Source *
* AB_SRC    Azure Blob Source *
* CDC_SRC   CDC Source *
* DR_SRC    DataReader Source 
* EX_SRC    Excel Source 
* FF_SRC    Flat File Source 
* HDFS_SRC  HDFS File Source *
* ODATA_SRC OData Source *
* ODBC_SRC  ODBC Source *
* OLE_SRC   OLE DB Source 
* RF_SRC    Raw File Source 
* XML_SRC   XML Source 
* AGG       Aggregate 
* AUD       Audit 
* BDD       Balanced Data Distributor *
* CCH       Cache Transform *
* CDCS      CDC Splitter *
* CHM       Character Map 
* CSPL      Conditional Split 
* CPYC      Copy Column 
* DCNV      Data Conversion 
* DMQ       Data Mining Query 
* DER       Derived Column 
* DQSC      DQS Cleansing *
* EXPC      Export Column 
* FZG       Fuzzy Grouping 
* FZL       Fuzzy Lookup 
* IMPC      Import Column 
* LKP       Lookup 
* MRG       Merge 
* MRGJ      Merge Join 
* MLT       Multicast 
* CMD       OLE DB Command 
* PSMP      Percentage Sampling 
* PVT       Pivot 
* CNT       Row Count 
* RSMP      Row Sampling 
* SCR       Script Component 
* SCD       Slowly Changing Dimension 
* SRT       Sort 
* TEX       Term Extraction 
* TEL       Term Lookup 
* ALL       Union All 
* UPVT      Unpivot 
* ADO_DST   ADO NET Destination *
* AB_DST    Azure Blob Destination *
* DMMT_DST  Data Mining Model Training 
* DS_DST    Data Streaming Destination *
* DR_DST    DataReaderDest 
* DP_DST    Dimension Processing 
* EX_DST    Excel Destination 
* FF_DST    Flat File Destination 
* HDFS_DST  HDFS File Destination *
* ODBC_DST  ODBC Destination *
* OLE_DST   OLE DB Destination 
* PP_DST    Partition Processing 
* RF_DST    Raw File Destination 
* RS_DST    Recordset Destination 
* SSC_DST   SQL Server Compact Destination *
* SS_DST    SQL Server Destination 
