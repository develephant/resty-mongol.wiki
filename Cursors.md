These methods require a cursor object. See [[Collections|Collections#cursor]].

## Traversing

### :next

Returns the next item and advances the cursor.

__Parameters__

None

__Returns__

```lua

```

### :limit

Limits the number of results returned.

__Parameters__

|Name|Description|Default|Required|
|----|-----------|-------|--------|
|amount|The limit amount|none|No|

__Returns__

Nothing

```lua
cursor:limit( amount )
```

### :sort

Sorted by given field and size.

__Parameters__

|Name|Description|Default|Required|
|----|-----------|-------|--------|
|field|The field and direction to sort on|none|Yes|
|size|Size of temp array to sort with|10000|No|

__Field and Direction__

Provide a table for the `field` parameter. 

|Flag|Sort Order|
|----|----------|
|\<field\>=1|Ascending sort|
|\<field\>=-1|Descending sort|

```lua
-- Sort on username ascending
{ username = 1 }
-- Sort on age descending
{ age = -1 }
```

__Returns__

A sorted table array.

```lua
local results = cursor:sort( field, size )
```
