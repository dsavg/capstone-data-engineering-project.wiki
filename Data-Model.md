# Data Model
https://github.com/dsavg/capstone-data-engineering-project/blob/master/scripts/data-model-explained.ipynb

## 1. Data source
Using the Reddit API to fetch new and trending subreddits, by name. 

## 2. Database
### 2.1 Schema
For this project we are creating a schema named `reddit` in AWS Redshift, to store our data model. In the table below, one can see all the tables available in the schema.

### 2.2 Star Schema
**Dimensions**  
Trying to answer the, 
* who? **creators**
* what? **posts**, **subreddits**
* when? **dates**
* where? No such info in our data source

**Fact**  
The observation or event, something we can measure
* number of comments	
* number of crossposts	
* score	
* number of awards received	
* number of upvote	
* upvote ratio

We make sense of the fact by using the dimension tables. 

### 2.3 Tables
```
+----+---------------------+--------------+
|    | table_name          | table_type   |
|----+---------------------+--------------|
|  0 | creators_d          | BASE TABLE   |
|  1 | creators_snapshot   | BASE TABLE   |
|  2 | dwr_dates           | BASE TABLE   |
|  3 | posts_d             | BASE TABLE   |
|  4 | posts_snapshot      | BASE TABLE   |
|  5 | reddit_fact         | BASE TABLE   |
|  6 | reddit_logs         | BASE TABLE   |
|  7 | staging_dwr_dates   | BASE TABLE   |
|  8 | staging_reddit_logs | BASE TABLE   |
|  9 | subreddits_d        | BASE TABLE   |
| 10 | subreddits_snapshot | BASE TABLE   |
+----+---------------------+--------------+
```
### 2.4 Table relationships
<div>
<img src="https://raw.githubusercontent.com/dsavg/capstone-data-engineering-project/master/imgs/tables.png" width="800"/>
</div>

### 2.5 Helper Tables
<div>
<img src="https://github.com/dsavg/capstone-data-engineering-project/blob/master/imgs/helper_tables.png"/>
</div>
