# Item Caching

## **lib:Cache(_Type, id, callback, args_)**

Caches either the supplied item or currency.

### **Args**

-   **Type**: "item" or "currency"
-   See [CacheItem](#libcacheitemitemid-callback-args) for the remainder of arguments.

### **Usage**

If you are dealing with data that may be either items or currencies, this method allows you to call the same callback function regardless of the _Type_.

## **lib:CacheItem(_itemID, callback, args_)**

Caches the supplied itemID.

### **Args**

-   **itemID**: the id of the item to be cached
-   **callback**: a function to be called when the item has been successfully cached
-   **args**: a table containing arguments to be passed to _callback_

### **Usage**

```lua
lib:CacheItem(itemID, function(success, itemID, arg1, arg2, ...)
    -- success and itemID are supplied by the library
    -- arg1, arg2, and ... are supplied in a table as the third argument of this library call
    if success then
        -- Item is valid and cached
        local name = GetItemInfo(id)

        -- Do something here
    else
        -- Invalid item ID
    end
end, {arg1, arg2, ...})
```
