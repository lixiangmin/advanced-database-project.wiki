# **Neo4j database**

## 数据库容器启动命令

- 4核cpu
- 8g内存

```
docker run -d --name neo4j-4cpu-8gmem -p 7474:7474 -p 7687:7687 -v /home/neo4j/data:/data -v /home/neo4j/logs:/logs -v /home/neo4j/conf:/var/lib/neo4j/conf -v /home/neo4j/import:/var/lib/neo4j/import --env NEO4J_AUTH=neo4j/123456 --env NEO4J_dbms_directories_import=import --cpus 4 --memory 8g  neo4j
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

- 1212196 ms
- Created 11437747 relationships, Set 22875494 properties


