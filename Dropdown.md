A 'dropdown' is basically a ``table`` that you can click
# How to use
```lua
local dropdown = alib.dropdown:create(
    name,
    parent,
    x, y, width, height, outline thickness,
    dropdown_theme,
    values_theme,
    values
)
```
## Example
```lua
local dropdown_theme = alib.theme:new()
local values_theme = alib.theme:new()
-- honestly you can use the same theme for both if you want
local dropdown = alib.dropdown:create(
    'ddrop',
    window,
    40, 250, 100, 20,
    0,
    dropdown_theme,
    values_theme,
    {"hi mom","hi dad"}
)
```

## How to render (using the example above)
You can use :render() to render it once like this
```lua
dropdown:render()
```
or use a callback to something like Draw
```lua
callbacks.Register("Draw","something", function()
    dropdown:render()
end)
```
## Properties
``name`` the name of it

``x`` the X coordinate

``y`` the Y coordinate

``height`` the vertical size

``width`` the horizontal size

``font`` the font used by the text

``bg_color`` the color of the background

``sel_color`` the color of the background when the cursor is hovering it

``text_color`` is the color of the text

``outline_color`` the color of the outline (border)

``outline_thickness`` the thickness of the outline (border)

``can_click`` pls dont change this :(

``values`` a table that contains the contents of the dropdown when clicked

``parent`` the window above it

``values_bg_color`` the color of the background of the values when clicked

``values_sel_color`` the color of the backgrund of the values when the cursor is hovering it

``showing_values`` self explaining

``last_clicked_tick`` pls dont change this, i don't know how to make private and public fields on lua lol

``selected_value`` the value that is currently selected (default: "")

``visible`` can be used to make it invisible and disabled