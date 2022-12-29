# DAG: reddit_get_api_data
## Overview
The Dag gets data from the Reddit API in a JSON format and stores them in AWS S3. In more detail, the main operator reads the subreddit names and types from [subreddits_vars.py](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/helpers/subreddits_vars.py) and performs serial requests to the API with limit 100, using the [SubredditAPI](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/helpers/request_reddit_data.py) custom class. When all requests are complete, the data gets written to the `reddit-project-data` S3 bucket in the `raw-json-logs` folder.

## Code
https://github.com/dsavg/capstone-data-engineering-project/tree/master/dags/reddit_api

## Graph
![dag](https://github.com/dsavg/capstone-data-engineering-project/blob/master/imgs/reddit_get_api_data_dag.png)

## Tasks
* `begin_execution`: uses the [DummyOperator](https://airflow.apache.org/docs/apache-airflow/2.3.1/_modules/airflow/operators/dummy_operator.html#DummyOperator) operator to indicate the start of the DAG.
* `get_reddit_data`: uses the [RedditΤoS3Operator](https://github.com/dsavg/capstone-data-engineering-project/blob/master/plugins/operators/reddit_api.py) custom operator to fetch trending world-news subreddit data and store them in AWS S3 in JSON format.
* `end_execution`: uses the [DummyOperator](https://airflow.apache.org/docs/apache-airflow/2.3.1/_modules/airflow/operators/dummy_operator.html#DummyOperator) operator to indicate the end of the DAG.

## Output Data
The DAG creates and store JSON data to s3, as seen in the screenshot below
![s3](https://github.com/dsavg/capstone-data-engineering-project/blob/master/imgs/s3_json.png)

## Task Execution Output Logs
> `get_reddit_data`

![output](https://github.com/dsavg/capstone-data-engineering-project/blob/master/imgs/get_reddit_data_dag_output.png)