	
2026-08-09T14:22:31Z INFO order-gw latency_ms=42 status=ok
2026-08-09T14:22:33Z ERROR order-gw latency_ms=1503 status=timeout 
2026-08-09T14:22:34Z WARN risk-svc latency_ms=890 status=degraded malformed line that should not crash anything

- sorted order 

one log file 

3 flag 
count_log_line
- read flie 
- total number of line
-  count the log  by level   ( default all   and pass the level_id)
	- info -- 1
	- warn -- 2 
	- error -- 3

latency
- avg p90 p99
	- by ? latency_ms=42 
	- ---n = 5 
	- slowest 5 entry
	- input 
		- log level  ( higher level ) 
			- error
		- N ( number of entry)
		- default 
			- all log level
			- all file 


inof 
- 1

warn 
- 1 and 2 
erorr 
- 1 and 2 and 3 

- python output 


good to have 

- directory 
	- ti should process 

- directory
	- abc.log
	- 

log_monitor



- read the logs 
	- format string and transform to List
- perform the commend 
- 

- -f file name 

