Each Mongo document contains a special __Object ID__ object.

### :tostring

__Parameters__

None

__Returns__

The object id string representation

```lua
local id_str = doc.objectId:tostring()
```

### :get_ts

The timestamp of the object id.

__Parameters__

None

__Returns__

Timestamp

```lua
local ts = doc.objectId:get_ts()
```

### :get_pid

The process identifier.

__Parameters__

None

__Returns__

A process id.

```lua
local pid = doc.objectId:get_pid()
```

### :get_hostname

The object id hostname.

__Parameters__

None

__Returns__

A hostname

```lua
local hostname = doc.objectId:get_hostname()
```

### :get_inc

Unknown usage.

__Parameters__

None

__Returns__

Unknown

```lua
local inc = doc.objectId:get_inc()
```
