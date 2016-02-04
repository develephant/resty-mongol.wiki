Each record contains a special __Object ID__ object.

### :tostring

__Parameters__

None

__Returns__

The object id string representation

```lua
local id_str = record.objectId:tostring()
```

### :get_ts

The timestamp of the object id.

__Parameters__

None

__Returns__

Timestamp

```lua
local ts = record.objectId:get_ts()
```

### :get_pid

The process identifier.

__Parameters__

None

__Returns__

A process id.

```lua
local pid = record.objectId:get_pid()
```

### :get_hostname

The object id hostname.

__Parameters__

None

__Returns__

A hostname

```lua
local hostname = record.objectId:get_hostname()
```

### :get_inc

Unknown usage.

__Parameters__

None

__Returns__

Unknown

```lua
local inc = record.objectId:get_inc()
```
