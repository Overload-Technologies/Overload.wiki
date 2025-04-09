### Description
Lua script profiling using Tracy.

Example usage:
```lua
local Test =
{
}

function Test:OnStart()
end

function Test:OnUpdate(deltaTime)
    tracy.ZoneBegin()

    for i = 1, 1000000 do
        local a = math.random(1, 100)
        local b = math.random(1, 100)
        local c = a + b
    end

    tracy.ZoneEnd()
end

return Test
```

### Variables
_This usertype has no variables_

### Constructors
_This usertype has no constructors_

### Functions
|Name|Input|Output|Description|
|-|-|-|-|
|Raycast|`Vector3`:&nbsp;origin<br>`Vector3`:&nbsp;direction<br>`number`:&nbsp;distance<br>|`RaycastHit`|Casts a ray against all Physical Object in the Scene and returns information on what was hit|

### Operators
_This usertype has no operators_