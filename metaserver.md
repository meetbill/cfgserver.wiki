
<!-- vim-markdown-toc GFM -->

* [1 Redis 集群](#1-redis-集群)
* [2 metaserver command](#2-metaserver-command)
    * [2.1 Application](#21-application)
    * [2.2 Interface](#22-interface)
    * [2.3 Cluster](#23-cluster)
    * [2.4 Proxy](#24-proxy)
    * [2.5 Node command](#25-node-command)
    * [2.6 TOPO command](#26-topo-command)
* [3 数据模型](#3-数据模型)
    * [3.1 Application](#31-application)
    * [3.2 interface](#32-interface)
    * [3.3 cluster](#33-cluster)
    * [3.4 proxy](#34-proxy)
    * [3.5 node](#35-node)
    * [3.6 topo](#36-topo)
        * [3.6.1 pfsync 返回信息](#361-pfsync-返回信息)
        * [3.6.2 pfsync 信息说明](#362-pfsync-信息说明)
        * [3.6.3 topo 更新机制](#363-topo-更新机制)
            * [备注](#备注)
* [4 创建集群列子](#4-创建集群列子)

<!-- vim-markdown-toc -->
# 1 Redis 集群
```
+cluster----------------------------+
|+proxy----------------------------+|
||proxy instance                   ||
|+---------------------------------+|
|                                   |
|+shard1--------+   +shard2--------+|
||redis instance|   |redis instance||
|+--------------+   +--------------+|
+-----------------------------------+
```

```
+----------------+----------------+--------------------------------+
| x1             | metaserver(old)| metaserver new(key)            |
+----------------+----------------+--------------------------------+
| Application    | cluster        | application_<app_id>           |
+----------------+----------------+--------------------------------+
| Interface      | proxy          | Interface_<interface_id>       |
+----------------+----------------+--------------------------------+
| Proxy          | proxy instance | proxy_<proxy_id>               |
+----------------+----------------+--------------------------------+
| Cluster        | shard          | cluster_<cluster_id>           |
+----------------+----------------+--------------------------------+
| Node           | redis instance | node_<node_id>                 |
+----------------+----------------+--------------------------------+
```
# 2 metaserver command
## 2.1 Application
> * [X] 添加集群：MASET <app_id> <app_name>
>   * eg: maset 1 1
> * [X] 获取集群：MAGET <app_id>
> * [X] 删除集群：MADEL <app_id>
> * [ ] 集群详情：MADETAIl <app_id>
> * [ ] 初始化集群：MAINIT <app_id>
> * [ ] 重新初始化集群：MAREINIT <app_id> <slotstr>
> * [ ] 获取当前 metaserver 下所有集群：MAIDS
## 2.2 Interface
> * [X] 添加 Interface: MISET <interface_id> <app_id>
>   * eg: miset 1 1
> * [X] 获取 Interface: MIGET <interface_id>
> * [X] 删除 Interface: MIDEL <interface_id>
> * [ ] 获取详细信息：MIDETAIL <interface_id>
## 2.3 Cluster
> * [X] 添加分片：MCSET <cluster_id> <app_id>
>   * eg: mcset 1 1
> * [X] 获取分片：MCGET <cluster_id>
> * [X] 删除分片：（初始化集群后就删不了了）MCDEL <cluster_id>
> * [ ] 分片详情：MCDETAIL <cluster_id>
> * [ ] 修改分片主实例（内置）: MCMASTERCHANGE <cluster_id> <node_id>
> * [ ] 查看分片状态信息：MCSWSTAT <cluster_id>
## 2.4 Proxy
> * [X] 添加 proxy: MPSET <proxy_id> <interface_id> <region>
>   * eg: mpset 1 1 bj
> * [X] 获取 proxy: MPGET <proxy_id>
> * [X] 删除 proxy: MPDEL <proxy_id>
## 2.5 Node command
> * [X] 添加 node: MNSET <node_id> <cluster_id> <ip> <port> <type> <priority> <region>
>   * eg 添加主库: mnset 1 1 127.0.0.1 6379 1 10 bj
>   * eg 添加从库: mnset 2 1 127.0.0.1 6380 2 10 bj
> * [X] 获取 node: MNGET <node_id>
> * [X] 删除 node: MNDEL <node_id>
> * [ ] 修改 node 实例状态：MNUPDATE <node_id> <status> <ping_time>
> * [ ] 设置 node 实例不参加主从切换：MNIGNORE <node_id>
> * [ ] 设置 node 实例参加主从切换：MNRENEW <node_id>
## 2.6 TOPO command
> * [ ] proxy 拉取全量拓扑信息：PFSYNC <proxy_id> <interface_id>

# 3 数据模型
## 3.1 Application

> * name: 用作 twemproxy 的 pool name
> * interface: 绑定的 interface id
> * cluster_num: cluster num
>   * eg: 2
> * clusters: cluster 列表字符串
>   * eg: 1000,1001
> * slots: slot 列表字符串，长度 16384, 元素为 cluster_id
>   * eg: 1000,1001,1000,1001,1000,1001...

## 3.2 interface

> * application: app_id
> * proxy_num: proxy num
> * proxys: proxy 列表字符串

## 3.3 cluster

> * application: 关联的应用 id
> * seq_id: 序列号
> * master: master 的 node_id
> * slave_num: 从库的数量
> * slaves: 从库的 node_id, 使用逗号分割
> * flags: flag

## 3.4 proxy

> * interface: interface_id
> * region: 地域
>   * eg: bj
> * status
>   * eg:
> * [ ] last_ping_time: proxy 上次探活时间
> * [ ] last_sync_time: proxy 上次 pfsync 的时间

## 3.5 node

> * cluster
> * ip
> * port
> * role: 实例类型，1 代表主，2 代表从
> * priority
> * region
> * status: 实例状态，0 代表未初始化，1 代表在线，2 代表离线
> * [ ] last_ping_time: 上一次探活 redis 的时间

## 3.6 topo

### 3.6.1 pfsync 返回信息
```
127.0.0.1:10040> pfsync 1 1
 1) "size"              // pool_num, twemproxy pool 的个数
 2) "1"
 3) "name"              // pool_name, twemproxy pool name, 这里为 app_id
 4) "1"
 5) "shard_num"         // 分片数
 6) "2"
 7) "shards"            // 分片详情
 8) "1:10:<ip>:<port>,<ip>:<port>|2:20:<ip>:<port>,<ip>:<port>"
 9) "slots"
10) "1,2,1,2,1,..."     // 共 16384 个，元素为 shard_seq_id
```

```
/* the sentinel info response is a defined style msg like the sample shown below
 *  *10\r\n
 *  $4\r\nsize\r\n
 *  $1\r\n1\r\n
 *  $4\r\nname\r\n
 *  $4\r\n3501\r\n
 *  $9\r\nshard_num\r\n
 *  $1\r\n3\r\n
 *  $6\r\nshards\r\n
 *  $75\r\n1:4:10.50.40.31:8302,10.50.40.31:8303|2:5:10.50.40.31:8301,10.50.40.31:8304
 *  $5\r\nslots\r\n
 *  $32767\r\n1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1......\r\n
 */
```
### 3.6.2 pfsync 信息说明
```
/******************************************************************************************
 * 解析 pfsync 结果的 shard 部分，消息格式为：
 * shard_seq_id:global_id:master_ip:master_port,slave_ip:slave_port,slave_ip:slave_port|shard_seq_id:global_id:maser_ip:master_port,slave_ip:slave_port,slave_ip:slave_port
 * shard_seq_id 为从 1 开始的自增 id
 * global_id 为外部传进来的唯一 shard id
 *
 * proxy 内存中使用数组来维护所有的 pool, shard, server, 每个 pool 的组织结果如下：
 *
 *                  |   shard1        |   shard2          |   shard3        |
 *                  |-------------------------------------------------------|-
 * pool->server --> | master_ip:port  |   master_ip:port  |   master_ip:port|
 *                  |-------------------------------------------------------|-
 *                  | master_ip:port  |   master_ip:port  |   master_ip:port| //主可读
 *                  | slave_ip:port   |   slave_ip:port   |   slave_ip:port |
 *                  | slave_ip:port   |   slave_ip:port   |   slave_ip:port |
 *                  | slave_ip:port   |   slave_ip:port   |   slave_ip:port |
 *                  |                 |   slave_ip:port   |                 |
 *                  |-------------------------------------------------------|-
 *
 * 收到 pfsync 后可能增删 shard、增删 slavs、切主...
 * 数组中的元素严格保存着所有 pfsync 返回的结果，对于删除 slave 这种操作，proxy 内存中必须从
 * 数组中删除。对于从库宕机或者主库宕机并主从切换以后，pfsync 并未将故障节点剔除，此时依赖
 * proxy 中的健康检查机制实现屏蔽
 *****************************************************************************************/
```

### 3.6.3 topo 更新机制

metaserver 遇到如下情况时，将会通过 pub/sub 方式通知到 proxy，proxy 会断开当前链接，重新拉取一次拓扑

> 增加 node
```
// old
1) "message"
2) "proxy.78951"
3) "redis_inst 906193 add 4740 1 127473 xx.xx.xx.xx 2040 2"


// new
1) "message"
2) "interface.<interface_id>"
3) "node <node_id> add <app_id> 1 <cluster_id> <ip> <port> <role>"

proxy 仅匹配关键字 add
```
> 删除 node
```
// old
1) "message"
2) "proxy.78951"
3) "redis_inst 683861 del 4740 1 127473 xx.xx.xx.xx 2191 2"

// new
1) "message"
2) "interface.<interface_id>"
3) "node <node_id> del <app_id> 1 <cluster_id> <ip> <port> <role>"

proxy 仅匹配关键字 add
```
> 切主
```
// old
1) "message"
2) "proxy.78951"
3) "redis_inst 771346 master 4740 1 127473 xx.xx.xx.xx 2000 1"

// new
1) "message"
2) "interface.<interface_id>"
3) "node <node_id> master <app_id> 1 <cluster_id> <ip> <port> <role>"
```

#### 备注
```
(1) proxy 发送 pfsync 命令后，仅使用 ping 命令与 metaserver 进行交互, 当发起其他命令时返回此错误
    (error) ERR only (P)SUBSCRIBE / (P)UNSUBSCRIBE / PING / QUIT allowed in this context

(2) metaserver topo 变更时，将消息进行 pub 之后，proxy 通过 ping 命令获取 msg
    > ping
    PONG
    > ping
    PONG
    > ping
    1) "message"
    2) "proxy.78951"
    3) "redis_inst 771346 master 4740 1 127473 xx.xx.xx.xx 2000 1"
    > ping
    PONG
```
# 4 创建集群列子
```
ip="127.0.0.1"
port=11001

# app="10000", name="10000"
redis-cli -h ${ip} -p ${port} maset 10000 10000

# interface="10000"
redis-cli -h ${ip} -p ${port} miset 10000 10000

# clusters="10000,10001"
redis-cli -h ${ip} -p ${port} mcset 10000 10000
redis-cli -h ${ip} -p ${port} mcset 10001 10000

# proxys="10000"
redis-cli -h ${ip} -p ${port} mpset 10000 10000 bj

# cluster10000 master
redis-cli -h ${ip} -p ${port} mnset 10000 10000 127.0.0.1 6380 1 10 bj
# cluster10000 slave
redis-cli -h ${ip} -p ${port} mnset 10001 10000 127.0.0.1 6381 2 10 bj
redis-cli -h ${ip} -p ${port} mnset 10002 10000 127.0.0.1 6382 2 10 bj

# cluster10001 master
redis-cli -h ${ip} -p ${port} mnset 10003 10001 127.0.0.1 6383 1 10 bj
# cluster10001 slave
redis-cli -h ${ip} -p ${port} mnset 10004 10001 127.0.0.1 6384 2 10 bj
redis-cli -h ${ip} -p ${port} mnset 10005 10001 127.0.0.1 6385 2 10 bj

# init
redis-cli -h ${ip} -p ${port} mainit 10000
```
