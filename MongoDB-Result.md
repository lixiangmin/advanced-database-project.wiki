On this page, we offer the performance evaluation of MongoDB, including CURD operation.

# Environment


# Configuration
We use Docker for MongoDB deployment and evaluation with the configuration of 4 core CPU and 4GB memory.
To deploy the MongoDB container, run the following commands in the shell:

```shell
docker pull mongo
docker run -itd --name mongo -p 27017:27017 --cpus 4 --memory 8g mongo
docker exec -it mongo mongo admin

# swtich DB
use full_movie_lens
```



# Evaluation

### Select movies released after 2020
i.e., 查找2000年之后上映的全部电影
```shell
# return beautified results
db.movies_metadata.find({"release_date" : {$gte:ISODate('2000-01-01T00:00:00Z')}}).pretty()

# return the results count: 23989
db.movies_metadata.find({"release_date" : {$gte:ISODate('2000-01-01T00:00:00Z')}}).count()

# return the time cost: 50 ms
db.movies_metadata.find({"release_date" : {$gte:ISODate('2000-01-01T00:00:00Z')}}).explain("executionStats")
```

### Select all comedies
i.e., 查找所有的喜剧片
```shell
# return beautified results
db.movies_metadata.find({"genres":{
        "id": 35,
        "name": "Comedy"
    }}).pretty()

# return the results count: 13176
db.movies_metadata.find({"genres":{
        "id": 35,
        "name": "Comedy"
    }}).pretty()

# return the time cost: 48 ms
db.movies_metadata.find({"genres":{
        "id": 35,
        "name": "Comedy"
    }}).explain("executionStats")
```

### 查找平均评分4.0以上的电影（利用关系和节点并运算的查询[嵌套查询]）
### 查找用户Id为2的用户喜欢评价的所有电影流派 (跨节点查询）
### 出现次数最多的20个关键字所涉及的电影
### 10部电影Id['862','8844','15602','31357','11862','949','11860','45325','9091','710'] 中工作的crew信息(union)
### 所有电影中工作的全部crew信息（union）


### 更新userId <= 23000 的所有用户评分为5.0
### 删除userId <= 23000 的所有用户评分

