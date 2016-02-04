### Under development.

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

bool = gridfs:get(file_handler, fields)

Writes first object matches fields into file_handler. This API will malloc a buffer in file size in memory.

### :insert

n, err = gridfs:insert(file_handler, meta, safe)

Returns 0 for success, or nil with error message.

file_handler is file handler returned by io:open().
meta is a table include _id, filename, chunkSize, contentType, aliases, metadata or anything the user wants to store. Default meta.filename is the object id in string.
safe can be a boolean or integer, defaults to 0. If 1, the program will issue a cmd getlasterror to server to query the result. If false, return value n would always be -1
gridfs_file, err = gridfs:new(meta)

Returns a new gridfs file object, or nil with error message.

meta is a table include _id, filename, chunkSize, contentType, aliases, metadata or anything the user wants to store. Default meta.filename is the object id in string.


## Grid FS File Object

### :read

n, err = gridfs_file:read(size, offset)

Returns number of bytes read from mongodb, or nil with error message.

offset start from 0
n, err = gridfs_file:write(buf, offset, size)

Returns number of bytes written into mongodb, or nil with error message.

offset is the file offset(should not beyond the end of the file), starting from 0.
size is the number of bytes to be written.

### :flush

gridfs_file:flush()

Flushes cached data in memory to the database. Should always be called at the end of a file write.

### :update_md5

bool, err = gridfs_file:update_md5()

Hashes the file content and updates the md5 in file collection.