Requring the module will return a function that connects to mongod:
it takes a host (default localhost) and a port (default 27017);
it returns a connection object.

```lua
mongol = require "resty.mongol"
conn = mongol() -- return a connection object
```