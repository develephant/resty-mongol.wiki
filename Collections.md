You will need a collection object for these methods. See [:get_col()](Database#get_col).

## Insert

### :insert

Insert a document or documents.

__Parameters__

|Name|Description|Default|Required|
|----|-----------|-------|--------|
|documents|A table array of documents (tables)|none|Yes|
|continue_on_error|processing ignores any doc insertion errors|none|No|
|safe|Issue a cmd `getlasterror` to server to query the result|false|No|

__Returns__

On success returns 0, or nil and error message.

__OR__

If `safe` is set to `true` then success is -1 or `getlasterror` result.

```lua
local n, err = collection:insert( documents, continue_on_error, safe )
```

## Update

## Remove

## Query

## Find

## Aggregation