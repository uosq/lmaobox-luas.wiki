A 'button' is a button. You click it and something happens, there's not much to explain about it.

# How to use
```lua
local theme = alib.theme:new()

local button = alib.button:create(
    'button name', 'text',
    x, y, width, height,
    theme,
    outline thickness,
    some_window,
    function()
        -- code goes here
    end
)
```

## Example
```lua
local theme = alib.theme:new()
local button = alib.button:create(
    'button',
    'text',
    10,50,100,40,
    theme,
    1,
    window,
    function(this)
        print("Hello, world!")
    end
)
```