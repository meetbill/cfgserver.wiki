<!-- vim-markdown-toc GFM -->

* [1 安装](#1-安装)
* [2 使用](#2-使用)
    * [2.1 打开、创建数据库](#21-打开创建数据库)
    * [2.2 写入一个 Key 数据](#22-写入一个-key-数据)
    * [2.3 读取一个 Key 数据](#23-读取一个-key-数据)
    * [2.4 遍历数据库](#24-遍历数据库)
    * [2.5 读取某个前缀的所有 KEY 数据](#25-读取某个前缀的所有-key-数据)
    * [2.6 删除某个 KEY](#26-删除某个-key)
* [3 例子](#3-例子)

<!-- vim-markdown-toc -->
# 1 安装
```
go get github.com/syndtr/goleveldb/leveldb
```
# 2 使用
## 2.1 打开、创建数据库
```
db, err := leveldb.OpenFile("./block.db", nil)
```
## 2.2 写入一个 Key 数据
```
err = db.Put([]byte("hello"), []byte("world"), nil)
```
## 2.3 读取一个 Key 数据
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
## 2.5 读取某个前缀的所有 KEY 数据
读出来的数据会被放进一个 Iterator 中。加入数据库现在有 key-$num 为头的数条数据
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
## 2.6 删除某个 KEY
```
err = db.Delete([]byte("key-3"), nil)
```
# 3 例子

```go
package main
import (
	"fmt"
	"strconv"
	"crypto/md5"
	"github.com/syndtr/goleveldb/leveldb"
	"github.com/syndtr/goleveldb/leveldb/util"
)
var md = md5.New()
// 测试专用
func Read(db *leveldb.DB, num int) {
	var kStr string
	var haskKey string
	kStr = strconv.Itoa(num)
	md.Write([]byte(kStr))
	haskKey = fmt.Sprintf("%x", md.Sum(nil))
	md.Reset()
	db.Get([]byte(haskKey), nil)
}
// 测试专用
func Write(db *leveldb.DB, num int) {
	var kStr string
	var haskKey string
	kStr = strconv.Itoa(num)
	md.Write([]byte(kStr))
	haskKey = fmt.Sprintf("%x", md.Sum(nil))
	md.Reset()
	db.Put([]byte(haskKey), []byte(kStr), nil)
}
func main() {
	// 打开数据库文件 /path/to/db ,第一个参数为存放数据的目录，不是具体文件
	// o := &opt.Options{	Filter: filter.NewBloomFilter(10),}
	// OpenFile 第 2 个参数这里指定为 nil，在数据集大时可设置比如布隆过滤器。
	// *opt.Options 为 nil 默认为 false ，true 为只读模式 ReadOnly
	db, _ := leveldb.OpenFile("levdb", nil)
	defer db.Close()
	// 读数据库：Get(key,nil)，写数据库：Put(key,value,nil)
	// Put 第三个参数为 nil，默认就好，默认时写的时候如果机器崩了数据会丢失。
	// key 和 value 都是字节 slice
	_ = db.Put([]byte("key1"), []byte("好好检查"), nil)
	_ = db.Put([]byte("key2"), []byte("天天向上"), nil)
	_ = db.Put([]byte("key:3"), []byte("就会一个本事"), nil)
	_ = db.Put([]byte("uname"), []byte("Jim"), nil)
	_ = db.Put([]byte("time"), []byte("1450932202"), nil)
	// 读数据库：Get(key,nil)，返回字节 slice
	data, _ := db.Get([]byte("key1"), nil)
	fmt.Println("key1=>", string(data))
	// 删除某个 key(key,nil)，key 不存在时并不返回错误
	_ = db.Delete([]byte("key"), nil)
	//迭代数据库内容：
	iter := db.NewIterator(nil, nil)
	fmt.Println("迭代所有 key/value")
	for iter.Next() {
		key := iter.Key()
		value := iter.Value()
		fmt.Println(string(key), "=>", string(value))
	}
	iter.Release()
	iter.Error()
	//Seek()定位到比给定 key 值（字节值）要大的第一个 key，可 next 迭代所有筛选出的 key/value:
	iter = db.NewIterator(nil, nil)
	fmt.Println("\nSeek()按值筛选查找 key")
	for ok := iter.Seek([]byte("t")); ok; ok = iter.Next() {
		// Use key/value.
		fmt.Println("Seek-then-Iterate:")
		fmt.Println(string(iter.Key()), "=>", string(iter.Value()))
	}
	iter.Release()
	//迭代内容子集：start 表示 key 中包含有的字符串， Limit 表示 key 不能包含有字符串
	fmt.Println("\n 按照指定（排除）条件筛选 key")
	iter = db.NewIterator(&util.Range{Start: []byte("key"), Limit: []byte("no")}, nil)
	for iter.Next() {
		// Use key/value.
		fmt.Println("Iterate over subset of database content:")
		fmt.Println(string(iter.Key()), "=>", string(iter.Value()))
	}
	iter.Release()
	//迭代子集内容，key 的前缀是指定字符串：
	fmt.Println("\n 查找指定前缀 key")
	iter = db.NewIterator(util.BytesPrefix([]byte("key")), nil)
	for iter.Next() {
		// Use key/value.
		fmt.Println("Iterate over subset of database content with a particular prefix:")
		fmt.Println(string(iter.Key()), "=>", string(iter.Value()))
	}
	iter.Release()
	_ = iter.Error()
	//批量写：
	batch := new(leveldb.Batch)
	var kStr string
	var batchkey string
	for i := 0; i < 10; i++ {
		kStr = strconv.Itoa(i)
		md.Write([]byte(kStr))
		batchkey = fmt.Sprintf("%x", md.Sum(nil))
		batch.Put([]byte(batchkey), []byte(kStr))
	}
	md.Reset()
	batch.Delete([]byte("lazy"))
	_ = db.Write(batch, nil)
}
```
