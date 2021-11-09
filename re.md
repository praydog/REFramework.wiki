Contains some utility functions and callback creators.

# Methods
## `re.msg(text)`
Creates a MessageBox with `text`. Note that this will pause game execution until the user presses OK.

# Callback Creators
All creators have a pre and post function. Pre meaning the callback gets triggered before the original method is called, and post being after it's called.
## `re.on_pre_application_entry(name, function)`
## `re.on_application_entry(name, function)`
Triggers `function` when the application/module entry associated with  `name` is being executed.

This is very powerful, and can be used to run code at many important points in the engine's logic loop.
## `re.on_pre_update_transform(transform, function)`
## `re.on_update_transform(transform, function)`
Triggers `function` when the `RETransform` passed is being updated.

## `re.on_pre_gui_draw_element(function)`
## `re.on_gui_draw_element(function)`
Function prototype: `function on_*_draw_element(element, context)`

Requires that a `bool` is returned in `on_pre_gui_draw_element`. When `false` is returned, the GUI element is not drawn.

`element` is an `REComponent*`.

Example:
```
re.on_pre_gui_draw_element(function(element, context)
    local game_object = element:call("get_GameObject")
    if game_object == nil then return true end

    local name = game_object:call("get_Name")

    log.info("drawing element: " .. name)

    -- Stops the crosshair from being drawn in most RE Engine games.
    if name == "GUIReticle" or name == "GUI_Reticle" then
        return false
    end

    return true
))
```