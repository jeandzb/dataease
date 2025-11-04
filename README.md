可使用官方的离线包，执行install.sh部署，此文件是精简版的docker-compose.yaml，只包含dataease容器
#### 注意：
- 社区版只提供单机部署方式  
- 使用外置数据库的情况下，只需部署dataease容器即可  
- 在application.yaml中配置数据库连接信息  
- 外置数据库参考下my.cnf的配置  
- 初始化数据库，执行init.sql  

#### 部署  
1, 使用外置数据库，执行init.sql创建数据库  
`CREATE DATABASE `dataease` DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;`  
2，不使用外置数据库，需要部署mysql容器，执行  
`docker-compose -f docker-compose-mysql.yaml up -d`  
3，配置docker-compose.yaml中数据库连接信息，默认连接mysql容器  
4，启动dataease容器  
`docker-compose up -d`  
