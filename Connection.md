Requring the module will return a function that creates a Mongo __object__ when called:

```lua
local mongol = require("resty.mongol")
local mongo = mongol:new() -- return a connection object
```

__Methods:__

 - [[connect|Connection#connect]]
 - [[databases|Connection#databases]]
 - [[new_db_handle|Connection#new_db_handle]]
 - [[close|Connection#close]]
 - [[set_timeout|Connection#set_timeout]]
 - [[set_keepalive|Connection#set_keepalive]]
 - [[get_reused_times|Connection#get_reused_times]]
 - [[ismaster|Connection#ismaster]]
 - [[getprimary|Connection#getprimary]]
 - [[shutdown|Connection#shutdown]]
 

Connection
----------

### :connect

Connect to a Mongo instance.

__Parameters__

|Name|Description|Default|Required|
|----------|-----------|-------|--------|
|host|The Mongo host address|"localhost"|No|
|port|The Mongo port number|27017|No|

__Returns__

On success returns 1, or nil and error message.

```lua
local ok, err = mongo:connect( host, port )
```

### :databases

Get available databases from this Mongo instance.

__Parameters__

None

__Returns__

A Lua table array describing databases on the server.

|Namespace|Type|
|---------|----|
|`databases.name`|String|
|`databases.empty`|Boolean|
|`databases.sizeOnDisk`|Number|

```lua
local dbs = mongo:databases()
for _, db in ipairs( dbs ) do
  ngx.say( db.name )
end
```
### :new_db_handle

Select a Mongo database to use.

__Parameters__

|Name|Description|Default|Required|
|----------|-----------|-------|--------|
|database_str|The name of a database|none|Yes|

__Returns__

Mongo database object, or nil.

```lua
local db = mongo:new_db_handle( database_str )
```

### :close

Close the connection to the Mongo instance.

__Parameters__

None

__Returns__

On success returns 1, or nil and error message.

```lua
local ok, err = mongo:close()
```

### :set_timeout

Sets socket connecting, reading, writing timeout value, unit is milliseconds.

__Parameters__

|Name|Description|Default|Required|
|----------|-----------|-------|--------|
|timeout_ms|The socket timeout in milliseconds|30000|No|

__Returns__

On success returns 1, or nil and error message.

```lua
local ok, err = mongo:set_timeout( timeout_ms )
```

### :set_keepalive

Keeps the socket alive for `msec` by ngx_lua cosocket.

__Parameters__

|Name|Description|Default|Required|
|----------|-----------|-------|--------|
|msec|The socket keep-alive in milliseconds|30000|No|
|pool_size|The size of the keep-alive socket pool|?|No|

__Returns__

On success returns 1, or nil and error message.

```lua
local ok, err = mongo:set_keepalive( msec, pool_size )
```

### :get_reused_times

Returns the how many times this socket has been reused (see `set_keepalive`).

__Parameters__

None

__Returns__

On success returns times reused, or nil and error message.

```lua
local times_reused, err = mongo:get_reused_times()
```

### :ismaster

Returns a boolean indicating if this is the master server and a table of other hosts this server is replicating with.

__Parameters__

None

__Returns__

On success returns Boolean and a table of hosts, or nil and error message.

```lua
local is_master, hostsOrErr = mongo:get_reused_times()
```

### :getprimary

Returns a new connection object that is connected to the primary server.

__Parameters__

|Name|Description|Default|Required|
|----------|-----------|-------|--------|
|already_checked|Boolean (usage unknown)|?|No|

__Returns__

On success returns connection object, or nil and error message.

```lua
local new_conn, err = mongo:getprimary()
```

### :shutdown

Shuts down the Mongo database server. 

___You probably don't want to use this. See [:close()](#close) instead.___

__Parameters__

None

__Returns__

Nothing

```lua
mongo:shutdown()
```