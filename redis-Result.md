# redis database

## 数据库容器启动命令
* 4核cpu
* 4g内存

```
docker pull redis 
docker run -p 6400:6379 --name redis -v /var/redisData/:/data  -d redis:latest redis-server --cpus 4 --memory 8g --appendonly yes
docker exec -it redis redis-cli
```
其中redis-server --appendonly yes : 在容器执行redis-server启动命令，并打开redis持久化配置

## 基础性能测试
针对redis所提供的各种数据类型进行测试增删改查性能
基础参数：
+ 并发连接数：50
+ 每个key和value的大小上限：2Byte
+ key和value均使用随机值
### 不使用pipeline加速
|test|rps|avg_latency_ms|min_latency_ms|p50_latency_ms|p95_latency_ms|p99_latency_ms|max_latency_ms|
|-|-|-|-|-|-|-|-| 
|PING_INLINE|465116.28|0.539|0.240|0.543|0.567|0.583|0.919|
|PING_MBULK|467289.72|0.534|0.440|0.535|0.559|0.575|0.639 
|SET|450450.44|0.558|0.272|0.559|0.583|0.599|0.855| 
|GET|448430.47|0.563|0.192|0.551|0.575|1.143|2.359| 
|INCR|450450.44|0.559|0.280|0.559|0.583|0.607|0.863| 
|LPUSH|452488.69|0.560|0.312|0.559|0.583|0.599|0.895| 
|RPUSH|436681.22|0.599|0.240|0.559|0.799|1.711|2.431| 
|LPOP|450450.44|0.564|0.280|0.559|0.583|0.639|1.991| 
|RPOP|450450.44|0.567|0.264|0.559|0.583|0.863|1.919|
|SADD|460829.50|0.543|0.360|0.551|0.567|0.575|0.647| 
|HSET|452488.69|0.558|0.264|0.559|0.575|0.591|0.903| 
|SPOP|460829.50|0.543|0.232|0.543|0.559|0.591|1.743| 
|ZADD|452488.69|0.557|0.192|0.559|0.575|0.615|1.887| 
|ZPOPMIN|469483.56|0.533|0.464|0.535|0.559|0.567|0.655|
|LPUSH (needed to benchmark LRANGE)|450450.44|0.564|0.280|0.567|0.583|0.599|0.879| 
|LRANGE_100 (first 100 elements)|132100.39|1.881|0.608|1.887|2.015|2.295|4.759| 
|LRANGE_300 (first 300 elements)|37078.23|6.444|0.480|6.183|10.735|13.151|17.903|
|LRANGE_500 (first 500 elements)|21523.89|11.766|0.608|11.591|19.199|21.887|25.087|
|LRANGE_600 (first 600 elements)|19928.26|10.240|0.616|9.623|17.023|21.343|25.903|
|MSET (10 keys)|268096.53|1.599|0.480|1.575|2.095|2.999|4.175|

### 使用pipeline加速
在使用pipeline技术并把传递数设为30
|test|rps|avg_latency_ms|min_latency_ms|p50_latency_ms|p95_latency_ms|p99_latency_ms|max_latency_ms|
|-|-|-|-|-|-|-|-| 
|PING_INLINE|1298961.00|0.592|0.296|0.591|0.623|0.919|1.199|
|PING_MBULK|1282307.62|0.586|0.376|0.591|0.623|0.687|0.815|
|SET|1123820.25|1.083|0.416|1.039|1.591|1.919|2.335|
|GET|1282307.62|0.588|0.328|0.591|0.607|0.647|0.967|
|INCR|1316052.62|0.707|0.336|0.687|0.935|1.135|1.439|
|LPUSH|1111333.25|1.109|0.488|1.087|1.559|1.639|1.959|
|RPUSH|1149655.25|1.068|0.496|1.039|1.527|1.759|2.407|
|LPOP|1111333.25|1.107|0.504|1.063|1.559|2.367|3.263|
|RPOP|1163023.25|1.042|0.504|1.015|1.479|1.543|1.743|
|SADD|1298961.00|0.584|0.296|0.583|0.607|0.655|1.111|
|HSET|1000200.00|1.245|0.496|1.215|1.711|2.655|3.279|
|SPOP|1298961.00|0.590|0.288|0.575|0.607|1.271|2.191|
|ZADD|1316052.62|0.611|0.304|0.591|0.631|1.751|2.687|
|ZPOPMIN|1298961.00|0.579|0.288|0.583|0.599|0.623|0.927|
|LPUSH (needed to benchmark LRANGE)|1087173.88|1.131|0.488|1.111|1.575|1.647|1.759|
|LRANGE_100 (first 100 elements)|152006.08|5.569|0.768|5.143|9.735|10.671|12.303|
|LRANGE_300 (first 300 elements)|40104.25|14.363|0.616|13.327|25.567|29.407|33.119|
|LRANGE_500 (first 500 elements)|22211.42|22.409|0.704|17.599|41.983|48.351|50.591|
|LRANGE_600 (first 600 elements)|20251.06|19.591|0.864|14.495|44.383|52.543|55.263|
|MSET (10 keys)|302175.22|4.623|0.928|4.639|5.263|5.711|6.815|

### 使用python简易测试redis部分指令的性能
```
每个操作执行1000000次
-------------开始测试String数据类型的增删改查效率-------------
[2.93748992s] add_to_redis_string(1000000) -> 'Finish' | avg_latency_ms = 0.00000294s | QPS = 340426.69985371s
[2.67101114s] put_to_redis_string(1000000) -> 'Finish' | avg_latency_ms = 0.00000267s | QPS = 374390.05257132s
[2.12369365s] find_from_redis_string(1000000) -> 'Finish' | avg_latency_ms = 0.00000212s | QPS = 470877.70985914s
[2.30411202s] delete_from_redis_string(1000000) -> 'Finish' | avg_latency_ms = 0.00000230s | QPS = 434006.67589850s
-------------开始测试hash数据类型的增删改查效率-------------
[2.01653727s] add_to_redis_hash(1000000) -> 'Finish' | avg_latency_ms = 0.00000202s | QPS = 495899.58633217s
[2.07145056s] post_to_single_redis_hash(1000000) -> 'Finish' | avg_latency_ms = 0.00000207s | QPS = 482753.49617806s
[2.13819294s] find_from_single_redis_hash(1000000) -> 'Finish' | avg_latency_ms = 0.00000214s | QPS = 467684.64215395s
[2.35307147s] delete_from_single_redis_hash(1000000) -> 'Finish' | avg_latency_ms = 0.00000235s | QPS = 424976.46739559s
-------------开始测试ordered-set数据类型的增删改查效率-------------
[3.31650213s] add_to_redis_set(1000000) -> 'Finish' | avg_latency_ms = 0.00000332s | QPS = 301522.49565883s
[2.86860031s] put_to_single_redis_set(1000000) -> 'Finish' | avg_latency_ms = 0.00000287s | QPS = 348602.06812751s
[2.47613658s] delete_from_single_redis_set(1000000) -> 'Finish' | avg_latency_ms = 0.00000248s | QPS = 403854.94471206s
-------------开始测试unordered-set数据类型的增删改查效率-------------
[2.34871005s] add_to_redis_uset(1000000) -> 'Finish' | avg_latency_ms = 0.00000235s | QPS = 425765.62344198s
-------------开始测试list数据类型的增删改查效率-------------
[2.39157941s] add_to_redis_list(1000000) -> 'Finish' | avg_latency_ms = 0.00000239s | QPS = 418133.72140781s
```
与benchmark得出的测试结果相比，使用python测出的性能是略低的，但应该与python和随机生成数据有关。
## 读取电影csv数据
### 计时函数
```python
def clock(func):
    def clocked(*args, **kwargs):
        t0 = timeit.default_timer()
        result = func(*args, **kwargs)
        elapsed = timeit.default_timer() - t0
        name = func.__name__
        arg_str = ', '.join(repr(arg) for arg in args)
        print('[%0.8fs] %s(%s) -> %r' % (elapsed, name, arg_str, result))
        return result
    return clocked
```
### movies_metadata
```python
@clock
def csv2redis_movies_metadata(csv_path):
    r = redis.StrictRedis(host='127.0.0.1', port='6379')
    csv_file = csv.DictReader(open(csv_path, 'r', encoding='utf-8', ))
    pipe = r.pipeline(transaction=False)
    for row in tqdm(csv_file):
        id = row['id']
        for key, value in row.items():
            pipe.hset(str(id), str(key), str(value))
```

+ 插入条数：45434
+ 花费时间：2.01258255s

### ratings
```python
@clock
def csv2redis_rating(csv_path):
    r = redis.StrictRedis(host='127.0.0.1', port='6379')
    csv_file = csv.DictReader(open(csv_path, 'r', encoding='utf-8', ))
    pipe = r.pipeline(transaction=False)
    for row in tqdm(csv_file):
        use_id = row['userId']
        movieId = row['movieId']
        rating = row['rating']
        timestamp = row['userId']
        json_data = [{'rating': rating, 'userId': timestamp}]
        pipe.hset(use_id + '_ratings', movieId, json.dumps(json_data))
```

+ 插入条数：26024289
+ 花费时间：203.01258255ss

### keywords
```python
# 只聚焦于存储，csv2redis_keywords实现合理的数据结构，但时间较长
def csv2redis_keywords_raw(csv_path):
    r = redis.StrictRedis(host='127.0.0.1', port='6379')
    csv_file = csv.DictReader(open(csv_path, 'r', encoding='utf-8', ))
    pipe = r.pipeline(transaction=False)
    for row in tqdm(csv_file):
        pipe.set(row['id'] + '_kw', row['keywords'])
```

+ 插入条数 46419
+ 查询时间 0.27859579s

### credits
```python
# 只聚焦于如何存，csv2redis_credits实现合理的数据结构，但时间较长
@clock
def csv2redis_credits_raw(csv_path):
    r = redis.StrictRedis(host='127.0.0.1', port='6379')
    csv_file = csv.DictReader(open(csv_path, 'r', encoding='utf-8', ))
    pipe = r.pipeline(transaction=False)
    for row in tqdm(csv_file):
        pipe.set(row['id'] + '_cast', row['cast'])
        pipe.set(row['id'] + '_crew', row['crew'])
```

+ 插入条数 45476
+ 查询时间 3.07178995s

### links
```python
# 表名：links
@clock
def csv2redis_links(csv_path):
    r = redis.StrictRedis(host='127.0.0.1', port='6379')
    csv_file = csv.DictReader(open(csv_path, 'r', encoding='utf-8', ))
    pipe = r.pipeline(transaction=False)
    for row in tqdm(csv_file):
        movieId = row['movieId']
        imdbId = row['imdbId']
        tmdbId = row['tmdbId']
        json_data = [{'imdbId': imdbId, 'tmdbId': tmdbId}]
        pipe.set(movieId + '_links', json.dumps(json_data))
```

+ 插入条数 45843
+ 查询时间 0.40573340s

## 查询案例
redis作为一种哈希表存储的数据库，其对于电影信息这些数据表中关系的保留是十分有限的，即便是设计精妙的结构，一个redis数据库也只能支持几种特定的查询。redis数据库提出的本意并不是在复杂查询等关系型数据库擅长的领域与其他数据库竞争，而是利用其使用内存的性质，在一些需要快速存储读取关键信息的场合，突破传统数据库被硬盘读写瓶颈限制。下列各种查询，均需要额外设计redis表。
### 查找2000年之后上映的全部电影(单类节点的查询)
table:
+ key = 'movie_year'
+ value = ordered_set{{movieId1,year},{movieId2,year},{movieId3,year}...}
```
127.0.0.1:6379>ZRANGEBYSCORE movie_year 2000 +inf  
```
23989 records
### 查找所有的喜剧片（利用关系和节点的查询）
+ key = ${type}+'movie_type'
+ value = set{movieId1,movieId2,movieId3...}
```
127.0.0.1:6379>SMEMBERS comody
```
13176 records

### 查找平均评分4.0以上的电影（利用关系和节点并运算的查询[嵌套查询]）
redis无法实现

### 查找用户Id为2的用户喜欢评价的所有电影流派 (跨节点查询）
table1:
+ key = ${user_id}+'_love_genre'
+ value = list[genre_id1,genre_id2,genre_id3,genre_id4...]

table2:
+ key = 'genre_info'
+ value = hash{{genre_id -> genre},{genre_id -> genre},{genre_id -> genre}...}

```python
@clock
def get_genre(id):
    r = redis.StrictRedis(host='127.0.0.1', port='6379')
    id_list = r.lrange(id + '_love_genre', 0, -1)
    return r.hmget('genre_info', id_list)
```

17 records
### 出现次数最多的20个关键字所涉及的电影
table:
+ key = 'movie_keyword_number'
+ value = ordered_set{{movieId1,count1},{movieId2,count2},{movieId3,count3}...}
```
127.0.0.1:6379> ZRANGE movie_keyword_number 0 20
```
11880 records
### 10部电影Id['862','8844','15602','31357','11862','949','11860','45325','9091','710'] 中工作的crew信息(union)
存储结构
+ key = $(id)+'_crew'
+ value = set{crewid1,crewid2,...crewidN}
检索语句
```
127.0.0.1:6379> SINTER 862_crew 8844_crew 15602_crew 31357_crew 11862_crew 949_crew 11860_crew 45325_crew 9091_crew 710_crew
```
### 所有电影中工作的全部crew信息（union）
需要分两步：得到所有电影的Id并分步求并集，redis本身提供的查询语言无法实现，需要借助python

table1:

+ key = 'movie'
+ value = hash{{movie_id -> movie_name},{movie_id -> movie_name},...}

table2:

+ key = $(id)+'_crew'
+ value = set{crewid1,crewid2,...crewidN}
```python
@clock
def get_all_crew():
    r = redis.StrictRedis(host='127.0.0.1', port='6379')
    id_list = r.hkeys('myhash') # 得到电影Id
    id_list_temp = [id+'_crew' for id in id_list] #转换成table2格式的key
    return r.sunion(id_list_temp)
```

157609 rows

## 更新案例
### 更新userId <= 23000 的所有用户评分为5.0

先得到所有userId<=23000的集合，在遍历更新每一条数据

table1:

+ key = ${user_id}+'_ratings'
+ value = hash_set{{movie_id -> ratings},{movie_id -> ratings},...}

table2:

+ key = 'user_id'
+ value = ordered_set{{userId,userId},{userId,userId},{userId,userId}...}

```python
@clock
def update():
    r = redis.StrictRedis(host='127.0.0.1', port='6379')
    id_list = r.zrangebyscore("user_id", 0, 23000)
    for id in id_list:
        ratings = r.hkeys(id + '_ratings')
        for rating in ratings:
            r.hset(id + '_ratings', rating, 5.0)
    return
```
Set 1017224 properties

## 删除案例
### 删除userId <= 23000 的所有用户评分

先得到所有userId<=23000的集合，在遍历删除每一个`${user_id}+'_ratings'`表

table1:

+ key = ${user_id}+'_ratings'
+ value = hash_set{{movie_id -> ratings},{movie_id -> ratings},...}

table2:

+ key = 'user_id'
+ value = ordered_set{{userId,userId},{userId,userId},{userId,userId}...}

```python
@clock
def delete():
    r = redis.StrictRedis(host='127.0.0.1', port='6379')
    id_list = r.zrangebyscore("user_id", 0, 23000)
    for id in id_list:
        ratings = r.delete(id + '_ratings')
    return
```
Deleted 1017224 relationships
