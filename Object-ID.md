Each Mongo document contains a special __Object ID__ object (`_id`).

__Methods:__

 - [[tostring|Object-ID#tostring]]
 - [[get_ts|Object-ID#get_ts]]
 - [[get_pid|Object-ID#get_pid]]
 - [[get_hostname|Object-ID#get_hostname]]
 - [[get_inc|Object-ID#get_inc]]

### :tostring

The object id string representation.

__Parameters__

None

__Returns__

A string

```lua
local id_str = doc._id:tostring()
```

### :get_ts

The timestamp of the object id.

__Parameters__

None

__Returns__

Timestamp

```lua
local ts = doc._id:get_ts()
```

### :get_pid

The process identifier.

__Parameters__

None

__Returns__

A process id.

```lua
local pid = doc._id:get_pid()
```

### :get_hostname

The object id hostname.

__Parameters__

None

__Returns__

A hostname

```lua
local hostname = doc._id:get_hostname()
```

### :get_inc

Unknown usage.

__Parameters__

None

__Returns__

Unknown

```lua
local inc = doc._id:get_inc()
```
