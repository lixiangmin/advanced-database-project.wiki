# **ClickHouse DataBase**

## 安装&启动
### RPM安装包——CentOS、RedHat
1. 添加官方存储库：
~~~
sudo yum install yum-utils
sudo rpm --import https://repo.clickhouse.com/CLICKHOUSE-KEY.GPG
sudo yum-config-manager --add-repo https://repo.clickhouse.com/rpm/stable/x86_64
~~~
2. 然后运行命令安装：
~~~
sudo yum install clickhouse-server clickhouse-client
~~~
3. 启动server
~~~
$ sudo /etc/clickhouse-server service clickhouse-server start
~~~
4. 启动自带命令行客户端
~~~
$ clickhouse-client
~~~

### Docker
1. 拉取镜像：
~~~
docker pull yandex/clickhouse-server
docker pull yandex/clickhouse-client
~~~
2. 启动server端：
- 默认配置
~~~
docker run -d --name clickhouse-test-server \
-p 8123:8123 \
-p 9009:9009 \
-p 9090:9000 \
--ulimit nofile=262144:262144 \
--cpus 4 --memory 8g \
yandex/clickhouse-server
~~~
- 自定义配置
~~~
docker run -d --name clickhouse-test-server \
-p 8123:8123 \
-p 9009:9009 \
-p 9090:9000 \
--ulimit nofile=262144:262144 \
--volume=/usr/local/clickhouse/data:/var/lib/clickhouse \
--volume=/usr/local/clickhouse/log:/var/log/clickhouse-server \
--volume=/usr/local/clickhouse/conf/config.xml:/etc/clickhouse-server/config.xml \
--volume=/usr/local/clickhouse/conf/users.xml:/etc/clickhouse-server/users.xml \ 
--cpus 4 --memory 8g \
yandex/clickhouse-server
~~~
3. 启动client端：
~~~
docker run -it -rm --link clickhouse-test-server:clickhouse-server yandex/clickhouse-client --host clickhouse-server
~~~


## 测试环境
### CentOS虚拟机
- 2核cpu
- 4g内存
### Docker
- 4核cpu
- 8g内存


## 建表
### ratings_small
- SQL
~~~
CREATE TABLE movie.ratings_small
(
    userId   UInt32,
    movieId    UInt32,
    rating   Decimal32(1),
    timestamp   DateTime64
)
ENGINE = MergeTree ORDER BY (userId, movieId);
~~~
- Time
    + 367 ms (CentOS)
    + 122 ms (Docker)

### ratings
- SQL
~~~
CREATE TABLE movie.ratings
(
  userId   UInt32,
  movieId    UInt32,
  rating   Float32,
  timestamp   DateTime64
)
  ENGINE = MergeTree ORDER BY (userId, movieId);
~~~
- Time
    + 229 ms (CentOS)
    + 123 ms (Docker)

### keywords
- SQL
~~~
CREATE TABLE movie.keywords
(
    `id` UInt32,
    `keywords` String
)
ENGINE = MergeTree ORDER BY id;
~~~
- Time
    + 5 ms (CentOS)
    + 157 ms (Docker)

### keywords_metadata(EX)
- SQL
~~~
CREATE TABLE movie.keywords_metadata
(
    `id` UInt32,
    `name` String
)
ENGINE = ReplacingMergeTree
ORDER BY id
~~~
- Time
    + 29、4 ms (CentOS)
    + 104 ms (Docker)

### movies_metadata
- SQL
~~~
CREATE TABLE movie.movies_metadata
(
    `adult` UInt8,
    `belongs_to_collection` String,
    `budget` Int32,
    `genres` String,
    `homepage` String,
    `id` UInt32,
    `imdb_id` String,
    `original_language` FixedString(2),
    `original_title` String,
    `overview` String,
    `popularity` Float32,
    `poster_path` String,
    `production_companies` String,
    `production_countries` String,
    `release_date` Date32,
    `revenue` UInt32,
    `runtime`  Decimal32(1),
    `spoken_languages` String,
    `status` Enum8('Canceled'=0, 'In Production'=1, 'Planned'=2, 'Post Production'=3, 'Released'=4, 'Rumored'=5),
    `tagline` String,
    `title` String,
    `video` UInt8,
    `vote_average` Decimal32(1),
    `vote_count` UInt16
)
ENGINE = MergeTree ORDER BY id;
~~~
- Time
    + 261、6 ms (CentOS)
    + 98 ms (Docker)

### credits
- SQL
~~~
CREATE TABLE movie.credits
(
    `id` UInt32,
    `cast` String,
    `crew` String
)
ENGINE = MergeTree ORDER BY id;
~~~
- Time
    + 109、4 ms (CentOS)
    + 182 ms (Docker)

## CSV导入/插入Insert
### ratings_small
- 命令行客户端
~~~
$ clickhouse-client -t -q "INSERT INTO movie.ratings_small FORMAT CSVWithNames" < ratings_small.csv
~~~
- Rows：100004
- Time
    + 83 ms (CentOS)
    + 49 ms (Docker)

### ratings
- 命令行客户端
~~~
$ clickhouse-client -t -q "INSERT INTO movie.ratings FORMAT CSVWithNames" < ratings.csv
~~~
- Rows：26024289
- Time
    + 20451、19223 ms (CentOS)
    + 4400 ms (Docker)

### keywords
- 命令行客户端
~~~
$ clickhouse-client -t -q "INSERT INTO movie.keywords FORMAT CSVWithNames" < keywords.csv
~~~
- Rows：46412
- Time
    + 62 ms (CentOS)
    + 80 ms (Docker)

### keywords_metadata(EX)
- SQL
~~~
INSERT INTO movie.keywords_metadata 
SELECT
    visitParamExtractInt(json, 'id') AS id,
    visitParamExtractString(json, 'name') AS name
FROM
(
    SELECT
        keywords AS data,
        JSONExtractArrayRaw(data) AS arr,
        arrayJoin(arr) AS json
    FROM keywords
)
~~~
- Rows：158655 -> 19941(去重后的结果)
- Time
    + 162 ms (CentOS)
    + 120 ms (Docker)

### movies_metadata
- 命令行客户端
~~~
$ clickhouse-client -t -q "INSERT INTO movie.movies_metadata FORMAT CSVWithNames" < movies_metadata.csv
~~~
- Rows：45463
- Time
    + 300 ms (CentOS)
    + 495 ms (Docker)

### credits
- 命令行客户端
~~~
$ clickhouse-client -t -q "INSERT INTO movie.credits FORMAT CSVWithNames" < credits.csv
~~~
- Rows：45476
- Time
    + 111218、11497 ms (CentOS)
    + 1136 ms (Docker)

## 查询案例

### 查找2000年之后上映的全部电影
- SQL
~~~
select distinct id from movies_metadata where release_date >= toDate32('2001-01-01');
~~~
- Rows：23203
- Time
    + 16 ms (CentOS)

### 查找所有的喜剧片
- SQL
~~~
SELECT distinct movieId
FROM
(
    SELECT
        movieId,
        visitParamExtractInt(json, 'id') AS id,
        visitParamExtractString(json, 'name') AS name
    FROM
    (
        SELECT
            id AS movieId,
            replaceAll(genres, '\'', '"') AS new,
            JSONExtractArrayRaw(new) AS arr,
            arrayJoin(arr) AS json
        FROM movies_metadata
    )
    WHERE name = 'Comedy'
);
~~~
- Rows：13176
- Time
    + 57.67 ms (CentOS)

### 查找平均评分4.0以上的电影
- SQL
~~~
SELECT DISTINCT id
FROM movies_metadata
WHERE id IN (
    SELECT DISTINCT movieId
    FROM
    (
        SELECT
            movieId,
            avg(rating) AS score
        FROM ratings
        GROUP BY movieId
    )
    WHERE score > 4.0
);
~~~
- Rows：206
- Time
    + 321 ms (CentOS)

### 查找用户Id为2的用户喜欢评价的所有电影流派
- SQL
~~~
SELECT genres
FROM movies_metadata
WHERE id IN (
    SELECT movieId
    FROM ratings
    WHERE userId = 2
);
~~~
- Rows：17
- Time
    + 6 ms (CentOS)

### 出现次数最多的20个关键字所涉及的电影
- SQL
~~~
WITH (
        SELECT topK(20)(id)
        FROM
        (
            SELECT
                visitParamExtractInt(json, 'id') AS id,
                visitParamExtractString(json, 'name') AS name
            FROM
            (
                SELECT
                    keywords AS data,
                    JSONExtractArrayRaw(data) AS arr,
                    arrayJoin(arr) AS json
                FROM keywords
            )
        )
    ) AS top
SELECT id
FROM movies_metadata
WHERE id IN (
    SELECT DISTINCT id
    FROM keywords
    WHERE arrayIntersect(keywords_index, top) != []
);
~~~
- Rows：11972
- Time
    + 113.2 ms (CentOS)

### 10部电影Id[862, 8844, 15602, 31357, 11862, 949, 11860, 45325, 9091, 710] 中工作的crew信息(union)——name去重
- SQL
~~~
SELECT name
FROM
(
    SELECT
        visitParamExtractString(json, 'credit_id') AS credit_id,
        visitParamExtractInt(json, 'id') AS id,
        visitParamExtractInt(json, 'gender') AS gender,
        visitParamExtractString(json, 'name') AS name,
        visitParamExtractString(json, 'department') AS department,
        visitParamExtractString(json, 'job') AS job,
        visitParamExtractString(json, 'profile_path') AS profile_path
    FROM
    (
        SELECT
            JSONExtractArrayRaw(new) AS arr,
            arrayJoin(arr) AS json
        FROM
        (
            SELECT
                replaceAll(crew, '\'credit_id\': \'', '"credit_id": "') AS a,
                replaceAll(a, '\', \'department\': \'', '","department":"') AS b,
                replaceAll(b, '\', \'gender\': ', '","gender":') AS c,
                replaceAll(c, ', \'id\': ', ',"id":') AS d,
                replaceAll(d, ', \'job\': \'', ',"job":"') AS e,
                replaceAll(e, '\', \'name\': \'', '","name":"') AS f,
                replaceAll(f, '\', \'name\': "', '","name":"') AS g,
                replaceAll(g, '\', \'profile_path\': \'', '","profile_path":"') AS h,
                replaceAll(h, '\'}', '"}') AS i,
                replaceAll(i, '\', \'profile_path\': None', '","profile_path":"None"') AS j,
                replaceAll(j, '", \'profile_path\': None', '","profile_path":"None"') AS new
            FROM credits
            WHERE id IN [862, 8844, 15602, 31357, 11862, 949, 11860, 45325, 9091, 710]
        )
    )
)
GROUP BY name;
~~~
- Rows：306
- Time
    + 54.4 ms (CentOS)

### 所有电影中工作的全部crew信息(union)——name去重
- SQL
~~~
SELECT name
FROM
(
    SELECT
        visitParamExtractString(json, 'credit_id') AS credit_id,
        visitParamExtractInt(json, 'id') AS id,
        visitParamExtractInt(json, 'gender') AS gender,
        visitParamExtractString(json, 'name') AS name,
        visitParamExtractString(json, 'department') AS department,
        visitParamExtractString(json, 'job') AS job,
        visitParamExtractString(json, 'profile_path') AS profile_path
    FROM
    (
        SELECT
            JSONExtractArrayRaw(new) AS arr,
            arrayJoin(arr) AS json
        FROM
        (
            SELECT
                replaceAll(crew, '\'credit_id\': \'', '"credit_id": "') AS a,
                replaceAll(a, '\', \'department\': \'', '","department":"') AS b,
                replaceAll(b, '\', \'gender\': ', '","gender":') AS c,
                replaceAll(c, ', \'id\': ', ',"id":') AS d,
                replaceAll(d, ', \'job\': \'', ',"job":"') AS e,
                replaceAll(e, '\', \'name\': \'', '","name":"') AS f,
                replaceAll(f, '\', \'name\': "', '","name":"') AS g,
                replaceAll(g, '\', \'profile_path\': \'', '","profile_path":"') AS h,
                replaceAll(h, '\'}', '"}') AS i,
                replaceAll(i, '\', \'profile_path\': None', '","profile_path":"None"') AS j,
                replaceAll(j, '", \'profile_path\': None', '","profile_path":"None"') AS new
            FROM credits
        )
    )
)
GROUP BY name;
~~~
- Rows：154928
- Time
    + 878 ms (CentOS)

### 10部电影Id[63, 2107, 2610, 6471, 8388, 9442, 11353, 11584, 15159, 82675]中，都作为crew参与的人员名单(intersect)
- SQL
~~~
SELECT name
FROM
(
    SELECT
        name,
        count(name) AS count
    FROM
    (
        SELECT
            name,
            movieId
        FROM
        (
            SELECT
                movieId,
                visitParamExtractString(json, 'credit_id') AS credit_id,
                visitParamExtractInt(json, 'id') AS id,
                visitParamExtractInt(json, 'gender') AS gender,
                visitParamExtractString(json, 'name') AS name,
                visitParamExtractString(json, 'department') AS department,
                visitParamExtractString(json, 'job') AS job,
                visitParamExtractString(json, 'profile_path') AS profile_path
            FROM
            (
                SELECT
                    movieId,
                    JSONExtractArrayRaw(new) AS arr,
                    arrayJoin(arr) AS json
                FROM
                (
                    SELECT
                        id AS movieId,
                        replaceAll(crew, '\'credit_id\': \'', '"credit_id": "') AS a,
                        replaceAll(a, '\', \'department\': \'', '","department":"') AS b,
                        replaceAll(b, '\', \'gender\': ', '","gender":') AS c,
                        replaceAll(c, ', \'id\': ', ',"id":') AS d,
                        replaceAll(d, ', \'job\': \'', ',"job":"') AS e,
                        replaceAll(e, '\', \'name\': \'', '","name":"') AS f,
                        replaceAll(f, '\', \'name\': "', '","name":"') AS g,
                        replaceAll(g, '\', \'profile_path\': \'', '","profile_path":"') AS h,
                        replaceAll(h, '\'}', '"}') AS i,
                        replaceAll(i, '\', \'profile_path\': None', '","profile_path":"None"') AS j,
                        replaceAll(j, '", \'profile_path\': None', '","profile_path":"None"') AS new
                    FROM credits
                    WHERE id IN [63, 2107, 2610, 6471, 8388, 9442, 11353, 11584, 15159, 82675]
                )
            )
        )
        GROUP BY (name, movieId)
    )
    GROUP BY name
)
WHERE count = 10;
~~~
- Rows：1
- Result：'Steve Martin'
- Time
    + 64.2 ms (CentOS)

## 更新案例
### 更新userId <= 23000 的所有用户评分为5.0
- SQL
~~~
ALTER TABLE ratings UPDATE rating=5.0 WHERE userId<=23000
~~~
- Rows：2219838
- Time
    + 58 ms (CentOS)

## 删除案例
### 删除userId <= 23000 的所有用户评分
- SQL
~~~
ALTER TABLE ratings DELETE WHERE userId<=23000
~~~
- Rows：2219838
- Time
    + 53 ms (CentOS)

### 删除keywords表中keywords字段为空的记录
- SQL
~~~
ALTER TABLE keywords DELETE WHERE keywords = '[]'
~~~
- Rows：14795
- Time
    + 211 ms (CentOS)
    + 576 ms (Docker)
