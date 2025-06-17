# cfgserver

# 1 入门
* [leveldb 入门](https://github.com/meetbill/cfgserver/wiki/goleveldb)
# 2 将 ledisdb 嵌入到 uhaha 项目中
* [ledis](https://github.com/meetbill/cfgserver/wiki/ledis)
# 3 实现 metaserver
## 3.1 故障切换逻辑
* 方案一：仅只有主监听端口，旧主故障时，raft 选出新主之后再启动服务
* 方案二：从节点实现 moved 命令
