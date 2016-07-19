You will need a Mongo database connection object for these methods. See [[Connection|Connection]].

__Methods:__

 - [[list_collections|Database#list_collections]]
 - [[get_col|Database#get_col]]
 - [[add_user|Database#add_user]]
 - [[auth|Database#auth]]
 - [[get_gridfs|Database#get_gridfs]]
 - [[drop_database|Database#drop_database]]

## Collections

### :list_collections

List the collections for the currently selected database.

__Parameters__

None

__Returns__

A table array of collections, or nil.

```lua
local collections = db:list_collections()
for _, collection in ipairs( collections ) do
  print( collection.name )
end
```

### :get_col

Get a collection reference from the database.

__Parameters__

|Name|Description|Default|Required|
|----|-----------|-------|--------|
|collection_name|A string name of the collection|none|Yes|

__Returns__

A collection object, or nil.

```lua
local collection = db:get_col( collection_name )
```

## Authentication

### :add_user

Adds a database User for authentication.

__Parameters__

|Name|Description|Default|Required|
|----|-----------|-------|--------|
|username|A string name for the database User|none|Yes|
|password|A string password for the database User|none|Yes|

__Returns__

On success returns 1, or nil and error message.

```lua
local ok, err = db:add_user( username, password )
```

### :auth

Authenticates a User with the database.

__Parameters__

|Name|Description|Default|Required|
|----|-----------|-------|--------|
|username|A string name for the database User|none|Yes|
|password|A string password for the database User|none|Yes|

__Returns__

On success returns 1, or nil and error message.

```lua
local ok, err = db:auth( username, password )
```

## GridFS

### :get_gridfs

Usage unknown.

__Parameters__

|Name|Description|Default|Required|
|----|-----------|-------|--------|
|fs|Usage unknown|?|?|

__Returns__

A gridfs object.

```lua
local gridfs = db:get_gridfs( fs )
```

## Maintenance

### :drop_database

Removes the selected database, and all related collections.

__Parameters__

None

__Returns__

Nothing

```lua
db:drop_database()
```
