Requring the module will return a function that connects to mongod when called (see below).

__Parameters__

|Name|Description|Default|Required|
|----------|-----------|-------|--------|
|host|The mongod host address|localhost|No|
|port|The mongod port number|27017|No|

__Returns:__

A mongodb connection object.

```lua
mongol = require "resty.mongol"
conn = mongol() -- return a connection object
```