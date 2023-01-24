### Overview
1. Create EMR cluster with Spark and Hadoop. Link spark metadata to Glue.
2. Get ghactivity data
3. Upload data.
4. Try out cli (`spark-shell`, `pyspark`), notebook (`Jupiter`)


### Data source
Source https://www.gharchive.org/<br>
In s3 bucket: s3://itv-guthub/landing/ghactivity<br>
In master node:
```bash
## see bucket
hdfs dfs -ls s3://itv-guthub/landing/ghactivity
## download files
wget <see on gharchive.org>
## upload to the bucket
hdfs dfs -copyFromLocal * s3://itv-github/landing/ghactivity
```

### Glue catalogue
Glue - serverless data integration service.
Can make S3, RDS, Dynamo as a table in a catalog. 

When creating a cluster we may set up `AWS Glue Data Catalog settings(optional)` -> check `Use for Spark table metadata`. It makes accessible resources via Glue from EMR.
```bash
spark-sql --master yarn
```

### spark-sql
With running EMR cluster, connect to Master node of the cluster.
```bash
## Launch spark-sql session with Yarn
spark-sql
## Against Glue catalog
SHOW databases;
USE retail_db;
SHOW tables;
DESCRIBE FORMATTER orders;
SELECT * from orders LIMIT 10;
```
### PySpark in AWS EMR

With running EMR cluster, connect to Master node of the cluster.
```bash
## list files from S3
## alternative: hadoop fs -ls 
## alternative: aws s3 ls s3://...
hdfs dfs -ls s3://itv-retail/retail_db_json/orders

## launch CLI in Yarn mode
pyspark

## read via PySpark
spark.read.json('s3://itv-retail/retail_db_json/orders').printSchema()
spark.read.json('s3://itv-retail/retail_db_json/orders').show()
spark.read.json('s3://itv-retail/retail_db_json/orders').count()
```

**Group by and count**
```python
from pyspark.sql.functions import *
orders = spark.read.json('s3://itv-retail/retail_db_json/orders') ## DataFrame
orders.groupBy('order_status').count().show() ## shows countBy status
+--------------+-----+
|  order_status|count|
+--------------+-----+
|     CANCELLED| 1428|
|      COMPLETE|22899|
+--------------+-----+

>>> orders.groupBy(lower('order_status')).count().show() ## shows order_status in lower case
```

*Same with Spark shell (scala)*
```
spark-shell
scala> spark.read.json("s3://itv-retail/retail_db_json/orders").printSchema
scala> spark.read.json("s3://itv-retail/retail_db_json/orders").show

scala> val orders = spark.read.json("s3://itv-retail/retail_db_json/orders") ## dataframe
scala> orders.groupBy("order_status").count.show
scala> orders.groupBy(lower(col("order_status"))).count.show
##                  same as ^
scala> orders.groupBy(lower($"order_status")).count.show
```

### Notebook
Create a cluster with JupiterEnterpriseGateway.