# RE Engine
## Grabbing components from a game object
```
-- Find a component contained in a game object by its type name
local function get_component(game_object, type_name)
    local t = sdk.typeof(type_name)

    if t == nil then 
        return nil
    end

    return game_object:call("getComponent(System.Type)", t)
end

-- Get all components of a game object as a table
local function get_components(game_object)
    local transform = game_object:call("get_Transform")

    if not transform then
        return {}
    end

    return game_object:call("get_Components"):get_elements()
end
```

## Dumping fields of an REManagedObject (very verbose)
```
local system_type = sdk.find_type_definition("System.RuntimeType")

local function dump_fields(object)
    log.info("Dumping fields...")

    local object_type = object:call("GetType")
    local binding_flags = 32 | 16 | 4 | 8

    local fields = sdk.call_native_func(object_type, system_type, "GetFields(System.Reflection.BindingFlags)", binding_flags)

    if fields then
        fields = fields:get_elements()

        for i, field in ipairs(fields) do
            log.info("Field: " .. field:call("ToString"))
        end
    end
end
```

# Monster Hunter Rise
## Getting the local player
```
local function get_localplayer()
    local playman = sdk.get_managed_singleton("snow.player.PlayerManager")

    if not playman then
        return nil
    end

    return playman:call("getPlayer", 0)
end
```

# Devil May Cry 5
## Getting the local player
```
local function get_localplayer()
    local playman = sdk.get_managed_singleton(sdk.game_namespace("PlayerManager"))

    if not playman then
        return nil
    end

    return playman:call("get_manualPlayer")
end
```

# Resident Evil 2/3
## Getting the local player
```
local function get_localplayer()
    local playman = sdk.get_managed_singleton(sdk.game_namespace("PlayerManager"))

    if not playman then
        return nil
    end

    return playman:call("get_CurrentPlayer")
end
```

# Resident Evil 8
## Getting the local player
```
local function get_localplayer()
    if not propsman then
        propsman = sdk.get_managed_singleton(sdk.game_namespace("PropsManager"))
    end

    return propsman:call("get_Player")
end
```