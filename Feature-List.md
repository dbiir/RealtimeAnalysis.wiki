### Feature List
#### Customized SQL Syntax
* CREATE TABLE table(a, b, c, d...) [PARTITION BY (a)] RANGE PARTITION BY (b)
* LOAD FROM 'hdfs://path' AS table DELIMITED BY '|'

#### Presto HDFS Connector
Connector supports reading from HDFS with schema provided by MetaServer.