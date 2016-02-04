Requring the module will return a function that Mongo connection object when called (see below).

```lua
local mongol = require "resty.mongol"
local connection = mongol() -- return a connection object
```

__Returns:__

A mongodb connection object.

Connection
----------

### :connect

Connect to a Mongo instance.

__Parameters__

|Name|Description|Default|Required|
|----------|-----------|-------|--------|
|host|The mongod host address|"localhost"|No|
|port|The mongod port number|27017|No|

__Returns__

On success returns 1, or nil and error message.

```lua
local ok, err = conn:connect( host, port )
```

### :databases

Get available databases from this instance.

__Parameters__

None

__Returns__

A Lua table describing databases on the server.

|Namespace|Type|
|---------|----|
|`databases.name`|String|
|`databases.empty`|Boolean|
|`databases.sizeOnDisk`|Number|

```lua
local ok, err = conn:connect( host, port )
```
### :set_db_handle

Select a database to use.

Connect to the mongod service.

__Parameters__

|Name|Description|Default|Required|
|----------|-----------|-------|--------|
|database_str|The name of a database|none|Yes|

__Returns__

Mongo database object, or nil.

```lua
local db = conn:new_db_handle( database_str )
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

####ok,err = conn:close()
Closes the connection.

In case of success, returns 1. In case of errors, returns nil with a string describing the error.

####bool, hosts = conn:ismaster()
Returns a boolean indicating if this is the master server and a table of other hosts this server is replicating with
or `nil, err` on failure.

####newconn = conn:getprimary ( [already_checked] )
Returns a new connection object that is connected to the primary server
or `nil , errmsg` on failure.

The returned connection object may be this connection object itself.

####databases = conn:databases ( )
Returns a table describing databases on the server.

|Namespace|Type|
|---------|----|
|`databases.name`|String|
|`databases.empty`|Boolean|
|`databases.sizeOnDisk`|Number|

####conn:shutdown()
Shutsdown the server. Returns nothing.

####db = conn:new_db_handle(database_name)
Returns a database object, or nil.