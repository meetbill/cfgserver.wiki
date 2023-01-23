```
+----------------+----------------+--------------------------------+
| x1             | metaserver(old)| metaserver new(key)            |
+----------------+----------------+--------------------------------+
| Application    | cluster        | app_<app_id>                   |
+----------------+----------------+--------------------------------+
| Interface      | proxy          |                                |
+----------------+----------------+--------------------------------+
| Proxy          | proxy instance | proxy_<proxy_id>               |
+----------------+----------------+--------------------------------+
| Cluster        | shard          | cluster_<cluster_id>           |
+----------------+----------------+--------------------------------+
| Node           | redis instance | node_<node_id>                 |
+----------------+----------------+--------------------------------+
```
# pfsync 返回信息
```
127.0.0.1:10040> pfsync 1 1
 1) "size"
 2) "1"
 3) "name"
 4) "1"                 // <app_id>
 5) "shard_num"
 6) "2"
 7) "shards"
 8) "1:10:<ip>:<port>,<ip>:<port>|2:20:<ip>:<port>,<ip>:<port>"
 9) "slots"
10) "1,2,1,2,1,..."     // 共 16384 个, 元素为 shard_id
11) "redis_password"
12) "xxxxxxxxxxxxxx"
13) "6825888fae3aeb31be735ecd1a64216f"
14) "proxy_password"
15) ""
16) ""
17) "meta_password"
18) ""
19) ""
```
# pfsync 信息说明
```
/******************************************************************************************
 * 解析pfsync结果的shard部分，消息格式为：
 * shard_id:global_id:master_ip:master_port,slave_ip:slave_port,slave_ip:slave_port|shard_id:global_id:maser_ip:master_port,slave_ip:slave_port,slave_ip:slave_port
 * shard_id 为从 1 开始的自增 id
 * global_id 为外部传进来的唯一 shard id
 *
 * proxy内存中使用数组来维护所有的pool, shard, server, 每个pool的组织结果如下：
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
 * 收到pfsync后可能增删shard、增删slavs、切主...
 * 数组中的元素严格保存着所有pfsync返回的结果，对于删除slave这种操作，proxy内存中必须从
 * 数组中删除。对于从库宕机或者主库宕机并主从切换以后，pfsync并未将故障节点剔除，此时依赖
 * proxy中的健康检查机制实现屏蔽
 *****************************************************************************************/
```
