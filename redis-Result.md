# redis database

## 数据库容器启动命令
* 4核cpu
* 4g内存

```
docker pull redis 
docker run -p 6379:6379 --name redis -v /var/redisData/:/data  -d redis:latest redis-server --appendonly yes
docker exec -it redis redis-cli
```
其中redis-server --appendonly yes : 在容器执行redis-server启动命令，并打开redis持久化配置

## 基础性能测试
针对redis所提供的各种数据类型进行测试增删改查性能

## 读取电影数据库性能

## 查询案例