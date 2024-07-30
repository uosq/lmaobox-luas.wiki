A 'button' is a button. You click it and something happens, there's not much to explain about it.

# How to use
```lua
local theme = alib.theme:new()

local button = alib.button:create(
    'button name',
    'text',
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

## How to render (using example above)
You can render it once with ``:render()`` like this
```lua
button:render()
```
or inside a callback
```lua
callbacks.Register("Draw","something",function()
    button:render()
end)
```

## Properties
``name`` is the name of the button

``x`` is the X coordinate

``y`` is the Y coordinate

``width``  is the horizontal size

``height`` is the vertical size

``bg_color`` is the background color

``sel_color`` is the color when your mouse hovers above it

``outline_thickness`` is the thickness of the outline (border)

``outline_color`` is the color of the outline (border)

``can_click`` pls dont change this, makes the dropdown work correctly

``text`` is the text displayed on the center of the button

``font`` the font used by the text

``parent`` the window that it belongs to (most of the time)

``text_color`` the color of the text

``on_click`` a function that is called when the button is clicked with ``:clicked()`` or ``on_click() ``

``last_clicked_tick`` pls dont have this unless you know what you're doing

``visible`` if its visible (disables the button too)