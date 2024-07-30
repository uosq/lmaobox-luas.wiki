The 'slider' is a slider, it has a value and can display text if you want.
# How to use
```lua
local theme = alib.theme:new()

local slider = alib.slider:create(
    name,
    text,
    parent,
    x
    y,
    min,
    current value,
    max,
    width,
    height,
    theme,
    outline thickness
)
```

## Example
```lua
local slider_theme = alib.theme:new()

local slider = alib.slider:create(
    'slider',
    "hello",
    window,
    0, 50, 100,
    200, 100,
    100,20,
    slider_theme,
    0
)
```

## How to render (using the example above)
You can use :render() to render it once like this
```lua
slider:render()
```
or use a callback to something like Draw
```lua
callbacks.Register("Draw","something", function()
    slider:render()
end)
```

## Properties
``name`` name of the slider

``x`` X coordinate
 
``y`` Y coordinate

``width`` horizontal size

``height`` vertical size

``text`` the text to be displayed on the right of the slider

``font`` the font used by the text

``bg_color`` background color of the slider

``sel_color`` despite the name, it's actually used for the color of the slider bar

``text_color`` the color of the text

``outline_thickness`` the thickness of the outline (border)

``outline_color`` the color of the outline (border)

``can_click`` pls dont change this

``parent`` the object above it

``min`` the lowest it can go (for example 0)

``max`` the highest it can go (for example 100)

``value`` the current value (for example 30)
 
``visible`` disables and makes it invisible