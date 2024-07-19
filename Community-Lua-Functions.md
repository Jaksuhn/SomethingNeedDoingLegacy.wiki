Hey! If you're reading this you're probably looking for a place that a lot of commonly used functions that we all ~~steal~~ borrow of each other. (All in good fun). Note you don't **HAVE** to use these, and if you have some way to improve them, please feel free to add to it!

```lua
    -- needs vnavmesh
    function WalkTo(x, y, z)
        PathfindAndMoveTo(x, y, z, false)
        while (PathIsRunning() or PathfindInProgress()) do
            yield("/wait 0.5")
        end
        LogInfo("WalkTo -> Completed")
    end
```
```lua
--[[
All the settings you can edit with SetSNDProperty()

CraftLoopFromRecipeNote -- bool
CraftLoopMaxWait -- int
CraftLoopEcho -- bool
MaxTimeoutRetries -- int
NoisyErrors -- bool
BeepFrequency -- int
BeepDuration -- int
BeepCount -- int
UseSNDTargeting -- bool
UseItemStructsVersion -- bool
StopMacroIfActionTimeout -- bool
StopMacroIfItemNotFound -- bool
StopMacroIfCantUseItem -- bool
StopMacroIfTargetNotFound -- bool
StopMacroIfAddonNotFound -- bool
StopMacroIfAddonNotVisible -- bool

--]]

--Example usage:
setSNDPropertyIfNotSet("UseItemStructsVersion")
setSNDPropertyIfNotSet("UseSNDTargeting")
unsetSNDPropertyIfSet("StopMacroIfTargetNotFound")
unsetSNDPropertyIfSet("StopMacroIfCantUseItem")
unsetSNDPropertyIfSet("StopMacroIfItemNotFound")
unsetSNDPropertyIfSet("StopMacroIfAddonNotFound")

    function setSNDPropertyIfNotSet(propertyName)
        if GetSNDProperty(propertyName) == false then
            SetSNDProperty(propertyName, "true")
            LogInfo("[SetSNDPropertys] " .. propertyName .. " set to True")
        end
    end

    function unsetSNDPropertyIfSet(propertyName)
        if GetSNDProperty(propertyName) then
            SetSNDProperty(propertyName, "false")
            LogInfo("[SetSNDPropertys] " .. propertyName .. " set to False")
        end
    end
```