# SQL Server Tips

**SQL Execution Stat**

	SELECT TOP 1000
	QS.creation_time, 
	QS.last_execution_time, 
	QS.total_worker_time/QS.execution_count AS avg_worker_time, 
	QS.execution_count, 
	QS.total_worker_time, 
	QS.last_worker_time, 
	QS.max_worker_time, 
	QS.min_worker_time,
	SUBSTRING(ST.text,(QS.statement_start_offset/2)+1, 
	((CASE QS.statement_end_offset WHEN -1 THEN DATALENGTH(st.text) 
	ELSE QS.statement_end_offset END - QS.statement_start_offset)/2) + 1 
	) AS statement_text, 
	ST.text
	FROM 
	sys.dm_exec_query_stats QS 
	CROSS APPLY 
	sys.dm_exec_sql_text(QS.sql_handle) ST 
	WHERE 
	QS.creation_time BETWEEN '2015-08-03 09:00:00' AND '2015-10-03 11:00:00' 
	--AND ST.text LIKE '%%' 
	ORDER BY 
	QS.last_execution_time DESC