### 一、了解TiDB的架构和重要特性

作者： ruiaylin（蔺瑞超）
日期： 2020-08-14

TiDB是由pingcap开发的一个分布式的NewSQL数据库，目前广泛用于很多互联网公司。


**TiDB核心组件**

- TiDB 兼容MYSQL 协议的无状态Server端
- TiKV 是一个基于Raft分布式一致性协议的分布式KV存储，支持事务
- PD 是集群的元信息管理组件，是集群的大脑，管理这数据的调度和region信息

#### 1.1 课程作业
> 
> 作业： 手工编译各个组件， 并完成如下集群的部署，同时，在开启事务的时候，打印
> 「hello transaction」 信息

部署一个最小集群，各组件数量如下：
```
TiDB 1 
PD   1
TiKV 3
```
### 二、修改TiDB源码

> 目标： 在事务开启的时候，打印hello transaction。 

一般事务显示开启需要执行 begin 或者start transaction语句（通过分析tidb的解析器代码，其实这两种语句都会解析成BeginStmt语句）。 如果是autocommit设置为true，则每一条SQL执行结束都会commit。 

如果是我们在`显式事务`开启的时候打印该信息,我们可以在begin语句执行的时候加入日志打印： 

> executor/simple.go Line 552, executeBegin
```go
func (e *SimpleExec) executeBegin(ctx context.Context, s *ast.BeginStmt) error {
	// If BEGIN is the first statement in TxnCtx, we can reuse the existing transaction, without the
	// need to call NewTxn, which commits the existing transaction and begins a new one.
	txnCtx := e.ctx.GetSessionVars().TxnCtx
	if txnCtx.History != nil {
		err := e.ctx.NewTxn(ctx)
		if err != nil {
			return err
		}
	}
	// With START TRANSACTION, autocommit remains disabled until you end
	// the transaction with COMMIT or ROLLBACK. The autocommit mode then
	// reverts to its previous state.
	e.ctx.GetSessionVars().SetStatusFlag(mysql.ServerStatusInTrans, true)
	// Call ctx.Txn(true) to active pending txn.
	pTxnConf := config.GetGlobalConfig().PessimisticTxn
	if pTxnConf.Enable {
		txnMode := s.Mode
		if txnMode == "" {
			txnMode = e.ctx.GetSessionVars().TxnMode
		}
		if txnMode == ast.Pessimistic {
			e.ctx.GetSessionVars().TxnCtx.IsPessimistic = true
		}
	}
	txn, err := e.ctx.Txn(true)
	if err != nil {
		return err
	}
	if e.ctx.GetSessionVars().TxnCtx.IsPessimistic {
		txn.SetOption(kv.Pessimistic, true)
	}
	return nil
}
```

如果要在所有事务开启都要打印， 那就需要在kv.Transaction实现的地方。

> store/tikv/kv.go Line 282
```go
// tidb层的事务都是通过这个存储的事务开启方法实现的。
func (s *tikvStore) Begin() (kv.Transaction, error) {
	logutil.BgLogger().Warn(" >>> Hello transaction by ruiaylin @tikvStore")
	txn, err := newTiKVTxn(s)
	if err != nil {
		return nil, errors.Trace(err)
	}
	return txn, nil
}
```
重新编译， 即可满足我们的预期。 

### 三、集群构建

#### 3.1 准备环境

 - Go 环境安装部署
 - Rust 安装部署

#### 3.2 下载各个组件源码

将代码都下载到 `/Users/ruiaylin/Developments/pingcap`

- TiDB

  ```
    git clone https://github.com/pingcap/tidb
  ```
  
- TiKV

  ```
    git clone https://github.com/tikv/tikv
  ```
- PD

  ```
    git clone https://github.com/pingcap/pd
  ```
  
> 下载完成如下： 
```perf
➜  pingcap ll
total 675552
drwxr-xr-x  34 ruiaylin  staff   1.1K Aug 14 07:22 pd
-rw-r--r--   1 ruiaylin  staff   140M Aug 14 07:31 pd.tar.gz
drwxr-xr-x  64 ruiaylin  staff   2.0K Aug 14 12:31 tidb
-rw-r--r--   1 ruiaylin  staff   131M Aug 14 07:33 tidb.tar.gz
drwxr-xr-x  31 ruiaylin  staff   992B Aug 14 07:57 tikv
-rw-r--r--   1 ruiaylin  staff    40M Aug 14 07:30 tikv.tar.gz
```

#### 3.3 组件编译

> TiDB 
```
cd tidb 
make 
```
> TiKV 
```
cd tikv 
make 
```
> PD 
```
cd pd
make 
```
编译完成之后，将二进制文件放入到：`/Users/ruiaylin/tidb/bin`

```
➜  bin pwd
/Users/ruiaylin/tidb/bin
➜  bin ll
total 631504
-rwxr-xr-x  1 ruiaylin  staff    27M Aug 14 19:30 pd-ctl
-rwxr-xr-x  1 ruiaylin  staff    27M Aug 14 19:30 pd-recover
-rwxr-xr-x  1 ruiaylin  staff    83M Aug 14 19:30 pd-server
-rwxr-xr-x  1 ruiaylin  staff   110M Aug 14 19:30 tidb-server
-rwxr-xr-x  1 ruiaylin  staff    20M Aug 14 19:49 tikv-ctl
-rwxr-xr-x  1 ruiaylin  staff    42M Aug 14 19:49 tikv-server
```

#### 3.4 部署集群

##### 3.4.1 部署PD
 
> 命令
```perl
/Users/ruiaylin/tidb/bin/pd-server --name="pd" \
          --data-dir="/Users/ruiaylin/tidb/pd/data" \
          --client-urls="http://127.0.0.1:2379" \
          --peer-urls="http://127.0.0.1:2380" \
          --log-file=/Users/ruiaylin/tidb/pd/log/pd.log &         
```

##### 3.4.2 部署TiKV

```perl
/Users/ruiaylin/tidb/bin//tikv-server --pd-endpoints="127.0.0.1:2379" \
                --addr="127.0.0.1:20160" \
                --data-dir=/Users/ruiaylin/tidb/tikv/data01 \
                --log-file=/Users/ruiaylin/tidb/tikv/log/tikv1.log

/Users/ruiaylin/tidb/bin/tikv-server --pd-endpoints="127.0.0.1:2379" \
                --addr="127.0.0.1:20161" \
                --data-dir=/Users/ruiaylin/tidb/tikv/data02 \
                --log-file=/Users/ruiaylin/tidb/tikv/log/tikv2.log

/Users/ruiaylin/tidb/bin/tikv-server --pd-endpoints="127.0.0.1:2379" \
                --addr="127.0.0.1:2162" \
                --data-dir=/Users/ruiaylin/tidb/tikv/data03 \
                --log-file=/Users/ruiaylin/tidb/tikv/log/tikv3.log
```

使用PD-CTL 检查状态

```perl
➜  tidb ./bin/pd-ctl store  -u http://127.0.0.1:2379
{
  "count": 3,
  "stores": [
    {
      "store": {
        "id": 4,
        "address": "127.0.0.1:20161",
        "version": "4.1.0-alpha",
        "status_address": "127.0.0.1:20180",
        "git_hash": "5575e051e99c19bb086996bdc502cf36f5717754",
        "start_timestamp": 1597408455,
        "deploy_path": "/Users/ruiaylin/tidb/bin",
        "last_heartbeat": 1597408655540557000,
        "state_name": "Up"
      },
      "status": {
        "capacity": "465.6GiB",
        "available": "291.1GiB",
        "used_size": "28.8MiB",
        "leader_count": 0,
        "leader_weight": 1,
        "leader_score": 0,
        "leader_size": 0,
        "region_count": 1,
        "region_weight": 1,
        "region_score": 1,
        "region_size": 1,
        "start_ts": "2020-08-14T20:34:15+08:00",
        "last_heartbeat_ts": "2020-08-14T20:37:35.540557+08:00",
        "uptime": "3m20.540557s"
      }
    },
    {
      "store": {
        "id": 6,
        "address": "127.0.0.1:2162",
        "version": "4.1.0-alpha",
        "status_address": "127.0.0.1:20180",
        "git_hash": "5575e051e99c19bb086996bdc502cf36f5717754",
        "start_timestamp": 1597408485,
        "deploy_path": "/Users/ruiaylin/tidb/bin",
        "last_heartbeat": 1597408655956759000,
        "state_name": "Up"
      },
      "status": {
        "capacity": "465.6GiB",
        "available": "291.1GiB",
        "used_size": "28.8MiB",
        "leader_count": 0,
        "leader_weight": 1,
        "leader_score": 0,
        "leader_size": 0,
        "region_count": 1,
        "region_weight": 1,
        "region_score": 1,
        "region_size": 1,
        "start_ts": "2020-08-14T20:34:45+08:00",
        "last_heartbeat_ts": "2020-08-14T20:37:35.956759+08:00",
        "uptime": "2m50.956759s"
      }
    },
    {
      "store": {
        "id": 1,
        "address": "127.0.0.1:20160",
        "version": "4.1.0-alpha",
        "status_address": "127.0.0.1:20180",
        "git_hash": "5575e051e99c19bb086996bdc502cf36f5717754",
        "start_timestamp": 1597408320,
        "deploy_path": "/Users/ruiaylin/tidb/bin",
        "last_heartbeat": 1597408650693512000,
        "state_name": "Up"
      },
      "status": {
        "capacity": "465.6GiB",
        "available": "291.1GiB",
        "used_size": "28.8MiB",
        "leader_count": 1,
        "leader_weight": 1,
        "leader_score": 1,
        "leader_size": 1,
        "region_count": 1,
        "region_weight": 1,
        "region_score": 1,
        "region_size": 1,
        "start_ts": "2020-08-14T20:32:00+08:00",
        "last_heartbeat_ts": "2020-08-14T20:37:30.693512+08:00",
        "uptime": "5m30.693512s"
      }
    }
  ]
}
```

##### 3.4.3 启动TiDB 

```
/Users/ruiaylin/tidb/bin/tidb-server --store=tikv \
        --path="127.0.0.1:2379"\
        --log-file=/Users/ruiaylin/tidb/log/tidb.log & 
```

> 遇到的问题 https://blog.csdn.net/wade1010/article/details/105417098

> 登录TiDB

```
➜  bin mysql -uroot -P 4000 -h 127.0.0.1
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 3
Server version: 5.7.25-TiDB-v4.0.0-beta.2-953-gbaedc336a-dirty TiDB Server (Apache License 2.0) Community Edition, MySQL 5.7 compatible

Copyright (c) 2009-2019 Percona LLC and/or its affiliates
Copyright (c) 2000, 2019, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql>
mysql>
mysql> show databases ;
+--------------------+
| Database           |
+--------------------+
| INFORMATION_SCHEMA |
| METRICS_SCHEMA     |
| PERFORMANCE_SCHEMA |
| mysql              |
| ruiaylin           |
| test               |
+--------------------+
6 rows in set (0.00 sec)
```

执行begin 和 start transaction 可以看到有日志打印，符合预期。 

```perl
0-04eb2097579a"] [ownerID=59f790e7-036d-4e82-a6f0-04eb2097579a]
[2020/08/14 20:47:05.182 +08:00] [INFO] [gc_worker.go:253] ["[gc worker] another gc job has just finished, skipped."] ["leaderTick on "=5cfb409a654000c]
[2020/08/14 20:47:05.183 +08:00] [INFO] [server.go:235] ["server is running MySQL protocol"] [addr=0.0.0.0:4000]
[2020/08/14 20:47:05.183 +08:00] [INFO] [http_status.go:82] ["for status and metrics report"] ["listening on addr"=0.0.0.0:10080]
[2020/08/14 20:47:05.984 +08:00] [WARN] [kv.go:282] [" >>> Hello transaction by ruiaylin @tikvStore"]
[2020/08/14 20:47:05.984 +08:00] [WARN] [kv.go:282] [" >>> Hello transaction by ruiaylin @tikvStore"]
[2020/08/14 20:47:06.984 +08:00] [WARN] [kv.go:282] [" >>> Hello transaction by ruiaylin @tikvStore"]
[2020/08/14 20:47:06.984 +08:00] [WARN] [kv.go:282] [" >>> Hello transaction by ruiaylin @tikvStore"]
[2020/08/14 20:47:07.984 +08:00] [WARN] [kv.go:282] [" >>> Hello transaction by ruiaylin @tikvStore"]
[2020/08/14 20:47:07.984 +08:00] [WARN] [kv.go:282] [" >>> Hello transaction by ruiaylin @tikvStore"]
[2020/08/14 20:47:08.117 +08:00] [INFO] [region_cache.go:810] ["switch region leader to specific leader due to kv return NotLeader"] [regionID=76] [currIdx=0] [leaderStoreID=4]
[2020/08/14 20:47:08.984 +08:00] [WARN] [kv.go:282] [" >>> Hello transaction by ruiaylin @tikvStore"]
[2020/08/14 20:47:08.984 +08:00] [WARN] [kv.go:282] [" >>> Hello transaction by ruiaylin @tikvStore"]
[2020/08/14 20:47:09.984 +08:00] [WARN] [kv.go:282] [" >>> Hello transaction by ruiaylin @tikvStore"]
```

