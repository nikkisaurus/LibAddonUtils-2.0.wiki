# Caching

## :Cache(_Type, id, callback, args_)

Caches either the supplied item or currency.

**Args**

-   **Type**:
    -   **_item_**
    -   **_currency_**
-   See [CacheItem](#cacheitemitemid-callback-args) for the _id_, _callback_, and _args_.

**Usage**

If you are dealing with data that may be either items or currencies, this method allows you to call the same callback function regardless of the _Type_.

## :CacheItem(_itemID, callback, args_)

Caches the supplied itemID.

**Args**

-   **itemID**: the id of the item to be cached
-   **callback**: a function to be called when the item has been successfully cached
-   **args**: a table containing arguments to be passed to _callback_

**Usage**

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

# Number Manipulation

## :iformat(_i, fType, roundDown_)

Formats the supplied integer

**Args**

-   **i**: integer to be formatted
-   **fType**:
    -   **_1_** - adds commas to the integer (2000 -> 2,000)
    -   **_2_** - abbreviates the integer (2000 -> 2k)
-   **roundDown**: floors (rounds down) the integer

**Returns**

-   the formatted integer as a string

## :round(num, decimals, roundDown)

Rounds a number to x decimals.

**Args**

-   **num**: integer to be rounded
-   **decimals**: number of decimal places to round to
-   **roundDown**: floors (rounds down) the number

**Returns**

-   the rounded integer

# String Manipulation

## .ChatColors

Table containing opening color codes.

**Keys**

-   **_BLUE_**
-   **_CHOCOLATE_**
-   **_CYAN_**
-   **_GOLD_**
-   **_GOLD2_**
-   **_GREEN_**
-   **_GREENYELLOW_**
-   **_GREY_**
-   **_IVORY_**
-   **_LIGHTBLUE_**
-   **_LIGHTRED_**
-   **_LIGHTYELLOW_**
-   **_MAGENTA_**
-   **_ORANGEY_**
-   **_PURPLE_**
-   **_RED_**
-   **_SEXBLUE_**
-   **_SEXGREEN_**
-   **_SEXHOTPINK_**
-   **_SEXPINK_**
-   **_SEXTEAL_**
-   **_SPRINGGREEN_**
-   **_SUBWHITE_**
-   **_TORQUISEBLUE_**
-   **_WHITE_**
-   **_YELLOW_**

## :ColorFontString(str, color)

Colors the supplied fontstring.

**Args**

-   **str**: string to be colored
-   **color**: see [ChatColors](#chatcolors)

**Returns**

-   the colored fontstring
