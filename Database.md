## Collections

You will need a Mongo database object for these methods. See [Connection](Connection).

### listCollections

List the collections for the currently selected database.

__Parameters__

None

__Returns__

A table array of collections, or nil.

```lua
local collections = db:listCollections()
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
