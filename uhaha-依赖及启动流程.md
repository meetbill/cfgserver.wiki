```
module github.com/tidwall/uhaha

go 1.18

require (
	github.com/golang/snappy v0.0.4
	github.com/gomodule/redigo v1.8.9
	github.com/hashicorp/go-hclog v1.4.0
	github.com/hashicorp/raft v1.3.11
	github.com/hashicorp/raft-boltdb/v2 v2.2.2
	github.com/tidwall/btree v1.5.2                // [btree] 直接使用 levledb 即可，不需要使用 btree
	github.com/tidwall/hashmap v1.8.0              // [hashmap]
	github.com/tidwall/match v1.1.1                // re
	github.com/tidwall/raft-leveldb v0.2.1
	github.com/tidwall/redcon v1.6.0
	github.com/tidwall/redlog/v2 v2.0.4            // Redis style logger
	github.com/tidwall/sds v0.3.0                  // 用于读取和写入自定义数据流
)

require (
	github.com/armon/go-metrics v0.0.0-20190430140413-ec5e00d3c878 // indirect
	github.com/boltdb/bolt v1.3.1 // indirect
	github.com/fatih/color v1.13.0 // indirect
	github.com/hashicorp/go-immutable-radix v1.0.0 // indirect
	github.com/hashicorp/go-msgpack v0.5.5 // indirect
	github.com/hashicorp/golang-lru v0.5.0 // indirect
	github.com/klauspost/cpuid/v2 v2.0.9 // indirect
	github.com/mattn/go-colorable v0.1.12 // indirect
	github.com/mattn/go-isatty v0.0.14 // indirect
	github.com/syndtr/goleveldb v1.0.0 // indirect
	github.com/zeebo/xxh3 v1.0.2 // indirect
	go.etcd.io/bbolt v1.3.5 // indirect
	golang.org/x/crypto v0.0.0-20201116153603-4be66e5b6582 // indirect
	golang.org/x/sys v0.0.0-20220520151302-bc2c85ada10a // indirect
	golang.org/x/term v0.0.0-20201113234701-d7a72108b828 // indirect
)
```

# 启动时初始化的配置
```
type Config struct {
	cmds      map[string]command // appended by AddCommand
	catchall  command            // set by AddCatchallCommand
	services  []serviceEntry     // appended by AddService
	jsonType  reflect.Type       // used by UseJSONSnapshots
	jsonSnaps bool               // used by UseJSONSnapshots

	// Name gives the server application a name. Default "uhaha-app"
	Name string

	// Version of the application. Default "0.0.0"
	Version string

	// GitSHA of the application.
	GitSHA string

	// Flag is used to manage the application startup flags.
	Flag struct {
		// Custom tells Main to not automatically parse the application startup
		// flags. When set it is up to the user to parse the os.Args manually
		// or with a different library.
		Custom bool
		// Usage is an optional function that allows for altering the usage
		// message.
		Usage func(usage string) string
		// PreParse is an optional function that allows for adding command line
		// flags before the user flags are parsed.
		PreParse func()
		// PostParse is an optional function that fires after user flags are
		// parsed.
		PostParse func()
	}

	// Snapshot fires when a snapshot
	Snapshot func(data interface{}) (Snapshot, error)

	// Restore returns a data object that is fully restored from the previous
	// snapshot using the input Reader. A restore operation on happens once,
	// if needed, at the start of the application.
	Restore func(rd io.Reader) (data interface{}, err error)

	// UseJSONSnapshots is a convienence field that tells the machine to use
	// JSON as the format for all snapshots and restores. This may be good for
	// small simple data models which have types that can be fully marshalled
	// into JSON, ie. all imporant data fields need to exportable (Capitalized).
	// For more complicated or specialized data, it's proabably best to assign
	// custom functions to the Config.Snapshot and Config.Restore fields.
	// It's invalid to set this field while also setting Snapshot and/or
	// Restore. Default false
	UseJSONSnapshots bool

	// Tick fires at regular intervals as specified by TickDelay. This function
	// can be used to make updates to the database.
        // 按 TickDelay 规定的定期间隔触发 Tick。此函数可用于更新数据库。
	Tick func(m Machine)

	// DataDirReady is an optional callback function that fires containing the
	// path to the directory where all the logs and snapshots are stored.
	DataDirReady func(dir string)

	// LogReady is an optional callback function that fires when the logger has
	// been initialized. The logger is can be safely used concurrently.
	LogReady func(log Logger)

	// ServerReady is an optional callback function that fires when the server
	// socket is listening and is ready to accept incoming connections. The
	// network address, auth, and tls-config are provided to allow for
	// background connections to be made to self, if desired.
	ServerReady func(addr, auth string, tlscfg *tls.Config)

	// ConnOpened is an optional callback function that fires when a new
	// network connection was opened on this machine. You can accept or deny
	// the connection, and optionally provide a client-specific context that
	// stick around until the connection is closed with ConnClosed.
	ConnOpened func(addr string) (context interface{}, accept bool)

	// ConnClosed is an optional callback function that fires when a network
	// connection has been closed on this machine.
	ConnClosed func(context interface{}, addr string)

	// ResponseFilter is and options function used to filter every response
	// prior to send into a client connection.
	ResponseFilter ResponseFilter

	// StateChange is an optional callback function that fires when the raft
	// state has changed.
	StateChange func(state State)

	// LocalConnector is an optional callback function that returns a new
	// connector that allows for establishing "local" connections through
	// the Redis protocol. A local connection bypasses the network and
	// communicates directly with this server, though the same process.
	LocalConnector func(lconn LocalConnector)

	LocalTime   bool          // default false
	TickDelay   time.Duration // default 200ms
	BackupPath  string        // default ""
	InitialData interface{}   // default nil
	NodeID      string        // default "1"
	Addr        string        // default ":11001"
	DataDir     string        // default "data"
	LogOutput   io.Writer     // default os.Stderr
	LogLevel    string        // default "notice"
	JoinAddr    string        // default ""
	Backend     Backend       // default LevelDB
	NoSync      bool          // default false
	OpenReads   bool          // default false
	MaxPool     int           // default 8
	TLSCertPath string        // default ""
	TLSKeyPath  string        // default ""
	Auth        string        // default ""
	Advertise   string        // default ""
	TryErrors   bool          // default false (return TRY instead of MOVED)
	InitRunQuit bool          // default false
}
```

```
func main() {
	var conf uhaha.Config
        // 服务名
	conf.Name = "kvdb"
        // 服务版本
	conf.Version = "0.1.0"
        // data
	conf.InitialData = new(database)
        // 生成快照
	conf.Snapshot = snapshot
        // 恢复数据
	conf.Restore = restore
        // 定时
	conf.Tick = tick

	conf.AddWriteCommand("set", cmdSET)
	conf.AddWriteCommand("del", cmdDEL)
	conf.AddReadCommand("get", cmdGET)
	conf.AddReadCommand("keys", cmdKEYS)
	conf.AddReadCommand("dbsize", cmdDBSIZE)
	conf.AddIntermediateCommand("monitor", cmdMONITOR)
	conf.AddIntermediateCommand("setrandquote", cmdSETRANDQUOTE)

	uhaha.Main(conf)
}
```