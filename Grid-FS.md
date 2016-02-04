### Under development.

__Methods:__

 - [[find_one|Grid-FS#find_one]]
 - [[find|Grid-FS#find]]
 - [[remove|Grid-FS#remove]]
 - [[get|Grid-FS#get]]
 - [[insert|Grid-FS#insert]]
 - [[new|Grid-FS#new]]
 - [[read|Grid-FS#read]]
 - [[write|Grid-FS#write]]
 - [[flush|Grid-FS#flush]]
 - [[update_md5|Grid-FS#update_md5]]


## Grid FS Object

### :find_one

__Parameters__

|Name|Description|Default|Required|
|----|-----------|-------|--------|
fields|Unknown usage|?|Yes|

__Returns__

A gridfs file object.

```lua
local gridfs_file = gridfs:find_one( fields )
```

### :find

__Parameters__

|Name|Description|Default|Required|
|----|-----------|-------|--------|
fields|Unknown usage|?|Yes|

__Returns__

A list of gridfs file objects.

```lua
local gridfs_files = gridfs:find( fields )
for _, file in ipairs( gridfs_files ) do
  print( file._id )
end
```

### :remove

__Parameters__

|Name|Description|Default|Required|
|----|-----------|-------|--------|
fields|Unknown usage|?|Yes|
singleRemove|Remove only the first result|0|No|
safe|Issues a cmd getlasterror|0|No|

__Returns__

Number of files been deleted, or nil with error message

```lua
local n, err = gridfs:remove(fields, continue_on_err, safe)
```

### :get

Writes the first matching file to `file_handle`. This API will malloc a buffer in file size in memory.

__Parameters__

|Name|Description|Default|Required|
|----|-----------|-------|--------|
file_handle|An open file handle|none|Yes|
fields|Fields to search for|none|Yes|

__Returns__

On success returns True, otherwise False.

```lua
local bool = gridfs:get(file_handle, fields)
```

### :insert

Insert a Grid FS file object.

__Parameters__

|Name|Description|Default|Required|
|----|-----------|-------|--------|
file_handle|A file handle returned from `io.open`|none|Yes|
meta|A file metatable (see below)|meta.filename|No|
safe|Issues a cmd getlasterror|0|No|

__Meta__

The meta table can contain any additional information related to the file.

 - _id
 - filename
 - chunkSize
 - contentType
 - aliases
 - metadata (user data)

__Returns__

On success 0, or nil with error message.

```lua
local file_handle = io.open('some/file/path')
local n, err = gridfs:insert(file_handle, meta, safe)
```

### :new

Creates a new Grid FS object.

__Parameters__

|Name|Description|Default|Required|
|----|-----------|-------|--------|
meta|A file metatable (see below)|meta.filename|Yes|

__Meta__

The meta table can contain any additional information related to the file.

 - _id
 - filename
 - chunkSize
 - contentType
 - aliases
 - metadata (user data)

__Returns__

A gridfs file object, or nil with error message

```lua
local gridfs_file, err = gridfs:new(meta)
```

## Grid FS File Object

### :read

Read a file.

__Parameters__

|Name|Description|Default|Required|
|----|-----------|-------|--------|
size|The number of bytes to read|none|Yes|
offset|Position to start the read|0|No|

__Returns__

Number of bytes read, or nil with error message.

```lua
local n, err = gridfs_file:read(size, offset)
```

### :write

Write a file.

__Parameters__

|Name|Description|Default|Required|
|----|-----------|-------|--------|
buf|File buffer?|none|Yes|
offset|Position to start the write|0|No|
size|The number of bytes to be written|none|Yes|

__Returns__

Returns number of bytes written, or nil with error message.

```lua
local n, err = gridfs_file:write(buf, offset, size)
```

### :flush

Flushes cached data in memory to the database. Should always be called at the end of a file write.

__Parameters__

None

__Returns__

Nothing

```lua
gridfs_file:flush()
```

### :update_md5

Hashes the file content and updates the md5 in file collection.

__Parameters__

None

__Returns__

True on success, or False and error message

```lua
local bool, err = gridfs_file:update_md5()
```
