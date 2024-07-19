Hey! If you're reading this you're probably looking for a place that a lot of commonly used functions that we all ~~steal~~ borrow of each other. (All in good fun). Note you don't **HAVE** to use these, and if you have some way to improve them, please feel free to add to it!

```lua
    -- needs vnavmesh
    function WalkTo(valuex, valuey, valuez, stopdistance)
        function MeshCheck()
            function Truncate1Dp(num)
                return truncate and ("%.1f"):format(num) or num
            end
            local was_ready = NavIsReady()
            if not NavIsReady() then
                while not NavIsReady() do
                    LogInfo("[Debug]Building navmesh, currently at " .. Truncate1Dp(NavBuildProgress() * 100) .. "%")
                    yield("/wait 1")
                    local was_ready = NavIsReady()
                    if was_ready then
                        LogInfo("[Debug]Navmesh ready!")
                    end
                end
            else
                LogInfo("[Debug]Navmesh ready!")
            end
        end
        MeshCheck()
        PathfindAndMoveTo(valuex, valuey, valuez, false)
        while ((PathIsRunning() or PathfindInProgress()) and GetDistanceToPoint(valuex, valuey, valuez) > stopdistance) do
            yield("/wait 0.3")
        end
        PathStop()
        LogInfo("[WalkTo] Completed")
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
```lua
    -- This function will wait until player is ready can be used in map changes, menu exit waits ex.
    function PlayerTest()
        repeat
            yield("/wait 0.5")
        until IsPlayerAvailable()
    end
```