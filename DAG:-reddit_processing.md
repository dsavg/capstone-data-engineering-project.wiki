# DAG: reddit_processing
## Overview
The DAG reads Reddit JSON logs from AWS S3, denormalizes all wanted fields using PySpark on an AWS EMR cluster, and stores them back in S3 in a parquet format. The final data gets stored in the `reddit-project-data` S3 bucket under the `reddit-data` folder.

## Code
https://github.com/dsavg/capstone-data-engineering-project/tree/master/dags/reddit_processing

## Graph
![dag](https://github.com/dsavg/capstone-data-engineering-project/blob/master/imgs/reddit_processing_dag.png)

## Tasks
* `begin_execution`: uses the [DummyOperator](https://airflow.apache.org/docs/apache-airflow/2.3.1/_modules/airflow/operators/dummy_operator.html#DummyOperator) operator to indicate the start of the DAG.
* `reddit_s3_data_sensor`: uses the [S3PartitionCheck](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/s3_partition_check.py) custom operator to check if the date partition exists in S3. The task fails and retries if data does not exist yet. 
* `script_to_s3`: uses the [PythonOperator](https://airflow.apache.org/docs/apache-airflow/stable/_modules/airflow/operators/python.html#PythonOperator) operator to copy the [s3_to_parquet.py](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/helpers/s3_to_parquet.py) PySpark script to S3 to execute on EMR in later task.
* `create_emr_cluster`: uses the [EmrCreateJobFlowOperator](https://airflow.apache.org/docs/apache-airflow-providers-amazon/stable/_modules/airflow/providers/amazon/aws/operators/emr.html#EmrCreateJobFlowOperator) operator to create an EMR cluster in AWS with [JOB_FLOW_OVERRIDES](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/helpers/emr_utils.py) settings.
* `add_steps`: uses the [EmrAddStepsOperator](https://airflow.apache.org/docs/apache-airflow-providers-amazon/stable/_modules/airflow/providers/amazon/aws/operators/emr.html#EmrAddStepsOperator) operator to exectute the [s3_to_parquet.py](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/helpers/s3_to_parquet.py) on the EMR cluster.
* `watch_step`: uses the [EmrStepSensor](https://airflow.apache.org/docs/apache-airflow/1.10.13/_modules/airflow/contrib/sensors/emr_step_sensor.html) operator to wait the prior EMR steps to complete.
* `terminate_emr_cluster`: uses the [EmrTerminateJobFlowOperator](https://airflow.apache.org/docs/apache-airflow/1.10.14/_modules/airflow/contrib/operators/emr_terminate_job_flow_operator.html) operator to terminate the EMR cluster created earlier.
* `end_execution`: uses the [DummyOperator](https://airflow.apache.org/docs/apache-airflow/2.3.1/_modules/airflow/operators/dummy_operator.html#DummyOperator) operator to indicate the end of the DAG.

## Dependencies
The DAG is dependent on the existence of JSON files in S3, which is ensured by the `reddit_s3_data_sensor` task

## Output Data
The DAG creates and stores parquet formatted data data to S3, as seen in the screenshot below
![s3](https://github.com/dsavg/capstone-data-engineering-project/blob/master/imgs/s3_parquet.png)

## Task Execution Output Logs
> `reddit_s3_data_sensor`

![output](https://github.com/dsavg/capstone-data-engineering-project/blob/master/imgs/reddit_s3_data_sensor_output.png)

> `watch_step`

![output](https://github.com/dsavg/capstone-data-engineering-project/blob/master/imgs/reddit_processing_output.png)