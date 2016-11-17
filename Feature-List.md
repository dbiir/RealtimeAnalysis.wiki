### Feature List
#### Customized SQL Syntax
* Fiber Partition
CREATE FUNCTION myfunc;

CREATE TABLE table(a, b, c, d...) FIBER PARTITION BY (a) USING FUNCTION myfunc TIMESTAMP BY (b);
* LOAD FROM 'hdfs://path' AS table DELIMITED BY '|'

#### Presto HDFS Connector
Connector supports reading from HDFS with schema provided by MetaServer.