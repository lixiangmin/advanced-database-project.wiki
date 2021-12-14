# **Neo4j database**

## 数据库容器启动命令

- 4核cpu
- 4g内存（分配给neo4j)

```
docker run -d --name neo4j-4cpu-8gmem -p 7474:7474 -p 7687:7687 -v /home/neo4j/data:/data -v /home/neo4j/logs:/logs -v /home/neo4j/conf:/var/lib/neo4j/conf -v /home/neo4j/import:/var/lib/neo4j/import --env NEO4J_AUTH=neo4j/123456 --env NEO4J_dbms_directories_import=import --env=NEO4J_dbms_memory_pagecache_size=4G --env=NEO4J_dbms_memory_heap_initial__size=2G --env=NEO4J_dbms_memory_heap_max__size=4G --cpus 4 --memory 8g  neo4j
```

## 插入结点（100000 load csv）

### 采用create语句（不加主键）

#### Genres 

- 412 ms

#### movies_metadata 

- 3847 ms


## 创建主键约束

```
create constraint on (m:movie) assert m.id is unique;

create constraint on (g:genre) assert g.id is unique;

create constraint on (c:cast) assert c.id is unique;

create constraint on (c:crew) assert c.id is unique;

create constraint on (k:keyword) assert k.id is unique;

create constraint on (c:company) assert c.id is unique;

create constraint on (c:country) assert c.iso_3166_1 is unique;

create constraint on (l:language) assert l.iso_639_1 is unique;

create constraint on (u:user) assert u.userId is unique;
```


### 采用merge语句（加主键）

 #### movies_metadata 

```
using periodic commit 100000 load csv with headers from "file:///movies_metadata.csv" as line with line merge (:movie {adult:COALESCE(line.adult, "none"),budget:COALESCE(line.budget, "none"),homepage:COALESCE(line.homepage, "none"),id:COALESCE(line.id, "none"),imdb_id:COALESCE(line.imdb_id, "none"),original_language:COALESCE(line.original_language, "none"),original_title:COALESCE(line.original_title, "none"),overview:COALESCE(line.overview, "none"),popularity:COALESCE(line.popularity, "none"),poster_path:COALESCE(line.poster_path, "none"),release_date:COALESCE(line.release_date, "none"),revenue:COALESCE(line.revenue, "none"),runtime:COALESCE(line.runtime, "none"),status:COALESCE(line.status, "none"),tagline:COALESCE(line.tagline, "none"),title:COALESCE(line.title, "none"),video:COALESCE(line.video, "none"),vote_average:COALESCE(line.vote_average, "none"),vote_count:COALESCE(line.vote_count, "none")});
```

- 6991 ms

- Added 45433 nodes, Set 863227 properties, Added 45433 labels

#### Genres 

```
using periodic commit 100000 load csv with headers from "file:///genres.csv" as line with line merge (:genre {id:COALESCE(line.id, "none"),name:COALESCE(line.name, "none")});
```

- 69 ms

- Added 20 nodes, Set 40 properties, Added 20 labels

#### Casts

```
using periodic commit 100000 load csv with headers from "file:///casts.csv" as line with line merge (:cast {cast_id:COALESCE(line.cast_id, "none"),character:COALESCE(line.character, "none"),credit_id:COALESCE(line.credit_id, "none"),gender:COALESCE(line.gender, "none"),id:COALESCE(line.id, "none"),name:COALESCE(line.name, "none"),order:COALESCE(line.order, "none"),profile_path:COALESCE(line.profile_path, "none")});
```

- 16027 ms
- Added 206136 nodes, Set 1649088 properties, Added 206136 labels

#### Crews

```
using periodic commit 100000 load csv with headers from "file:///crews.csv" as line with line merge (:crew {credit_id:COALESCE(line.credit_id, "none"),department:COALESCE(line.department, "none"),gender:COALESCE(line.gender, "none"),id:COALESCE(line.id, "none"),job:COALESCE(line.job, "none"),name:COALESCE(line.name, "none"),profile_path:COALESCE(line.profile_path, "none")});
```

- 10099 ms
- Added 161571 nodes, Set 1130997 properties, Added 161571 labels

#### Keywords

```
using periodic commit 100000 load csv with headers from "file:///keywords.csv" as line with line merge (:keyword {id:COALESCE(line.id, "none"),name:COALESCE(line.name, "none")});
```

- 705 ms
- Added 19954 nodes, Set 39908 properties, Added 19954 labels

#### production_companies

```
using periodic commit 100000 load csv with headers from "file:///production_companies.csv" as line with line merge (:company {name:COALESCE(line.name, "none"),id:COALESCE(line.id, "none")});
```

- 786 ms
- Added 23692 nodes, Set 47384 properties, Added 23692 labels

#### production_countries

```
using periodic commit 100000 load csv with headers from "file:///production_countries.csv" as line with line merge (:country {iso_3166_1:COALESCE(line.iso_3166_1, "none"),name:COALESCE(line.name, "none")});
```

-  153 ms
- Added 161 nodes, Set 322 properties, Added 161 labels

#### spoken_language

```
using periodic commit 100000 load csv with headers from "file:///spoken_languages.csv" as line with line merge (:language {iso_639_1:COALESCE(line.iso_639_1, "none"),name:COALESCE(line.name, "none")});
```

- 73 ms
- Added 133 nodes, Set 266 properties, Added 133 labels

#### user

```
using periodic commit 100000 load csv with headers from "file:///ratings_merged.csv" as line with line merge (:user {userId:COALESCE(line.userId, "none")});
```

-  294165 ms
- Created 270554 nodes, Set 270554 properties, Added 270554 labels

----
## 插入联系（100000 load csv)

### 不加主键，建联系非常慢（genres与movies需要花30分钟）

### 加主键后

#### Genres && movies

```
using periodic commit 100000 load csv with headers from "file:///genres_relation.csv" as line match (from:movie {id: line.movieId}),(to:genre {id:line.genreId}) merge (from)-[r:BELONG_TO{relation:line.relation}]-(to);
```

- 6000 ms
- Created 91006 relationships, Set 91006 properties

#### Casts && movies

```
using periodic commit 100000 load csv with headers from "file:///casts_relation.csv" as line match (from:cast {id: line.castId}),(to:movie {id:line.movieId}) merge (from)-[r:ACT{relation:line.relation}]-(to);
```

- 35276 ms
- Created 560779 relationships, Set 560779 properties

#### Crews && movies

```
using periodic commit 100000 load csv with headers from "file:///crews_relation.csv" as line match (from:crew {id: line.crewId}),(to:movie {id:line.movieId}) merge (from)-[r:WORK_IN{relation:line.relation}]-(to);
```

- 28244 ms
- Created 422768 relationships, Set 422768 properties

#### Keywords && movies

```
using periodic commit 100000 load csv with headers from "file:///keywords_relation.csv" as line match (from:keyword {id: line.keywordId}),(to:movie {id:line.movieId}) merge (from)-[r:DESCRIBE{relation:line.relation}]-(to);
```

- 9683 ms
- Created 156584 relationships, Set 156584 properties

#### Production_companies && movies

```
using periodic commit 100000 load csv with headers from "file:///production_companies_relation.csv" as line match (from:company {id: line.companyId}),(to:movie {id:line.movieId}) merge (from)-[r:PRODUCT{relation:line.relation}]-(to);
```

- 6716 ms
- Created 70464 relationships, Set 70464 properties

#### Production_countries && movies

```
using periodic commit 100000 load csv with headers from "file:///production_countries_relation.csv" as line match (from:country {iso_3166_1: line.countryId}),(to:movie {id:line.movieId}) merge (from)-[r:PRODUCT{relation:line.relation}]-(to);
```

- 29343 ms
- Created 49368 relationships, Set 49368 properties

#### Spoken_language && movies

```
using periodic commit 100000 load csv with headers from "file:///spoken_languages_relation.csv" as line match (from:movie {id: line.movieId}),(to:language {iso_639_1:line.languageId}) merge (from)-[r:SPEAK{relation:line.relation}]-(to);
```

- 3576 ms
- Created 53266 relationships, Set 53266 properties

#### User && movies

```
using periodic commit 100000 load csv with headers from "file:///ratings_merged.csv" as line match (from:user {userId: line.userId}),(to:movie {id:line.movieId}) merge (from)-[r:RANK{rating:line.rating,timestamp:line.timestamp}]-(to);
```

- 1395389 ms
- Created 11478253 relationships, Set 22956506 properties

## 删除关联
### 批量删除关系
```
MATCH p=()-[r:RANK]->() with r limit 1000000 delete r return count(r);
```
- 3707 ms
- Deleted 1000000 relationships, started streaming 1 records in less than 1 ms and completed after 3707 ms.

## 查询节点

### User

```
Match(u:user) Return u;
```

- ready to start consuming query after 4 ms, results consumed after another 2 ms
- 270896 records

### Movie

```
Match(m:movie) Return m;
```

- ready to start consuming query after 10 ms, results consumed after another 6 ms
- 45433 records

### Language

```
Match(l:language) Return l;
```

- ready to start consuming query after 8 ms, results consumed after another 1 ms
- 133 records

### Cast

```
Match(c:cast) Return c;
```

- ready to start consuming query after 8 ms, results consumed after another 1 ms
- 206136 records

### Crew

```
Match(c:crew) Return c;
```

- ready to start consuming query after 11 ms, results consumed after another 3 ms
- 161571 records

### Company

```
Match(c:company) Return c;
```

- ready to start consuming query after 8 ms, results consumed after another 2 ms
- 23692 records

### Country

```
Match(c:country) Return c;
```

- ready to start consuming query after 8 ms, results consumed after another 1 ms
- 161 records

### Genre

```
Match(g:genre) Return g;
```

- ready to start consuming query after 10 ms, results consumed after another 1 ms
- 20 records

### Keyword

```
Match(k:keyword) Return k;
```

- ready to start consuming query after 8 ms, results consumed after another 3 ms
- 19954 records

## 查询关系

### User && Movie

```
MATCH (:user)-[r]->(:movie) RETURN r;
```

- ready to start consuming query after 13 ms, results consumed after another 1 ms
- 11437747 records

### Crew && Movie

```
MATCH (:crew)-[r]->(:movie) RETURN r;
```

- ready to start consuming query after 11 ms, results consumed after another 4 ms
- 422798 records

### Cast && Movie

```
MATCH (:cast)-[r]->(:movie) RETURN r;
```

- ready to start consuming query after 11 ms, results consumed after another 3 ms
- 560815 records

### Keyword && Movie

```
MATCH (:keyword)-[r]->(:movie) RETURN r;
```

- ready to start consuming query after 11 ms, results consumed after another 2 ms
- 156600 records

### Genre && Movie

```
MATCH (:movie)-[r]->(:genre) RETURN r;
```

- ready to start consuming query after 11 ms, results consumed after another 0 ms
- 91015 records

### Language && Movie

```
MATCH (:movie)-[r]->(:language) RETURN r;
```

- ready to start consuming query after 11 ms, results consumed after another 1 ms
- 53266 records

### Company && Movie

```
MATCH (:company)-[r]->(:movie) RETURN r;
```

- ready to start consuming query after 13 ms, results consumed after another 2 ms
- 70464 records

### Country && Movie

```
MATCH (:country)-[r]->(:movie) RETURN r;
```

- ready to start consuming query after 12 ms, results consumed after another 1 ms
- 49368 records


## 更新节点

### User

```
Match(u:user) SET u +={testProperty:"测试"} Return u;
```

- ready to start consuming query after 21 ms, results consumed after another 9 ms
- Set 270554 properties

```
Match(u:user) REMOVE u.testProperty Return u;
```

- ready to start consuming query after 19 ms, results consumed after another 6 ms
- Set 270554 properties

### Movie

```
Match(m:movie) SET m +={testProperty:"测试"} Return m;
```

- ready to start consuming query after 10 ms, results consumed after another 8 ms
- Set 45433 properties

```
Match(m:movie) REMOVE m.testProperty Return m;
```

- ready to start consuming query after 12 ms, results consumed after another 7 ms
- Set 270554 properties

### Crew

```
Match(c:crew) SET c +={testProperty:"测试"} Return c;
```

- ready to start consuming query after 11 ms, results consumed after another 7 ms
- Set 161571 properties

```
Match(c:crew) REMOVE c.testProperty Return c;
```

- ready to start consuming query after 10 ms, results consumed after another 6 ms
- Set 161571 properties

### Cast

```
Match(c:cast) SET c +={testProperty:"测试"} Return c;
```

- ready to start consuming query after 11 ms, results consumed after another 1 ms
- Set 206136 properties

```
Match(c:cast) REMOVE c.testProperty Return c;
```

- ready to start consuming query after 10 ms, results consumed after another 1 ms
- Set 206136 properties

### Country

```
Match(c:country) SET c +={testProperty:"测试"} Return c;
```

- ready to start consuming query after 12 ms, results consumed after another 2 ms
- Set 161 properties

```
Match(c:country) REMOVE c.testProperty Return c;
```

- ready to start consuming query after 11 ms, results consumed after another 1 ms
- Set 161 properties

### Company

```
Match(c:company) SET c +={testProperty:"测试"} Return c;
```

- ready to start consuming query after 11 ms, results consumed after another 6 ms
- Set 23692 properties

```
Match(c:company) REMOVE c.testProperty Return c;
```

- ready to start consuming query after 11 ms, results consumed after another 4 ms
- Set 23692 properties

### Language

```
Match(l:language) SET l +={testProperty:"测试"} Return l;
```

- ready to start consuming query after 11 ms, results consumed after another 2 ms
- Set 133 properties

```
Match(l:language) REMOVE l.testProperty Return l;
```

- ready to start consuming query after 10 ms, results consumed after another 1 ms
- Set 133 properties

### Genre

```
Match(g:genre) SET g +={testProperty:"测试"} Return g;
```

- ready to start consuming query after 10 ms, results consumed after another 1 ms
- Set 20 properties

```
Match(g:genre) REMOVE g.testProperty Return g;
```

- ready to start consuming query after 10 ms, results consumed after another 0 ms
- Set 20 properties

### Keyword

```
Match(k:keyword) SET k +={testProperty:"测试"} Return k;
```

- ready to start consuming query after 10 ms, results consumed after another 8 ms
- Set 19954 properties

```
Match(k:keyword) REMOVE k.testProperty Return k;
```

- ready to start consuming query after 10 ms, results consumed after another 6 ms
- Set 19954 properties

## 查询案例

### 查找2000年之后上映的全部电影(单类节点的查询)

```
match (m:movie) where toInteger(SUBSTRING(m.release_date,0,4)) >= 2000 return m;
```
- ready to start consuming query after 17 ms, results consumed after another 59 ms
- 23989 records

### 查找所有的喜剧片（利用关系和节点的查询）

```
match (m:movie)-[:BELONG_TO]->(g:genre) where g.name="Comedy" return distinct m;
```
- ready to start consuming query after 22 ms, results consumed after another 9 ms
- 13176 records

### 查找平均评分4.0以上的电影（利用关系和节点并运算的查询[嵌套查询]）

```
match (m:movie) with m match (:movie{id:m.id})<-[r:RANK]-(:user) with m, avg(toFloat(r.rating)) as a where a>4.0 return m;
```
- ready to start consuming query after 48 ms, results consumed after another 21228 ms
- 210 records
### 查找用户Id为2的用户喜欢评价的所有电影流派 (跨节点查询）

```
match (g:genre)<-[:BELONG_TO]-(m:movie)<-[:RANK]-(:user{userId:'2'}) return distinct g;
```
- ready to start consuming query after 2 ms, results consumed after another 1 ms
- 17 records

### 出现次数最多的20个关键字所涉及的电影
```
match (k:keyword) with k match p=(k_small:keyword{id:k.id})-[d:DESCRIBE]->() with k_small, count(d) as key_count order by count(d) desc limit 20 match p=(:keyword{id:k_small.id})-[:DESCRIBE]->(m:movie) return distinct m;
```
- ready to start consuming query after 56 ms, results consumed after another 417 ms
- 11880 records

### 10部电影Id['862','8844','15602','31357','11862','949','11860','45325','9091','710'] 中工作的crew信息(union)
```
match (m:movie) where m.id in ['862','8844','15602','31357','11862','949','11860','45325','9091','710'] with m match p=(c:crew)-[:WORK_IN]->(:movie{id:m.id}) return c union match (m2:movie) where m2.id in ['862','8844','15602','31357','11862','949','11860','45325','9091','710'] with m2 match p=(c:crew)-[:WORK_IN]->(:movie{id:m2.id}) return c;
```
- ready to start consuming query after 1 ms, results consumed after another 5 ms
- 306rows

### 10部电影Id[63, 2107, 2610, 6471, 8388, 9442, 11353, 11584, 15159, 82675] 中，都作为crew参与的人员名单(intersect)

```
match (m:movie) where m.id in ['63','2107','2610','6471','8388','9442','11353','11584','15159','82675'] with m match p=(c1:crew)-[:WORK_IN]->(:movie{id:m.id}) with m,c1 match (m1:movie) where m1.id in ['63','2107','2610','6471','8388','9442','11353','11584','15159','82675'] with m,c1,m1 match p1=(c2:crew)-[:WORK_IN]->(:movie{id:m1.id}) where m.id<>m1.id and c1.id=c2.id with c1,count(c1) as num  Where num =72 return c1;
```
- 结果
```
(:crew {gender: "2", credit_id: "52fe4336c3a36847f8042d9f", name: "Steve Martin", profile_path: "/rI2EMvkfKKPKa5z0nM2pFVBtUyO.jpg", id: "67773", job: "Screenplay", department: "Writing"})
```

- ready to start consuming query after 23 ms, results consumed after another 6 ms

### 所有电影中工作的全部crew信息（union）
```
match (m:movie) with m match p=(c:crew)-[:WORK_IN]->(:movie{id:m.id}) return c union match (m2:movie) with m2 match p=(c:crew)-[:WORK_IN]->(:movie{id:m2.id}) return c;
```
- ready to start consuming query after 11 ms, results consumed after another 1684 ms
- 157609 rows

## 更新案例

### 更新userId <= 23000 的所有用户评分为5.0
```
match p=(u:user)-[r:RANK]->() where toInteger(u.userId)<=23000 set r.rating="5.0" return r;
```
- ready to start consuming query after 1 ms, results consumed after another 1777 ms
- Set 1017224 properties

## 删除案例

### 删除userId <= 23000 的所有用户评分
```
match p=(u:user)-[r:RANK]->() where toInteger(u.userId)<=23000 delete r;
```
- ready to start consuming query after 3306 ms, results consumed after another 0 ms
- Deleted 1017224 relationships

## 导入优化 neo4j-admin import

### 预处理导入csv

### 导入执行

#### movie
```
./bin/neo4j-admin import --database=neo4j --nodes=movie=./import/movies_metadata_neo4j_import.csv --multiline-fields=true --skip-duplicate-nodes=true
```
#### cast
```
./bin/neo4j-admin import --database=neo4j --nodes=cast=./import/casts_neo4j_import.csv --multiline-fields=true --skip-duplicate-nodes=true
```
#### crew
```
./bin/neo4j-admin import --database=neo4j --nodes=crew=./import/crews_neo4j_import.csv --multiline-fields=true --skip-duplicate-nodes=true
```
#### genre
```
./bin/neo4j-admin import --database=neo4j --nodes=genre=./import/genres_neo4j_import.csv --multiline-fields=true --skip-duplicate-nodes=true
```
#### keyword
```
./bin/neo4j-admin import --database=neo4j --nodes=keyword=./import/keywords_neo4j_import.csv --multiline-fields=true --skip-duplicate-nodes=true
```
#### company
```
./bin/neo4j-admin import --database=neo4j --nodes=company=./import/production_companies_neo4j_import.csv --multiline-fields=true --skip-duplicate-nodes=true
```
#### country
```
./bin/neo4j-admin import --database=neo4j --nodes=country=./import/production_countries_neo4j_import.csv --multiline-fields=true --skip-duplicate-nodes=true
```
#### language
```
./bin/neo4j-admin import --database=neo4j --nodes=language=./import/spoken_languages_neo4j_import.csv --multiline-fields=true --skip-duplicate-nodes=true
```
#### user
```
./bin/neo4j-admin import --database=neo4j --nodes=user=./import/user_neo4j_import.csv --multiline-fields=true --skip-duplicate-nodes=true
```
#### cast && movie
```
./bin/neo4j-admin import --database=neo4j —relationships=act=./import/casts_relation_neo4j_import.csv --multiline-fields=true --skip-bad-relationships=true
```
#### movie && genre
```
./bin/neo4j-admin import --database=neo4j —relationships=belong_to=./import/genres_relation_neo4j_import.csv --multiline-fields=true --skip-bad-relationships=true
```
#### movie && keyword
```
./bin/neo4j-admin import --database=neo4j —relationships=describe=./import/keywords_relation_neo4j_import.csv --multiline-fields=true --skip-bad-relationships=true
```
####  comany && movie
```
./bin/neo4j-admin import --database=neo4j —relationships=product=./import/production_companies_relation_neo4j_import.csv --multiline-fields=true --skip-bad-relationships=true
```
#### user && movie
```
./bin/neo4j-admin import --database=neo4j —relationships=rank=./import/ratings_merged_neo4j_import.csv --multiline-fields=true --skip-bad-relationships=true
```
#### language && movie
```
./bin/neo4j-admin import --database=neo4j —relationships=speak=./import/spoken_languages_relation_neo4j_import.csv --multiline-fields=true --skip-bad-relationships=true
```
#### crew && movie
```
./bin/neo4j-admin import --database=neo4j —relationships=work_in=./import/crews_relation_neo4j_import.csv --multiline-fields=true --skip-bad-relationships=true
```