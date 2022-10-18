## :Embed(target)

Embeds this library into the target table.

**Args**

-   **target**: table object to embed the library into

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

# Miscellaneous

## :AddSpecialFrame(_frame, frameName_)

Adds the supplied frame to UISpecialFrames, allowing it to be hidden on escape pressed.

**Args**

-   **frame**: frame to be added
-   **frameName**: global name to be associated with the frame
-

## :GetModifierString()

Gets the string value of the modifier combination currently being pressed.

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

## :round(_num, decimals, roundDown_)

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

## :ColorFontString(_str, color_)

Colors the supplied fontstring.

**Args**

-   **str**: string to be colored
-   **color**: see [ChatColors](#chatcolors).

**Returns**

-   the colored fontstring

## :GetSubstring(_str, len_)

Returns an abbreviated string with "..." to indicate the string has been cut off.

**Args**

-   **str**: string to be abbreviated
-   **len**: length of string before abbreviating

## :IncrementString(_str, callback, args_)

Adds an incremental number to the provided string.

**Args**

-   **str**: string to be enumerated
-   **callback**: a function to be called to validate if the string exists
-   **args**: a table containing arguments to be passed to _callback_

**Returns**

-   the enumerated fontstring

**Usage**

```lua
    lib:IncrementString("New", function(str, db)
        -- str is supplied by the library
        -- db is supplied in a table as the third argument of this library call
        -- Return a boolean indicating whether or not we should continue enumerating
        return db[str]
    end, {db})

```

## :StringToTitle(_str_)

Converts the provided string to title case.

**Args**

-   **str**: string to be transformed

**Returns**

-   the transformed fontstring

# Table Manipulation

## :CloneTable(_orig_)

Recursively clones the supplied table.

**Args**

-   **orig**: table to be cloned

**Returns**

-   the cloned table

## :GetTableKey(_tbl, value_)

Finds the key of the supplied table value.

**Args**

-   **tbl**: table to be searched
-   **value**: value to match

**Returns**

-   all matched keys

## :pairs(tbl, _func_)

Iterates through a table based on keys.

**Args**

-   **tbl**: table to be iterated
-   **func**: custom sort function

## :printt(_tbl, cond_)

Prints out table keys/values.

**Args**

-   **tbl**: table to be printed
-   **cond**:
    -   **_1_** - prints key names
    -   **_2_** - prints table values
    -   **_nil_** - prints key/value pairs

**Returns**

-   the formatted integer as a string

## :tcount(_tbl, key, value_)

Counts the number of entries in a table.

**Args**

-   **tbl**: table to be counted
-   **key**: only count table entries with keys that match this parameter
-   **value**: only count table entries with values that match this parameter

**Returns**

-   the count as an integer

## :tpairs(_tbl, callback, duration, key, value, sorting_)

Throttles iterations over a table to one table entry per _duration_ seconds.

**Args**

-   **tbl**: table to be iterated
-   **callback**: function to be called at each iteration
    -   _tbl_ and the current key are passed as arguments to _callback_
-   **duration**: number of seconds between each iteration, as an integer
-   **key**: only iterate table entries with keys that match this paramater
-   **value**: only iterate table entries with values that match this paramater
-   **sorting**: custom sort func

**Usage**

```lua
    lib:tpairs(largeTbl,
        function(tbl, key)
            -- tbl and key are supplied by the library

            local value = tbl[key]
            -- Do something with the table entry
        end,
        0.1, -- each entry will call *callback* after 0.1 seconds
        nil, -- do not filter keys by key
        nil, -- do not filter keys by value
        function(a, b)
            -- Sort table by descending keys
            return a > b
        end
    )
```

## :unpack(_tbl, default_)

Unpacks tables with or without indexes (unlike the default behavior of unpack, which only accepts non-indexed tables), and allows you to specify a default table to return if _tbl_ cannot be unpacked.

**Args**

-   **tbl**: table to be unpacked
-   **default**: table to unpack if _tbl_ is invalid
