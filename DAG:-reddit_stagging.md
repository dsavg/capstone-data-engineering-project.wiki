## Overview
DAG to stage data sources to Redshift.

## Code
https://github.com/dsavg/capstone-data-engineering-project/tree/master/dags/reddit_stagging

## Graph
![dag](https://github.com/dsavg/capstone-data-engineering-project/blob/master/imgs/reddit_stagging_dag.png)

## Tasks
* `begin_execution`: uses the [DummyOperator](https://airflow.apache.org/docs/apache-airflow/2.3.1/_modules/airflow/operators/dummy_operator.html#DummyOperator) operator to indicate the start of the DAG.
* `create_reddit_schema`: uses the [RedshiftOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/redshift_op.py) operator that executes the [create_schema.sql](https://github.com/dsavg/capstone-data-engineering-project/blob/master/dags/reddit_stagging/resources/create_schema.sql) query to create the `reddit` schema, if it does not already exist.
* `reddit_s3_data_sensor`: uses the [S3PartitionCheck](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/s3_partition_check.py) custom operator to check if the data partition exists in S3. The task fails and retries if data does not exist.
* `create_staging_table`: uses the [RedshiftOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/redshift_op.py) operator that executes the [create_staging_table.sql](https://github.com/dsavg/capstone-data-engineering-project/blob/master/dags/reddit_stagging/resources/create_staging_table.sql) query to to create the `reddit.staging_reddit_logs` table.
* `stage_reddit_data`: uses the [StageToRedshiftOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/stage_redshift.py) custom operator to copy the parquet data stored in S3 under the `s3://reddit-project-data/reddit-data/date=*` path to Redshift.
* `load_reddit_data`: uses the [RedshiftOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/redshift_op.py) operator that executes the [reddit_logs.sql](https://github.com/dsavg/capstone-data-engineering-project/blob/master/dags/reddit_stagging/resources/reddit_logs.sql) query to create the `reddit.reddit_logs` table.
* `create_stagging_dwr_dates_table`: uses the [RedshiftOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/redshift_op.py) operator that executes the [create_staging_dwr_dates_table.sql](https://github.com/dsavg/capstone-data-engineering-project/blob/master/dags/reddit_stagging/resources/create_staging_dwr_dates_table.sql) query to to create the `reddit.staging_dwr_dates` table.
* `stage_dwr_dates`: uses the [StageToRedshiftOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/stage_redshift.py) custom operator to copy the csv data stored in S3 under the `s3://reddit-project-data/dwr/dates.csv` path to Redshift.
* `load_dwr_date`: uses the [RedshiftOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/redshift_op.py) operator that executes the [dwr_dates_table.sql](https://github.com/dsavg/capstone-data-engineering-project/blob/master/dags/reddit_stagging/resources/dwr_dates_table.sql) query to create the `reddit.dwr_dates` table.
* `end_execution`: uses the [DummyOperator](https://airflow.apache.org/docs/apache-airflow/2.3.1/_modules/airflow/operators/dummy_operator.html#DummyOperator) operator to indicate the end of the DAG.

## Dependencies
The DAG is dependent on the existence of parquet files in S3, which is ensured by the `reddit_s3_data_sensor` task. In addition, the [create_dates_and_holiday_dataset.ipynb](https://github.com/dsavg/capstone-data-engineering-project/blob/master/scripts/create_dates_and_holiday_dataset.ipynb) script creates the `reddit.dwr_dates` table, which includes all dates relates fields, like day, day of week, week of year, and year as well as the holidays for the top 5 countries using Reddit (US, UK, Canada, Australia, Germany)

## Output Data
The DAG creates the following tables 
* `reddit.staging_reddit_logs`
* `reddit.staging_dwr_dates`
* `reddit.dwr_dates`
* `reddit.reddit_logs` 

## Task Execution Output Logs
> `reddit_s3_data_sensor`

![output](https://github.com/dsavg/capstone-data-engineering-project/blob/master/imgs/reddit_s3_data_sensor_v2_output.png)