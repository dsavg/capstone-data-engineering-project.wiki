# Data Engineering Project: Data Warehouse to Analyze Subreddits

The goal of this project is to create a Data Warehouse to analyze trending and new subreddits using Airflow.

The project uses the Reddit API to get subreddits and stores them on AWS S3 in JSON format. Data processing happens on an EMR cluster on AWS using PySpark and processed data gets stored on AWS S3 in parquet format. Finally, the data gets inserted into AWS Redshift, gets denormalized to create fact and dimension tables.

## DAGs
[DAG: reddit_get_api_data](https://github.com/dsavg/capstone-data-engineering-project/wiki/DAG:-reddit_get_api_data)  
[DAG: reddit_processing](https://github.com/dsavg/capstone-data-engineering-project/wiki/DAG:-reddit_processing)



