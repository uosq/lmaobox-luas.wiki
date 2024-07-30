A 'checkbox' is usually used to store either a ``true`` or a ``false``
# How to use
```lua
local theme = alib.theme:new()

local checkbox = alib.checkbox:create(
    name,
    text,
    x,
    y,
    size,
    outline thickness,
    parent,
    if its checked by default,
    theme,
    color when selected,
    color when not selected,
    function that gets called when clicked
)
```
## Example
```lua
local checkbox_theme = alib.theme:new()

local checkbox = alib.checkbox:create(
    'checkboxlol',"lol",
    10,250,20,1,
    window,
    false,
    checkbox_theme,
    alib.rgba(100,255,100),
    alib.rgba(255,0,0),
    function(this)
        print(this.checked)
    end
)
```
## How to render (using the example above)
You can use :render() to render it once like this
```lua
checkbox:render()
```
or use a callback to something like Draw
```lua
callbacks.Register("Draw","something", function()
    checkbox:render()
end)
```
## Properties
``name`` name of the slider

``x`` X coordinate
 
``y`` Y coordinate

``width`` horizontal size

``height`` vertical size

``text`` the text to be displayed on the right of the checkbox

``font`` the font used by the text

``bg_color`` background color of the checkbox

``checked`` if its true or false

``sel_color`` its not used, doesn't work

``text_color`` color of the text

``outline_thickness`` thickness of the outline (border)

``selected_color`` color when it's checked (true)

``unselected_color`` color when it's unchecked (false)

``can_click`` pls dont change this

``parent`` the window above it

``on_click`` function called when clicked