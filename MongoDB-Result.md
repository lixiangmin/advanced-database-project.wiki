On this page, we offer the performance evaluation of MongoDB, including CURD operations.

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
## Create
| Num  | Collection name | Row count  | Insert time (s)    |
| ---- | --------------- | ---------- | ------------------ |
| 1    | credit          | 45,447     | 6.53911018371582   |
| 2    | keywords        | 46,419     | 0.807781457901001  |
| 3    | links           | 45,853     | 0.4604940414428711 |
| 4    | movies_metadata | 45,433     | 1.9671862125396729 |
| 5    | ratings         | 26,117,932 | 326.0406918525696  |


## Retrieve
### 1 Select movies released after 2020
i.e., 查找2000年之后上映的全部电影
```shell
# return beautified results
db.movies_metadata.find({"release_date" : {$gte:ISODate('2000-01-01T00:00:00Z')}}).pretty()

# return the results count: 23989
db.movies_metadata.find({"release_date" : {$gte:ISODate('2000-01-01T00:00:00Z')}}).count()

# return the time cost: 50 ms
db.movies_metadata.find({"release_date" : {$gte:ISODate('2000-01-01T00:00:00Z')}}).explain("executionStats")
```

### 2 Select all comedies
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
    }}).count()

# return the time cost: 48 ms
db.movies_metadata.find({"genres":{
        "id": 35,
        "name": "Comedy"
    }}).explain("executionStats")
```

### 3 Select all movies with an average rating of 4.0 or higher
i.e., 查找平均评分4.0以上的电影
```
db.ratings.aggregate(
[{$group: {
 _id: '$movieId',
 average: {
  $avg: '$rating'
 }
}}, {$match: {
 average: {
  $gt: 4
 }
}}, {$lookup: {
 from: 'movies_metadata',
 localField: '_id',
 foreignField: '_id',
 as: 'movie_info'
}}]
)
```


### 4 查找用户Id为2的用户喜欢评价的所有电影流派 (跨节点查询）
```
db.ratings.aggregate(
[{$match: {
 userId: 2
}}, {$lookup: {
 from: 'movies_metadata',
 localField: 'movieId',
 foreignField: '_id',
 as: 'movie_info'
}}, {$project: {
 metadata: {
  $arrayElemAt: [
   '$movie_info',
   0
  ]
 }
}}, {$addFields: {
 genere: '$metadata.genres'
}}, {$project: {
 genere: 1
}}, {$unwind: {
 path: '$genere'
}}, {$group: {
 _id: '$genere'
}}]
)
```

### 5 出现次数最多的20个关键字所涉及的电影
```
db.keywords.aggregate(
    [{$unwind: {
        path: '$keywords'
    }}, {$group: {
        _id: '$keywords.id',
        sum: {$sum: 1
              }
    }}, {$sort: {
        sum: -1
    }}, {$limit: 20}, {$lookup: {
        from: 'keywords',
        localField: '_id',
        foreignField: 'keywords.id',
        as: 'data'
    }}, {$unwind: {
        path: '$data'
    }}, {$addFields: {
        movie_id: '$data.id'
    }}, {$project: {
        data: 0
    }}, {$lookup: {
        from: 'movies_metadata',
        localField: 'movie_id',
        foreignField: '_id',
        as: 'movie_data'
    }}, {$project: {
        metadata: {$arrayElemAt: [
            '$movie_data',
            0
        ]
        }
    }}, {$group: {
        _id: '$metadata'
    }}]
)
db.keywords.aggregate(
    [{$unwind: {
        path: '$keywords'
    }}, {$group: {
        _id: '$keywords.id',
        sum: {$sum: 1
              }
    }}, {$sort: {
        sum: -1
    }}, {$limit: 20}, {$lookup: {
        from: 'keywords',
        localField: '_id',
        foreignField: 'keywords.id',
        as: 'data'
    }}, {$unwind: {
        path: '$data'
    }}, {$addFields: {
        movie_id: '$data.id'
    }}, {$project: {
        data: 0
    }}, {$lookup: {
        from: 'movies_metadata',
        localField: 'movie_id',
        foreignField: '_id',
        as: 'movie_data'
    }}, {$project: {
        metadata: {$arrayElemAt: [
            '$movie_data',
            0
        ]
        }
    }}, {$group: {
        _id: '$metadata'
    }}]
)

```


### 6 10部电影Id['862','8844','15602','31357','11862','949','11860','45325','9091','710'] 中工作的crew信息(union)
```shell
db.credit.explain("executionStats").aggregate([
    { $match: {$or:[{id: 862},{id: 8844},{id: 15602},{id: 31357},{id: 11862},{id: 949},{id: 11860},{id: 45325},{id: 9091},{id: 710}]}},
    { $unwind: '$crew'},
    { $group : { _id : '$crew' }}
])
```

### 7 10部电影Id[63, 2107, 2610, 6471, 8388, 9442, 11353, 11584, 15159, 82675] 中，都作为crew参与的人员名单(intersect)

### 8 所有电影中工作的全部crew信息（union）
```shell
db.credit.explain("executionStats").aggregate([ 
        { $unwind: '$crew'},
        { $group: 
            { _id: '$crew' } 
        } 
    ],
    { allowDiskUse: true } 
)
```

## Update
### 1 更新userId <= 23000 的所有用户评分为5.0
```shell
db.ratings.update({'userId':{$lte : 23000}},{$set:{'rating':5.0}})
```

## Delete
### 2 删除userId <= 23000 的所有用户评分
```shell
db.ratings.remove({'userId':{$lte : 23000}})
```
