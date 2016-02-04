You will need a collection object for these methods. See [Database](Database).

## Add

### :insert

Add a new document or documents.

__Parameters__

|Name|Description|Default|Required|
|----|-----------|-------|--------|
|documents|A table array of documents (tables)|none|Yes|
|continue_on_error|Processing ignores any doc insertion errors|false|No|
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

### :delete

Remove a document or documents.

__Parameters__

|Name|Description|Default|Required|
|----|-----------|-------|--------|
|selector|A document query (table)|none|Yes|
|singleRemove|Only remove the first occurrence|false|No|
|safe|Issue a cmd `getlasterror` to server to query the result|false|No|

__Returns__

On success returns rows deleted, or nil and error message.

__OR__

If `safe` is set to `true` then success is -1 or `getlasterror` result.

```lua
local rows, err = collection:delete( selector, singleRemove, safe )
```

## Query

## Find

## Aggregation