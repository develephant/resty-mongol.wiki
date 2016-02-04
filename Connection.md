Requring the module will return a function that creates a Mongo __object__ when called:

```lua
local mongol = require "resty.mongol"
local mongo = mongol() -- return a connection object
```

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
### :set_db_handle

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
local ok, err = mongo:timeout( timeout_ms )
```
####ok,err = conn:set_timeout(msec)
Sets socket connecting, reading, writing timeout value, unit is milliseconds.

In case of success, returns 1. In case of errors, returns nil with a string describing the error.

####ok,err = conn:set_keepalive(msec, pool_size)
Keeps the socket alive for `msec` by ngx_lua cosocket.

In case of success, returns 1. In case of errors, returns nil with a string describing the error.

####times,err = conn:get_reused_times()
Returns the socket reused times.

In case of success, returns times. In case of errors, returns nil with a string describing the error.

####bool, hosts = conn:ismaster()
Returns a boolean indicating if this is the master server and a table of other hosts this server is replicating with
or `nil, err` on failure.

####newconn = conn:getprimary ( [already_checked] )
Returns a new connection object that is connected to the primary server
or `nil , errmsg` on failure.

The returned connection object may be this connection object itself.

####conn:shutdown()
Shuts down the server. Returns nothing.
