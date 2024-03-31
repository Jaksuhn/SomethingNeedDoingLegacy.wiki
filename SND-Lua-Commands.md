# What is this page?

Have you ever wondered how this command works? Ever just need some documentation on all the custom lua functions we have in our SND [Expanded Edition]
Well... this is a general attempt to try and get it all in one place, that way maybe... making scripts is a lot more user friendly. 

Right now, it's all under one section. But slowly we'll get it transferred over to it's own thing so if more detail is needed on them, it's accessable

## Action Commands

```lua
-- Leaves the duty that you are currently in, doesn't open any menus, just insta-leaves 
-- (as long as you're not in combat)
LeaveDuty()
```
  
```lua
-- Teleports you to the Aetherite of your Grand Company 
TeleportToGCTown() 
```  

```lua
-- Checks to see how much time as passed while casting that action.
-- actionID can be found w/ simple tweaks plugin, enable 
  -- "Show ID -> Show Resolved Action ID", and hover over an action to get said ID
GetRecastTimeElapsed(UInt32 actionId)
GetRealRecastTimeElapsed(UInt32 actionId)
-- Example: GetRecastTimeElapsed(7514) -- if casting vercure, will track the current recast time
``` 

```lua
-- Gets cast time of the spell you are currently casting
-- actionID can be found w/ simple tweaks plugin
  -- enable "Show ID -> Show Resolved Action ID", and hover over an action to get said ID
GetRecastTime(UInt32 actionId)   
GetRealRecastTime(UInt32 actionId) 
-- Example: GetRealRecastTime(7514) -- if casting vercure, will track the cast time of vercure
```   

```lua
-- Checks to see how much time is left before you can cast another action/spell  
GetSpellCooldown(UInt32 actionId)  
GetRealSpellCooldown(UInt32 actionId)  
```

```lua
-- Info here!  
GetSpellCooldownInt(UInt32 actionId)  
-- Example: GetSpellCooldownInt(24298) -- Kerachole [SGE AOE Mit]  
-- Example: yield("/e Spell CD: "..GetSpellCooldownInt(24298)) 
  -- Echos back how much time is left on Kerachole [SGE AOE Mit]  
```

```lua
-- Info here!  
GetActionStackCount(Int32 maxStacks, UInt32 actionId)  
```

```lua
-- Info here!  
ExecuteAction(UInt32 actionId)  
```

```lua
-- Info here!
ExecuteGeneralAction(UInt32 actionId)  
```

## Addon Commands  

```lua
-- Open the duty roulette associated w/ the number.   
-- All values/numbers casn be found under the help section of SND in: Game Data -> Duty Roulette   
OpenRouletteDuty(Byte contentRouletteID)  
-- Example: OpenRouletteDuty(6) -- Opens the duty finder directly to trial roulette  
```

```lua
-- Info here!  
OpenRegularDuty(UInt32 cfcID)  
```

```lua
-- Info here!  
SetDFLanguageJ(Boolean state)  
```

```lua
-- Info here!  
SetDFLanguageE(Boolean state)  
```

```lua
-- Info here!  
SetDFLanguageD(Boolean state)  
```

```lua
-- Info here!  
SetDFLanguageF(Boolean state)  
```

```lua
-- Info here!  
SetDFJoinInProgress(Boolean state)  
```

```lua
-- Info here!  
SetDFUnrestricted(Boolean state)  
```

```lua
-- Info here!  
SetDFLevelSync(Boolean state)  
```

```lua
-- Info here!  
SetDFMinILvl(Boolean state)  
```

```lua
-- Info here!  
SetDFSilenceEcho(Boolean state)  
```

```lua
-- Info here!  
SetDFExplorerMode(Boolean state)  
```

```lua
-- Info here!  
SetDFLimitedLeveling(Boolean state)  
```

```lua
-- Info here!  
Int32 GetDiademAetherGaugeBarCount()  
```

```lua
-- Check if a game UI window is "visible". Becomes true as soon as the addon begins loading, before it's actually on screen and usable.  
Boolean IsAddonVisible(String addonName)  
```

```lua
-- Check if an element node is visible in game UI windows. Does not support nested nodes (it was supposed to, but it didn't work).  
Boolean IsNodeVisible(String addonName, Int32 node, Int32 child1 = -1, Int32 child2 = -1)  
```

```lua
-- Similar to IsAddonVisible, but waits for the addon to finish loading. Slower, but better to use if you're reading text nodes, as the text nodes are not populated immediately.  
Boolean IsAddonReady(String addonName)  
```

```lua
-- Info here!  
String GetToastNodeText(Int32 index, Int32[] nodeNumbers)  
```

[GetNodeText Guide](https://github.com/Jaksuhn/SomethingNeedDoing/wiki/How-to-read-UI-Nodes)  
[Getting text off a single node](https://github.com/Jaksuhn/SomethingNeedDoing/wiki/How-to-read-UI-Nodes#getting-the-text-off-a-single-node)  
[Getting text off of a nested node](https://github.com/Jaksuhn/SomethingNeedDoing/wiki/How-to-read-UI-Nodes#nested-node-text)  
```lua
-- Used for reading text from game UI windows. Addon name needs to be in "quotes". Supports nested text nodes. Use the Node List in addon inspector, and the index you want is in [1] square brackets at the start of the line.  
String GetNodeText(Int32 index, Int32[] nodeNumbers)  
```

```lua
-- Info here!  
String GetSelectStringText(Int32 index)  
```

```lua
-- Info here!  
String GetSelectIconStringText(Int32 index)  
```

```lua
-- Info here!  
Int32 GetNodeListCount(String addonName)  
```

## Character State Commands

```lua
-- Info here!
Boolean IsPlayerAvailable()
```

```lua
-- Info here!
Boolean HasStatus(String statusName)
```

```lua
-- Info here!
Boolean HasStatusId(UInt32[] statusIDs)
```

```lua
-- Info here!
UInt32 GetStatusStackCount(UInt32 statusID)
```

```lua
-- Info text here when I get the second
Single GetStatusTimeRemaining(UInt32 statusID)
```

```lua
-- Info here!
UInt32 GetStatusSourceID(UInt32 statusID)
```

```lua
-- Info here!
Boolean GetCharacterCondition(Int32 flagID, Boolean hasCondition = True)
```

```lua
-- Info here!
String GetCharacterName(Boolean includeWorld = False)
```

```lua
-- Info here!
Boolean IsInZone(Int32 zoneID)
```

```lua
-- Info here!
Boolean IsLocalPlayerNull()
```

```lua
-- Info here!
Boolean IsPlayerDead()
```

```lua
-- Info here!
Boolean IsPlayerCasting()
```

```lua
-- Info here!
Boolean IsMoving()
```

```lua
-- Info here!
Boolean IsPlayerOccupied()
```

```lua
-- Info here!
UInt32 GetGil()
```

```lua
-- Info here!
UInt32 GetClassJobId()
```

```lua
-- Info here!
Single GetPlayerRawXPos(String character = )
```

```lua
-- Info here!
Single GetPlayerRawYPos(String character = )
```

```lua
-- Info here!
Single GetPlayerRawZPos(String character = )
```

```lua
-- Info here!
Int32 GetLevel(Int32 expArrayIndex = =1)
-- Example: CurrentLevel = GetLevel()
-- yield("/e Current Level = "..CurrentLevel)
-- spits back your current level in echo chat
```

```lua
-- Info here!
Byte GetPlayerGC()
```

```lua
-- Info here!
Int32 GetFCRank()
```

```lua
-- Info here!
String GetFCGrandCompany()
```

```lua
-- Info here!
Int32 GetFCOnlineMembers()
```

```lua
-- Info here!
Int32 GetFCTotalMembers()
```

```lua
-- Info here!
Void RequestAchievementProgress(UInt32 id)
```

```lua
-- Info here!
UInt32 GetRequestedAchievementProgress()
```

```lua
-- Info here!
UInt32 GetCurrentBait()
```

```lua
-- Info here!
Uint16 GetLimitBreakCurrentValue()
```

```lua
-- Info here!
UInt32 GetLimitBreakBarValue()
```

```lua
-- Info here!
Byte GetLimitBreakBarCount()
```

```lua
-- Info here!
UInt32 GetPenaltyTimeRemainingInMinutes()
```

```lua
-- Info here!
Byte GetMaelstromGCRank()
```

```lua
-- Info here!
Byte GetFlamesGCRank()
```

```lua
-- Info here!
Byte GetAddersGCRank()
```

```lua
-- Info here!
Void SetMaelstromGCRank(Byte rank)
```

```lua
-- Info here!
Void SetFlamesGCRank(Byte rank)
```

```lua
-- Info here!
Void SetAddersGCRank(Byte rank)
```


## Crafting Commands

```lua
-- Info here!
Boolean IsCrafting()
```

```lua
-- Info here!
Boolean IsNotCrafting()
```

```lua
-- Info here!
Boolean IsCollectable()
```

```lua
-- Info here!
String GetCondition(Boolean lower = True)
```

```lua
-- Info here!
Int32 GetProgress()
```

```lua
-- Info here!
Int32 GetMaxProgress()
```

```lua
-- Info here!
Boolean HasMaxProgress()
```

```lua
-- Info here!
Int32 GetQuality()
```

```lua
-- Info here!
Int32 GetMaxQuality()
```

```lua
-- Info here!
Boolean HasMaxQuality()
```

```lua
-- Info here!
Int32 GetDurability()
```

```lua
-- Info here!
Int32 GetMaxDurability()
```

```lua
-- Info here!
Int32 GetCp()
```

```lua
-- Info here!
Int32 GetMaxCp()
```

```lua
-- Info here!
Int32 GetGp()
```

```lua
-- Info here!
Int32 GetMaxGP()
```

```lua
-- Info here!
Int32 GetStep()
```

```lua
-- Info here!
Int32 GetStep()
```

```lua
-- Info here!
Int32 GetPercentHQ()
```

```lua
-- Info here!
Boolean NeedsRepair(Single below = 0)
```

```lua
-- Info here!
Boolean CanExtractMateria(Single within = 100)
```

```lua
-- Info here!
Boolean HasStats(UInt32 craftsmanship, UInt32 control, UInt32 cp)
```

```lua
-- Info here!
UInt32 GetProgressIncrease(UInt32 actionID)
```

```lua
-- Info here!
UInt32 GetQualityIncrease(UInt32 actionID)
```

## Entity State Commands

```lua
-- Info here!
Single GetDistanceToPoint(Single x, Single y, Single z)
```

```lua
-- Info here!
Single GetTargetName()
```

```lua
-- Info here!
Single GetTargetRawXPos()
```

```lua
-- Info here!
Single GetTargetRawYPos()
```

```lua
-- Info here!
Single GetTargetRawZPos()
```

```lua
-- Info here!
Boolean IsTargetCasting()
```

```lua
-- Info here!
UInt32 GetTargetActionID()
```

```lua
-- Info here!
UInt32 GetTargetUsedActionID()
```

```lua
-- Info here!
Single GetTargetHP()
```

```lua
-- Info here!
Single GetTargetMaxHP()
```

```lua
-- Info here!
Single GetTargetHPP()
```

```lua
-- Info here!
Single GetTargetRotation()
```

```lua
-- Info here!
Nullable`1 GetTargetObjectKind()
```

```lua
-- Info here!
Nullable`1 GetTargetSubKind()
```

```lua
-- Info here!
Void TargetClosestEnemy(Single distance = 0)
```

```lua
-- Info here!
Void ClearTarget()
```

```lua
-- Info here!
Single GetDistanceToTarget()
```

```lua
-- Info here!
String GetFocusTargetName()
```

```lua
-- Info here!
Single GetFocusTargetRawXPos()
```

```lua
-- Info here!
Single GetFocusTargetRawYPos()
```

```lua
-- Info here!
Single GetFocusTargetRawZPos()
```

```lua
-- Info here!
Boolean IsFocusTargetCasting()
```

```lua
-- Info here!
UInt32 GetFocusTargetActionID()
```

```lua
-- Info here!
UInt32 GetFocusTargetUsedActionID()
```

```lua
-- Info here!
UInt32 GetFocusTargetHP()
```

```lua
-- Info here!
UInt32 GetFocusTargetMaxHP() 
```

```lua
-- Info here!
UInt32 GetFocusTargetHPP()
```

```lua
-- Info here!
UInt32 GetFocusTargetRotation()
```

```lua
-- Info here!
Void ClearFocusTarget()
```

```lua
-- Info here!
Single GetDistanceToFocusTarget()
```

```lua
-- Info here!
Single GetObjectRawXPos(String name)
```

```lua
-- Info here!
Single GetObjectRawYPos(String name)
```

```lua
-- Info here!
Single GetObjectRawZPos(String name)
```

```lua
-- Info here!
Boolean IsObjectCasting(String name)
```

```lua
-- Info here!
UInt32 GetObjectActionID(String name)
```

```lua
-- Info here!
UInt32 GetObjectUsedActionID(String name)
```

```lua
-- Info here!
UInt32 GetObjectHP(String name)
```

```lua
-- Info here!
UInt32GetObjectMaxHP(String name)
```

```lua
-- Info here!
UInt32 GetObjectHPP(String name)
```

```lua
-- Info here!
UInt32 GetObjectRotation(String name)
```

## Inventory Commands

```lua
-- Info here!
Int32 GetItemCount(Int32 itemID, Boolean includeHQ = True)
```

```lua
-- Info here!
Int32 GetInventoryFreeSlotCount()
```

## IPC Commands

```lua
-- Info here!
Nullable`1 PandoraGetFeatureEnabled(String feature)
```

```lua
-- Info here!
Nullable`1 PandoraGetFeatureConfigEnabled(String feature, String config)
```

```lua
-- Info here!
Void PandoraSetFeatureState(String feature, String config)
```

```lua
-- Info here!
Void PandoraSetFeatureConfigState(String feature, String config, Boolean State)
```

```lua
-- Info here!
Void PandoraPauseFeature(String feature, Int32 ms)
```

```lua
-- Info here!
Void SetAutoHookState(Boolean State)
```

```lua
-- Info here!
Void SetAutoHookGigState(Boolean state)
```

```lua
-- Info here!
Void SetAutoHookGigSize(Int32 size)
```

```lua
-- Info here!
Void SetAutoHookGigSpeed(Int32 speed)
```

```lua
-- Info here!
Void SetAutoHookPreset(Spring preset)
```

```lua
-- Info here!
Void UseAutoHookAnonymousPreset(String preset)
```

```lua
-- Info text here when I get the second
Void DeletedSelectedAutoHookPreset()
```

```lua
-- Info text here when I get the second
Void DeleteAllAutoHookAnonymousPresets()
```

```lua
-- Info text here when I get the second
Boolean DeliverooIsTurnInRunning()
```

```lua
-- Info text here when I get the second
Boolean IsVislandRouteRunning()
```

```lua
-- Info text here when I get the second
Boolean NavIsReady()
```

```lua
-- Info text here when I get the second
Single NavBuildProgress()
```

```lua
-- Info text here when I get the second
Void NavReload()
```

```lua
-- Info text here when I get the second
Void NavRebuild()
```

```lua
-- Info text here when I get the second
Void NavPathfind(Single x, Single y, Single z, Boolean fly)
```

```lua
-- Info text here when I get the second
Boolean NavIsAutoLoad()
```

```lua
-- Info text here when I get the second
Void NavSetAutoLoad(Boolean state)
```

```lua
-- Info text here when I get the second
Nullable`1 QueryMeshNearestPointX(Single x, Single y, Single z, Single halfExtentXZ, Single halfExtentY)
```

```lua
-- Info text here when I get the second
Nullable`1 QueryMeshNearestPointY(Single x, Single y, Single z, Single halfExtentXZ, Single halfExtentY)
```

```lua
-- Info text here when I get the second
Nullable`1 QueryMeshNearestPointZ(Single x, Single y, Single z, Single halfExtentXZ, Single halfExtentY)
```

```lua
-- Info text here when I get the second
Nullable`1 QueryMeshPointOnFloorX(Single x, Single y, Single z, Single halfExtentXZ)
```

```lua
-- Info text here when I get the second
Nullable`1 QueryMeshPointOnFloorY(Single x, Single y, Single z, Single halfExtentXZ)
```

```lua
-- Info text here when I get the second
Nullable`1 QueryMeshPointOnFloorZ(Single x, Single y, Single z, Single halfExtentXZ)
```

```lua
-- Info text here when I get the second
Void PathMoveTo(Single x,Single y, Single z, Boolean Fly)
```

```lua
-- Info text here when I get the second
Void PathStop()
```

```lua
-- Info text here when I get the second
Boolean PathIsRunning()
```

```lua
-- Info text here when I get the second
Int32 PathNumWaypoints()
```

```lua
-- Info text here when I get the second
Boolean PathGetMovementAllowed(Boolean state)
```

```lua
-- Info text here when I get the second
Void PathSetMovementAllowed(Boolean state)
```

```lua
-- Info text here when I get the second
Boolean PathGetAlignCamera()
```

```lua
-- Info text here when I get the second
Void PathSetAlignCamera()
```

```lua
-- Info text here when I get the second
Single PathGetTolerance()
```

```lua
-- Info text here when I get the second
Void PathSetTolerance(Single t)
```

```lua
-- Info text here when I get the second
Void PathfindAndMoveTo(Single x, Single y, Single z, Boolean fly)
```

```lua
-- Info text here when I get the second
Boolean PathfindInProgress()
```

```lua
-- Info text here when I get the second
Void ARSetSuppressed(Boolean state)
```

```lua
-- Info text here when I get the second
List`1 ARGetRegisteredCharacters()
```

```lua
-- Info text here when I get the second
List`1 ARGetRegisteredEnabledCharacters()
```

```lua
-- Info text here when I get the second
List`1 ARGetRegisteredRetainers()
```

```lua
-- Info text here when I get the second
List`1 ARGetRegisteredEnabledRetainers()
```

```lua
-- Info text here when I get the second
Boolean ARAnyWaitingToBeProcessed(Boolean allCharacters = False)
```

```lua
-- Info text here when I get the second
Boolean ARRetainersWaitingToBeProcessed(Boolean allCharacters = False)
```

```lua
-- Info text here when I get the second
Boolean ARSubsWaitingToBeProcessed(Boolean allCharacters = False)
```

```lua
-- Info text here when I get the second
Void PauseYesAlready()
```

```lua
-- Info text here when I get the second
Void RestoreYesAlready()
```


## Quest Commands

```lua
-- Info text here when I get the second
Boolean IsQuestAccepted(Uint16 id)
```

```lua
-- Info text here when I get the second
Boolean IsQuestCompleted(Uint16 id)
```

```lua
-- Info text here when I get the second
Byte GetQuestSequence(Uint16 id)
```

```lua
-- Info text here when I get the second
Nullable`1 GetQuestIDByName(String name)
```


## System Commands

```lua
-- Info text here when I get the second
String GetClipboard()
```

```lua
-- Info text here when I get the second
Void SetClipboard(String text) 
```

```lua
-- ... Pretty self explanitory. Crashes the game for you (WHY... idk)
Void CrashTheGame()
```

```lua
-- Info Text Here
Void LogInfo(String text)
```

```lua
-- Info Text Here
Void LogDebug(String text)
```

```lua
-- Info Text Here
Void LogVerbose(String text)
```


## World State Commands

```lua
-- Info text here when I get the second
Int32 GetZoneID()
```

```lua
-- Info text here when I get the second
Single GetFlagXCoord()
```

```lua
-- Info text here when I get the second
Single GetFlagYCoord()
```

```lua
-- Info text here when I get the second
Single GetFlagZone()
```

```lua
-- Info text here when I get the second
Byte GetActiveWeatherID()
```

```lua
-- Info text here when I get the second
Int64 GetCurrentEorzeaTimestamp()
```

```lua
-- Info text here when I get the second
Int32 GetCurrentEorzeaSecond()
```

```lua
-- Info text here when I get the second
Int32 GetCurrentEorzeaMinute()
```

```lua
-- Info text here when I get the second
Int32 GetCurrentEorzeaHour()
```

```lua
-- Info text here when I get the second
List`1 GetActiveFates()
```

```lua
-- Info text here when I get the second
Uint16 GetNearestFate()
```

```lua
-- Info text here when I get the second
Boolean IsInFate()
```

```lua
-- Info text here when I get the second
Single GetFateDuration(Uint16 fateID)
```

```lua
-- Info text here when I get the second
Single GetFateHangInCount(Uint16 fateID)
```

```lua
-- Info text here when I get the second
Single GetFateLocationX(Uint16 fateID)
```

```lua
-- Info text here when I get the second
Single GetFateLocationY(Uint16 fateID)
```

```lua
-- Info text here when I get the second
Single GetFateLocationZ(Uint16 fateID)
```

```lua
-- Info text here when I get the second
Single GetContentTimeLeft()
```

```lua
-- Info text here when I get the second
UInt32 GetCurrentOceanFishingRoute()
```

```lua
-- Info text here when I get the second
Byte GetCurrentOceanFishingTimeofDay()
```

```lua
-- Info text here when I get the second
Int32 GetCurrentOceanFishingStatus()
```

```lua
-- Info text here when I get the second
Byte GetCurrentOceanFishingZone()
```

```lua
-- Info text here when I get the second
Single GetCurrentOceanFishingZoneTimeLeft()
```

```lua
-- Info text here when I get the second
UInt32 GetCurrentOceanFishingTimeOffset()
```

```lua
-- Info text here when I get the second
UInt32 GetCurrentOceanFishingWeatherID()
```

```lua
-- Info text here when I get the second
Boolean OceanFishingIsSpectralActive()
```

```lua
-- Info text here when I get the second
UInt32 GetCurrentOceanFishingMission1Type()
```

```lua
-- Info text here when I get the second
UInt32 GetCurrentOceanFishingMission2Type()
```

```lua
-- Info text here when I get the second
UInt32 GetCurrentOceanFishingMission3Type()
```

```lua
-- Info text here when I get the second
Byte GetCurrentOceanFishingMission1Goal() 
```

```lua
-- Info text here when I get the second
Byte GetCurrentOceanFishingMission2Goal()
```

```lua
-- Info text here when I get the second
Byte GetCurrentOceanFishingMission3Goal()
```

```lua
-- Info text here when I get the second
String GetCurrentOceanFishingMission1Name()
```

```lua
-- Info text here when I get the second
String GetCurrentOceanFishingMission2Name()
```

```lua
-- Info text here when I get the second
String GetCurrentOceanFishingMission3Name()
```

```lua
-- Info text here when I get the second
UInt32 GetCurrentOceanFishingMission1Progress()
```

```lua
-- Info text here when I get the second
UInt32 GetCurrentOceanFishingMission2Progress()
```

```lua
-- Info text here when I get the second
UInt32 GetCurrentOceanFishingMission3Progress()
```

```lua
-- Info text here when I get the second
UInt32 GetCurrentOceanFishingPoints()
```

```lua
-- Info text here when I get the second
UInt32 GetCurrentOceanFishingScore()
```

```lua
-- Info text here when I get the second
UInt32 GetCurrentOceanFishingTotalScore()
```

```lua
-- Info text here when I get the second
Single GetAccursedHoardRawX()
```

```lua
-- Info text here when I get the second
Single GetAccursedHoardRawY()
```

```lua
-- Info text here when I get the second
Single GetAccursedHoardRawZ()
```

```lua
-- Info text here when I get the second
List`1 GetNearbyObjectNames(Single distance = 0, Byte objectKind = 0)
```
