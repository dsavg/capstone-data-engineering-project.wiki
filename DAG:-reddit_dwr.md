## Overview
DAG to create the data model for Reddit data in Redshift.

## Code
https://github.com/dsavg/capstone-data-engineering-project/tree/master/dags/reddit_dwr

## Graph
![dag](https://github.com/dsavg/capstone-data-engineering-project/blob/master/imgs/reddit_dwr_dag.png)

## Tasks
* `begin_execution`: uses the [DummyOperator](https://airflow.apache.org/docs/apache-airflow/2.3.1/_modules/airflow/operators/dummy_operator.html#DummyOperator) operator to indicate the start of the DAG.
* `reddit_data_sensor`: uses the [RedshiftTableCheck](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/redshift_table_partition_check.py) custom operator to check if the `reddit.reddit_logs` has data for the date of the execution.
* `load_creator_snapshot`: uses the [RedshiftOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/redshift_op.py) operator that executes the [creators_snapshot.sql](https://github.com/dsavg/capstone-data-engineering-project/blob/master/dags/reddit_dwr/resources/creators_snapshot.sql) query to create the `reddit.creators_snapshot` table.
* `creator_snapshot_table_quality_checks`: uses the [DataQualityOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/data_quality.py) custom operator that ensured data is present in the `reddit.creators_snapshot` table for the execution date, ensuring the prior task was successful.
* `load_creator_dimension`: uses the [RedshiftOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/redshift_op.py) operator that executes the [creators_dimension.sql](https://github.com/dsavg/capstone-data-engineering-project/blob/master/dags/reddit_dwr/resources/creators_dimension.sql) query to create the `reddit.creators_d` table.
* `creator_dimension_table_quality_checks`: uses the [DataQualityOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/data_quality.py) custom operator that ensures no Null values for primary keys and more than 0 records on tables.
* `load_posts_snapshot`: uses the [RedshiftOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/redshift_op.py) operator that executes the [posts_snapshot.sql](https://github.com/dsavg/capstone-data-engineering-project/blob/master/dags/reddit_dwr/resources/posts_snapshot.sql) query to create the `reddit.post_snapshot` table.
* `posts_snapshot_table_quality_checks `: uses the [DataQualityOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/data_quality.py) custom operator that ensured data is present in the `reddit.posts_snapshot` table for the execution date, ensuring the prior task was successful.
* `load_posts_dimension`: uses the [RedshiftOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/redshift_op.py) operator that executes the [posts_dimension.sql](https://github.com/dsavg/capstone-data-engineering-project/blob/master/dags/reddit_dwr/resources/posts_dimension.sql) query to create the `reddit.post_d` table.
* `posts_dimension_table_quality_checks`: uses the [DataQualityOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/data_quality.py) custom operator that ensures no Null values for primary keys and more than 0 records on tables.
* `load_subreddit_snapshot`: uses the [RedshiftOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/redshift_op.py) operator that executes the [subreddit_snapshot.sql](https://github.com/dsavg/capstone-data-engineering-project/blob/master/dags/reddit_dwr/resources/subreddit_snapshot.sql) query to create the `reddit.subreddit_snapshot` table.
* `subreddits_snapshot_table_quality_checks`: uses the [DataQualityOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/data_quality.py) custom operator that ensured data is present in the `reddit.subreddits_snapshot` table for the execution date, ensuring the prior task was successful.
* `load_subreddit_dimension`: uses the [RedshiftOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/redshift_op.py) operator that executes the [subreddit_dimension.sql](https://github.com/dsavg/capstone-data-engineering-project/blob/master/dags/reddit_dwr/resources/subreddit_dimension.sql) query to create the `reddit.subreddit_d` table.
* `subreddit_dimension_table_quality_checks`: uses the [DataQualityOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/data_quality.py) custom operator that ensures no Null values for primary keys and more than 0 records on tables.
* `load_fact_table`: uses the [RedshiftOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/redshift_op.py) operator that executes the [fact_table.sql](https://github.com/dsavg/capstone-data-engineering-project/blob/master/dags/reddit_dwr/resources/fact_table.sql) query to create the `reddit.reddit_fact` table. query to
* `fact_table_quality_checks`: uses the [DataQualityOperator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/data_quality.py) operator that ensures no Null values for primary keys and more than 0 records on tables.
* `end_execution`: uses the [DummyOperator](https://airflow.apache.org/docs/apache-airflow/2.3.1/_modules/airflow/operators/dummy_operator.html#DummyOperator) operator to indicate the end of the DAG.

## Dependencies
The DAG is dependent on the existence of the `reddit.reddit_logs` and `reddit.dwr_dates`

> `reddit_data_sensor`

![img](https://github.com/dsavg/capstone-data-engineering-project/blob/master/imgs/reddit_data_sensor_output.png)

## Output Data
The DAG creates the following tables 
* `reddit.creators_d`
* `reddit.creators_snapshot`
* `reddit.posts_d`
* `reddit.posts_snapshot` 
* `reddit.subreddits_d`
* `reddit.subreddits_snapshot` 
* `reddit.reddit_fact`

## Task Execution Output Logs
> `creator_snapshot_table_quality_checks`

![img](https://github.com/dsavg/capstone-data-engineering-project/blob/master/imgs/creator_snapshot_table_quality_checks_output.png)

> `creator_dimension_table_quality_checks`

![img](https://github.com/dsavg/capstone-data-engineering-project/blob/master/imgs/creator_dimension_table_quality_checks_output.png)

> `posts_snapshot_table_quality_checks`

![img](https://github.com/dsavg/capstone-data-engineering-project/blob/master/imgs/posts_snapshot_table_quality_checks_output.png)

> `posts_dimension_table_quality_checks `

![img](https://github.com/dsavg/capstone-data-engineering-project/blob/master/imgs/posts_dimension_table_quality_checks_output.png)

> `subreddits_snapshot_table_quality_checks`

![img](https://github.com/dsavg/capstone-data-engineering-project/blob/master/imgs/subreddits_snapshot_table_quality_checks_output.png)

> `subreddit_dimension_table_quality_checks`

![img](https://github.com/dsavg/capstone-data-engineering-project/blob/master/imgs/subreddit_dimension_table_quality_checks_output.png)

> `fact_table_quality_checks`

![img](https://github.com/dsavg/capstone-data-engineering-project/blob/master/imgs/fact_table_quality_checks_output.png)