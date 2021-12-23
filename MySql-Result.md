## 运行
首先需要将processedData文件夹存放在Mysql文件夹中。
```
docker build -t mysql-image .
docker run --cpus 4 --memory 8g --name mysql-container -e MYSQL_ROOT_PASSWORD=123456 -p 3306:3306 -d mysql-image
docker exec -it mysql-container /bin/bash
mysql -u root -p
123456
```

* 插入所有表

`source create&insert.sql`

* 删除所有表

`source delete.sql`

## 插入测试
>  下表中的R表示测试平台CPU型号为AMD Ryzen 7 5800H(16 Threads)  
X表示Intel Xeon Gold 6226R（32 Threads）  
此外，Ubuntu R虚拟机平台设置为（4 Threads）  
Docker1(cpu=1,mem=2g)为Intel i5-7300U  
Docker2(cpu=1,mem=2g)为AMD R7 5800H  
Docker3(cpu=1,mem=2g)为AMD R5 4680U

| Table | Ubuntu R |  Windows R | Ubuntu X | Docker1| Docker2|Docker3|Docker3(MyISAM)|
| :---- | :----: | :----: |:----: |:----: |:----: |:----: |:----: |
| movies_metadata | 0.84s | 0.74s | 5.34s |3.96s| 0.95s |1.43s|0.27s|
| movies_metadatabelongs_to_collection |0.08s | 0.08s | 2.69s | 0.82s | 0.07s |0.72s|0.01s|
| movies_metadatagenres | 0.70s | 0.75s | 4.35s | 2.13s | 0.46s |1.13s|0.15s|
| movies_metadataproduction_companies | 0.55s | 0.58s | 4.03s | 1.60s | 0.38s |1.00s|0.12s|
| movies_metadataproduction_countries | 0.44s | 0.45s | 3.54s | 1.85s | 0.29s |0.95s|0.09s|
| movies_metadataspoken_languages| 0.43s | 0.44s | 3.50s | 1.31s | 0.29s |1.15s|0.08s|
| links | 0.18s | 0.20s | 2.40s | 0.80s | 0.10s |0.51s|0.05s|
| ratings | 1min 46.67s | 2min 0.09s | 4min 35.58s | 2min 31.06s | 1min1.63s |1min44.02s|45.43s|
| credits_new | 0.18s | 0.22s | 3.30s |0 .57s | 0.12s |0.60s|0.05s|
| credits_newcast | 5.70s | 5.53s | 24.13s | 9.96s | 4.07s |6.63s|2.39s|
| credits_newcrew | 4.36s | 4.43s | 20.88s | 5.32s | 3.27s |5.15s|1.14s|
| keywords | 0.18s | 0.22s |  3.0s | 0.93s | 0.11s |0.92s|0.05s|
| keywordskeywords | 1.13s | 1.33s | 6.65s | 1.89s| 0.76s |1.83s|0.26s|

## 查找测试

设置输出到文件，不计算输出到屏幕的时间
`tee output.txt`

### 查找2000年之后上映的全部电影
```sql
SELECT DISTINCT id 
FROM movies_metadata 
WHERE release_date >= '2001-01-01';
```
- Rows：23288  
- Time：
    - 20ms(Windows)  
    - 同上(Ubuntu R)  
    - 27ms(Ubuntu X)
    - 30ms(Docker1)
    - 16ms(Docker2)
### 查找所有的喜剧片
```sql
SELECT 
    id,title
FROM
    movies_metadata
WHERE 
    id IN 
(
    SELECT 
        movies_metadataid 
    FROM 
        movies_metadatagenres 
    WHERE name = 'Comedy'
);
```

- Rows：13176  
- Time：
    - 40ms(Windows)  
    - 同上(Ubuntu R)  
    - 64ms(Ubuntu X)
    - 140ms(Docker1)
    - 40ms(Docker2)
### 查找平均评分4.0以上的电影
```sql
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
    ) AS ra
    WHERE score > 4.0
);
```
- Rows：206  
- Time：
    - 9010ms(Windows)  
    - 11320ms(Ubuntu R)  
    - 10340ms(Ubuntu X)
    - 21900ms(Docker1)
    - 11370ms(Docker2)
### 查找用户Id为2的用户喜欢评价的所有电影流派 (跨节点查询）
```sql
SELECT DISTINCT name
FROM movies_metadatagenres 
WHERE movies_metadataid  IN (
    SELECT movieId
    FROM ratings
    WHERE userId = 2
);
```
- Rows：15  
- Time：
    - 4950ms(Windows)
    - 5680ms(Ubuntu R) 
    - 5790ms(Ubuntu X)
    - 13220ms(Docker1)
    - 6040ms(Docker2)
### 出现次数最多的20个关键字所涉及的电影
```sql
SELECT DISTINCT m.id
FROM keywordskeywords JOIN movies_metadata m ON m.id=keywordsid
WHERE name IN (
    SELECT name
    FROM (
        SELECT name
        FROM keywordskeywords 
        GROUP BY name 
        ORDER BY count( * ) DESC  LIMIT 20
        ) AS ORD
);
```
- Rows：11880   
- Time：
    - 229ms(Windows)
    - 419ms(Ubuntu R) 
    - 194ms(Ubuntu X)
    - 380ms(Docker1)
    - 338ms(Docker2)
### 10部电影Id['862','8844','15602','31357','11862','949','11860','45325','9091','710'] 中工作的crew信息(union)
```sql
SELECT DISTINCT name
FROM credits_newcrew
WHERE credits_newid IN(
862,8844,15602,31357,11862,949,11860,45325,9091,710);
```
- Rows：306  
- Time：
    - 5ms(Windows) 
    - 2ms(Ubuntu R) 
    - 2ms(Ubuntu X)
    - 10ms(Docker1)
    - 10ms(Docker2)
### 所有电影中工作的全部crew信息（union）
```sql
SELECT DISTINCT name
FROM credits_newcrew;
```
- Rows：157447  
- Time：
    - 330ms(Windows) 
    - 301ms(Ubuntu R) 
    - 288ms(Ubuntu X)
    - 2001ms(Docker1)
    - 977ms(Docker2)
### 10部电影Id[63, 2107, 2610, 6471, 8388, 9442, 11353, 11584, 15159, 82675]中，都作为crew参与的人员名单(intersect)
```sql
SELECT name
FROM (
    SELECT
	name,credits_newid
    FROM
	credits_newcrew
    WHERE
	credits_newid IN (63,2107,2610,6471,8388,9442,11353,11584,15159,82675)
    GROUP BY name,credits_newid
) AS temp
GROUP BY name
HAVING count(name) = 10;
```
- Rows：1(Steve Martin)  
- Time：
    - 1.4ms(Windows)  
    - 1.7ms(Ubuntu R)  
    - 2.9ms(Ubuntu X)
    - 4ms(Docker1)
    - 2.1ms(Docker2)
## 更新测试
### 更新userId <= 23000 的所有用户评分为5.0
```sql
UPDATE ratings SET rating=5.0 WHERE userId<=23000;
```
- Rows：2219838  
- Changed: 1899447  
- Time：
    - 39310ms(Windows)
    - 24840ms(Ubuntu R) 
    - 43730ms(Ubuntu X)
    - 30710ms(Docker1)
    - 23260ms(Docker2)
## 删除测试
### 删除userId <= 23000 的所有用户评分

```sql
DELETE FROM ratings WHERE userId<=23000;
```
- Rows：2219838  
- Time：
    - 54750ms(Windows)
    - 21680ms(Ubuntu R) 
    - 43580ms(Ubuntu X)
    - 30290ms(Docker1)
    - 22540ms(Docker2)
## 优化
* 测试环境
  * Docker(cpu=1, mem=2g)
  * AMD R5 4680U

* 场景5语句优化

  * 语句1
  
    ```sql
    SELECT DISTINCT keywordsid
    FROM keywordskeywords 
    WHERE id IN (
          SELECT id
          FROM (
                SELECT id
                FROM keywordskeywords 
                GROUP BY id 
                ORDER BY count(id) DESC  LIMIT 20
          ) AS ORD
    );
    ```
  
  * 语句2
  
    ```sql
    SELECT DISTINCT m.id
    FROM keywordskeywords JOIN movies_metadata m ON m.id=keywordsid
    WHERE keywordskeywords.id IN (
          SELECT id
          FROM (
                SELECT id
                FROM keywordskeywords 
                GROUP BY id 
                ORDER BY count(id) DESC  LIMIT 20
      	) AS ORD 
    );
    ```
  
    
  
* 索引优化

  ```sql
  ALTER TABLE `movies_metadata` ADD INDEX `index_metadata_releasedate` (`id`, `release_date`) USING BTREE ;
  ALTER TABLE `movies_metadatagenres` ADD INDEX `index_genres_name` (`name`, `movies_metadataid`) USING BTREE ;
  ALTER TABLE `ratings` ADD INDEX `index_ratings_movieId_rating` (`movieId`, `rating`) USING BTREE ;
  ALTER TABLE `ratings` ADD INDEX `index_ratings_userId` (`userId`) USING BTREE ;
  ALTER TABLE `keywordskeywords` ADD INDEX `index_keywordskeywords_id` (`id`) USING BTREE ;
  ```

* 表引擎优化：MyISAM

#### 测试结果

| 场景 | 无优化  | 索引优化      | 表引擎       | 表引擎+索引优化 |
| ---- | ------- | ------------- | ------------ | --------------- |
| 1    | 21.4ms  | **13.525ms**   | 17.577ms     | 13.671ms        |
| 2    | 46.6ms  | **35.323ms**  | **47.46ms**   | ***40.716ms***  |
| 3    | 11.385s | **5.326s**    | **5.976s**   | ***4.320s***    |
| 4    | 6.808s  | ***1.07ms***  | **1.4758s**  | **1.077ms**     |
| 5    | 0.433s  | **0.284s**    | **0.240s**   | ***0.241s***    |
| 6    | 1.147ms | 1.091ms       | *1.084ms*    | 1.263ms         |
| 7    | 1.052s  | 1.031s        | ***0.937s*** | **0.936s**      |
| 8    | 2.12ms  | ***1.970ms*** | 2.107ms      | 2.151ms         |
| 9    | 31.38s  | 4min26.94s    | ***2.92s***  | 34.734s         |
| 10   | 20.47s  | 22min58.13s   | ***1.686s*** | 19.797s         |

* 场景5：0.433s

  * 语句优化1：0.113s
  * 语句优化2：0.130s
  * 索引+语句优化1：53.2ms
  * 索引+语句优化2：75.2ms
  * 引擎+语句优化1：0.099s
  * 引擎+语句优化2：0.103s
  * 索引+引擎+语句优化1：***52.392ms***
  * 索引+引擎+语句优化2：69.963ms
  