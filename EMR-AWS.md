### Glue catalogue
Can make S3, RDS, Dynamo as a table in a catalog. Provides data integration.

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