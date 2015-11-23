# Postgres
* [[PostgreSQL的控制文件|PostgreSQL的控制文件]]  
* [[Postgres配置文件优项|Postgres配置文件优项]]
* [[PostgreSQL全文检索|PostgreSQL全文检索1]]  
* [[PostgreSQL运行在CentOS时需要修改的操作系统配置|postgres_config]]
* [following-a-select-statement-through-postgres-internals](http://patshaughnessy.net/2014/10/13/following-a-select-statement-through-postgres-internals)
* [programming with python](http://www.slideshare.net/petereisentraut/programming-with-python-and-postgresql)

## Postgres
### License
[[License Extension|pg_license]]


## Postgre-XC
* [Postgres-XC Old Website](http://sourceforge.net/projects/postgres-xc/)
* [Postgres-XC Now](https://github.com/postgres-x2)

### Introduce
PostgreSQL-XC 最大的特性就是提供多主(multi-master ) 数据同步以及读写( read/write ) 的可靠性。
具体特性
* PostgreSQL-XC 可以提供多个主节点同时处理来自应用端发出的 SQL 语句，这些节点称为 master
       节点，但在 PostgreSQL-XC 中称为 "coordinator"。这点和一些Proxy也比较相似。
* PostgreSQL-XC 可以提供多个 masters 节点。
* 任何一个 master 节点都有全局数据库视图，也就是说当任一台 master 接收 update 语句时，在另外的
        master 节点可以迅速地看到。
* 表可以以 replicated 或者 distributed 方式分布式存储，并且这对应用来说是透明的。
* PostgreSQL-XC 可以提供统一全局的数据库视图。这样就保证了读一致性 Consistency。

![pgxc example](http://www.opensourceforu.com/wp-content/uploads/2012/01/postgres-xc-01-590x479.png)

### reference
 [postgres-xc-database-clustering-solution](http://www.opensourceforu.com/2012/01/postgres-xc-database-clustering-solution/)