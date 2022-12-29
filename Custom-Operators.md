[RedditΤoS3Operator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/reddit_api.py): Operator to get API Reddit data and store them in S3 in JSON format.  

[S3PartitionCheck](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/s3_partition_check.py): Operator to check if the date partition exists in S3 path.  

[StageToRedshiftOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/stage_redshift.py): Operator to load parquet from S3 to Redshift. 

[RedshiftOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/redshift_op.py): is the [PostgresOperator](https://airflow.apache.org/docs/apache-airflow-providers-postgres/stable/operators/postgres_operator_howto_guide.html) modified to turn the `sql` and `params` fields to templated fields. 

[RedshiftTableCheck](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/redshift_table_partition_check.py): Operator to check if the date partition exists in a given table in Redshift.
 
[DataQualityOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/data_quality.py): Operator to check if the data output is as expected. 
