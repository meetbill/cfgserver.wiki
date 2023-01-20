> Package Example
```golang
package main

import (
    "fmt"

    lediscfg "github.com/ledisdb/ledisdb/config"
    "github.com/ledisdb/ledisdb/ledis"
)

// Use Ledis's default config
func main() {
    cfg := lediscfg.NewConfigDefault()
    l, _ := ledis.Open(cfg)
    db, _ := l.Select(0)

    //<nil>
    fmt.Println(db.Set([]byte("hello"), []byte("world")))
    // [119 111 114 108 100] <nil>
    fmt.Println(db.Get([]byte("hello")))
}
```