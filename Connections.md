Requring the module will return a function that connects to mongod when called (see below).

```lua
mongol = require "resty.mongol"
conn = mongol( host, port ) -- return a connection object
```
__Parameters__

|Name|Description|Default|Required|
|----------|-----------|-------|--------|
|host|The mongod host address|"localhost"|No|
|port|The mongod port number|27017|No|

__Returns:__

A mongodb connection object.
