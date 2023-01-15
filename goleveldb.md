
<!-- vim-markdown-toc GFM -->

* [1 安装](#1-安装)
* [2 使用](#2-使用)
    * [2.1 打开、创建数据库](#21-打开创建数据库)
    * [2.2 写入一个Key数据](#22-写入一个key数据)
    * [2.3 读取一个Key数据](#23-读取一个key数据)
    * [2.4 遍历数据库](#24-遍历数据库)
    * [2.5 读取某个前缀的所有KEY数据](#25-读取某个前缀的所有key数据)
    * [2.6 删除某个KEY](#26-删除某个key)

<!-- vim-markdown-toc -->
# 1 安装
```
go get github.com/syndtr/goleveldb/leveldb
```
# 2 使用
## 2.1 打开、创建数据库
```
db, err := leveldb.OpenFile("./block.db", nil)
defer db.Close()
```
## 2.2 写入一个Key数据
```
err = db.Put([]byte("hello"), []byte("world"), nil)
```
## 2.3 读取一个Key数据
```
data, _ := db.Get([]byte("hello"), nil)  
```
## 2.4 遍历数据库
```
iter := db.NewIterator(nil, nil)  
for iter.Next() {  
    logger.Debug(iter.Key() + iter.Value())  
}  
```
## 2.5 读取某个前缀的所有KEY数据
读出来的数据会被放进一个Iterator中。加入数据库现在有key-$num为头的数条数据
```
iter := db.NewIterator(dbUtil.BytesPrefix([]byte("key-")), nil)
```
遍历读取这些数据
```
for iter.Next() {
    logger.Debug(string(iter.Key()) + string(iter.Value()))
}
```
读取最后一条数据
```
if iter.Last() {
    logger.Debug(iter.Key() + iter.Value())
}
```
## 2.6 删除某个KEY
```
err = db.Delete([]byte("key-3"), nil)
```
