This sections addresses a few write up justifications as requested per Udacity's rubric.  

## Scenarios
### 1. The data was increased by 100x.  
Since we are managing the amount of responses we are getting from the Reddit API, an increase by 100x of the data should be caused by someone manually increasing the limit of requests. In that case, S3 should be able to easily handle the increase, since the data is already partitioned by date. The EMR cluster can easily be scaled up in order to handle the increase in the data volume. Finally, if a degraded performance is observed on the Redshift cluster, we can increase the node size and the number of nodes.

### 2. The pipelines would be run on a daily basis by 7 am every day.
There is a cron expression for all DAGs to get triggered at 7am PST every day. Since data sensors are put in place in the DAGs, they will only run after their dependencies are completeand not in parallel.

### 3. The database needed to be accessed by 100+ people.
The Redshift Cluster can be configured to handle 100+ users with concurrent query requests. 
  
## Additional Justifications
### 1. Technology used justification  
* `Airflow`: open source and easy to configure.   
* `AWS S3`: scalable, performant, and secure data storage solution.   
* `AWS EMR`: great data processing solution, which is scalable and can be configured to use Spark and Hadoop.   
* `PySpark`: easy to process large data with Python.   
* `AWS Redshift`: relational database that is scalable and allows queries from multiple users    

### 2. Why do you use star schema? Does it have any advantage compared to other schemas?
A star schema is used for this project to denormalize subreddit data into a fact and dimensions tables.

### 3. How often the data should be updated?  
The DAGs are scheduled to run on a daily basis. In case one updates the data manually, by triggering a backfill for a given date, the original data will be overwritten. Note that in case the reddit_get_api_data DAG gets updated, the new data might differ from the original, since they represent a snapshot of the most popular subreddits at the time of the request. 

### 4. Provide evidence that the ETL has processed the result in the final data model.
* https://github.com/dsavg/capstone-data-engineering-project/blob/master/scripts/data-model-explained.ipynb
* https://github.com/dsavg/capstone-data-engineering-project/wiki/DAG:-reddit_dwr#task-execution-output-logs

### 5. Show that your project uses at least one million lines of data.
```
>> Table Name
reddit.reddit_logs
>> Row Count
+----+------------+
|    |      count |
|----+------------|
|  0 | 1.0134e+06 |
+----+------------+
```
source: https://github.com/dsavg/capstone-data-engineering-project/blob/master/scripts/data-model-explained.ipynb

### 6. Add at least one more data source.
```
>> Table Name
reddit.reddit_logs
```
![s3_json](https://github.com/dsavg/capstone-data-engineering-project/blob/master/imgs/s3_raw_logs.png)
![s3_parquet](https://github.com/dsavg/capstone-data-engineering-project/blob/master/imgs/s3_parquet.png)

```
>> Table Name
reddit.dwr_dates
```
![s3_dwr_dates](https://github.com/dsavg/capstone-data-engineering-project/blob/master/imgs/s3_dwr_dates.png)

