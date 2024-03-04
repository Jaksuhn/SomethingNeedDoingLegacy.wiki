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
-- Info here!  
Boolean IsAddonVisible(String addonName)  
```

```lua
-- Info here!  
Boolean IsNodeVisible(String addonName, Int32 node, Int32 child1 = -1, Int32 child2 = -1)  
```

```lua
-- Info here!  
Boolean IsAddonReady(String addonName)  
```

```lua
-- Info here!  
String GetToastNodeText(Int32 index, Int32[] nodeNumbers)  
```

```lua
-- Info here!  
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
Boolean HasStatusID(UInt32[] statusIDs)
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

-- EDITORS NOTE:
-- Skipping this for now... just cause artisan exist
-- Will come back to later, but also just use artisan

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
-- Info here!
UInt32 GetTargetUsedActionID()

-- Info here!
Single GetTargetHP()

-- Info here!
Single GetTargetMaxHP()

-- Info here!
Single GetTargetHPP()

-- Info here!
Single GetTargetRotation()

-- Info here!
Nullable`1 GetTargetObjectKind()

-- Info here!
Nullable`1 GetTargetSubKind()

-- Info here!
Void TargetClosestEnemy(Single distance = 0)

-- Info here!
Void ClearTarget()

-- Info here!
Single GetDistanceToTarget()

-- Info here!
String GetFocusTargetName()

-- Info here!
Single GetFocusTargetRawXPos()

-- Info here!
Single GetFocusTargetRawYPos()

-- Info here!
Single GetFocusTargetRawZPos()

-- Info here!
Boolean IsFocusTargetCasting()

-- Info here!
UInt32 GetFocusTargetActionID()

-- Info here!
UInt32 GetFocusTargetUsedActionID()

-- Info here!
UInt32 GetFocusTargetHP()

-- Info here!
UInt32 GetFocusTargetMaxHP() 

-- Info here!
UInt32 GetFocusTargetHPP()

-- Info here!
UInt32 GetFocusTargetRotation()

-- Info here!
Void ClearFocusTarget()

-- Info here!
Single GetDistanceToFocusTarget()

-- Info here!
Single GetObjectRawXPos(String name)

-- Info here!
Single GetObjectRawYPos(String name)

-- Info here!
Single GetObjectRawZPos(String name)

-- Info here!
Boolean IsObjectCasting(String name)

-- Info here!
UInt32 GetObjectActionID(String name)

-- Info here!
UInt32 GetObjectUsedActionID(String name)

-- Info here!
UInt32 GetObjectHP(String name)

-- Info here!
UInt32 GetObjectMaxHP(String name)

-- Info here!
UInt32 GetObjectHPP(String name)

-- Info here!
UInt32 GetObjectRotation(String name)

## Inventory Commands

-- Info here!
Int32 GetItemCount(Int32 itemID, Boolean includeHQ = True)

-- Info here!
Int32 GetInventoryFreeSlotCount()

## IPC Commands

-- Info here!
Nullable`1 PandoraGetFeatureEnabled(String feature)

-- Info here!
Nullable`1 PandoraGetFeatureConfigEnabled(String feature, String config)

-- Info here!
Void PandoraSetFeatureState(String feature, String config)

-- Info here!
Void PandoraSetFeatureConfigState(String feature, String config, Boolean State)

-- Info here!
Void PandoraPauseFeature(String feature, Int32 ms)

-- Info here!
Void SetAutoHookState(Boolean State)

-- Info here!
Void SetAutoHookGigState(Boolean state)

-- Info here!
Void SetAutoHookGigSize(Int32 size)

-- Info here!
Void SetAutoHookGigSpeed(Int32 speed)

-- Info here!
Void SetAutoHookPreset(Spring preset)

-- Info here!
Void UseAutoHookAnonymousPreset(String preset)

-- Info text here when I get the second
Void DeletedSelectedAutoHookPreset()

-- Info text here when I get the second
Void DeleteAllAutoHookAnonymousPresets()

-- Info text here when I get the second
Boolean DeliverooIsTurnInRunning()

-- Info text here when I get the second
Boolean IsVislandRouteRunning()

-- Info text here when I get the second
Boolean NavIsReady()

-- Info text here when I get the second
Single NavBuildProgress()

-- Info text here when I get the second
Void NavReload()

-- Info text here when I get the second
Void NavRebuild()

-- Info text here when I get the second
Void NavPathfind(Single x, Single y, Single z, Boolean fly)

-- Info text here when I get the second
Boolean NavIsAutoLoad()

-- Info text here when I get the second
Void NavSetAutoLoad(Boolean state)

-- Info text here when I get the second
Nullable`1 QueryMeshNearestPointX(Single x, Single y, Single z, Single halfExtentXZ, Single halfExtentY)

-- Info text here when I get the second
Nullable`1 QueryMeshNearestPointY(Single x, Single y, Single z, Single halfExtentXZ, Single halfExtentY)

-- Info text here when I get the second
Nullable`1 QueryMeshNearestPointZ(Single x, Single y, Single z, Single halfExtentXZ, Single halfExtentY)

-- Info text here when I get the second
Nullable`1 QueryMeshPointOnFloorX(Single x, Single y, Single z, Single halfExtentXZ)

-- Info text here when I get the second
Nullable`1 QueryMeshPointOnFloorY(Single x, Single y, Single z, Single halfExtentXZ)

-- Info text here when I get the second
Nullable`1 QueryMeshPointOnFloorZ(Single x, Single y, Single z, Single halfExtentXZ)

-- Info text here when I get the second
Void PathMoveTo(Single x,Single y, Single z, Boolean Fly)

-- Info text here when I get the second
Void PathStop()

-- Info text here when I get the second
Boolean PathIsRunning()

-- Info text here when I get the second
Int32 PathNumWaypoints()

-- Info text here when I get the second
Boolean PathGetMovementAllowed(Boolean state)

-- Info text here when I get the second
Void PathSetMovementAllowed(Boolean state)

-- Info text here when I get the second
Boolean PathGetAlignCamera()

-- Info text here when I get the second
Void PathSetAlignCamera()

-- Info text here when I get the second
Single PathGetTolerance()

-- Info text here when I get the second
Void PathSetTolerance(Single t)

-- Info text here when I get the second
Void PathfindAndMoveTo(Single x, Single y, Single z, Boolean fly)

-- Info text here when I get the second
Boolean PathfindInProgress()

-- Info text here when I get the second
Void ARSetSuppressed(Boolean state)

-- Info text here when I get the second
List`1 ARGetRegisteredCharacters()

-- Info text here when I get the second
List`1 ARGetRegisteredEnabledCharacters()

-- Info text here when I get the second
List`1 ARGetRegisteredRetainers()

-- Info text here when I get the second
List`1 ARGetRegisteredEnabledRetainers()

-- Info text here when I get the second
Boolean ARAnyWaitingToBeProcessed(Boolean allCharacters = False)

-- Info text here when I get the second
Boolean ARRetainersWaitingToBeProcessed(Boolean allCharacters = False)

-- Info text here when I get the second
Boolean ARSubsWaitingToBeProcessed(Boolean allCharacters = False)

-- Info text here when I get the second
Void PauseYesAlready()

-- Info text here when I get the second
Void RestoreYesAlready()

## Quest Commands

-- Info text here when I get the second
Boolean IsQuestAccepted(Uint16 id)

-- Info text here when I get the second
Boolean IsQuestCompleted(Uint16 id)

-- Info text here when I get the second
Byte GetQuestSequence(Uint16 id)

-- Info text here when I get the second
Nullable`1 GetQuestIDByName(String name)

## System Commands

-- Info text here when I get the second
String GetClipboard()

-- Info text here when I get the second
Void SetClipboard(String text) 

-- ... Pretty self explanitory. Crashes the game for you (WHY... idk)
Void CrashTheGame()

-- Info Text Here
Void LogInfo(String text)

-- Info Text Here
Void LogDebug(String text)

-- Info Text Here
Void LogVerbose(String text)

## World State Commands

-- Info text here when I get the second
Int32 GetZoneID()

-- Info text here when I get the second
Single GetFlagXCoord()

-- Info text here when I get the second
Single GetFlagYCoord()

-- Info text here when I get the second
Single GetFlagZone()

-- Info text here when I get the second
Byte GetActiveWeatherID()

-- Info text here when I get the second
Int64 GetCurrentEorzeaTimestamp()

-- Info text here when I get the second
Int32 GetCurrentEorzeaSecond()

-- Info text here when I get the second
Int32 GetCurrentEorzeaMinute()

-- Info text here when I get the second
Int32 GetCurrentEorzeaHour()

-- Info text here when I get the second
List`1 GetActiveFates()

-- Info text here when I get the second
Uint16 GetNearestFate()

-- Info text here when I get the second
Boolean IsInFate()

-- Info text here when I get the second
Single GetFateDuration(Uint16 fateID)

-- Info text here when I get the second
Single GetFateHangInCount(Uint16 fateID)

-- Info text here when I get the second
Single GetFateLocationX(Uint16 fateID)

-- Info text here when I get the second
Single GetFateLocationY(Uint16 fateID)

-- Info text here when I get the second
Single GetFateLocationZ(Uint16 fateID)

-- Info text here when I get the second
Single GetContentTimeLeft()

-- Info text here when I get the second
UInt32 GetCurrentOceanFishingRoute()

-- Info text here when I get the second
Byte GetCurrentOceanFishingTimeofDay()

-- Info text here when I get the second
Int32 GetCurrentOceanFishingStatus()

-- Info text here when I get the second
Byte GetCurrentOceanFishingZone()

-- Info text here when I get the second
Single GetCurrentOceanFishingZoneTimeLeft()

-- Info text here when I get the second
UInt32 GetCurrentOceanFishingTimeOffset()

-- Info text here when I get the second
UInt32 GetCurrentOceanFishingWeatherID()

-- Info text here when I get the second
Boolean OceanFishingIsSpectralActive()

-- Info text here when I get the second
UInt32 GetCurrentOceanFishingMission1Type()

-- Info text here when I get the second
UInt32 GetCurrentOceanFishingMission2Type()

-- Info text here when I get the second
UInt32 GetCurrentOceanFishingMission3Type()

-- Info text here when I get the second
Byte GetCurrentOceanFishingMission1Goal() 

-- Info text here when I get the second
Byte GetCurrentOceanFishingMission2Goal()

-- Info text here when I get the second
Byte GetCurrentOceanFishingMission3Goal()

-- Info text here when I get the second
String GetCurrentOceanFishingMission1Name()

-- Info text here when I get the second
String GetCurrentOceanFishingMission2Name()

-- Info text here when I get the second
String GetCurrentOceanFishingMission3Name()

-- Info text here when I get the second
UInt32 GetCurrentOceanFishingMission1Progress()

-- Info text here when I get the second
UInt32 GetCurrentOceanFishingMission2Progress()

-- Info text here when I get the second
UInt32 GetCurrentOceanFishingMission3Progress()

-- Info text here when I get the second
UInt32 GetCurrentOceanFishingPoints()

-- Info text here when I get the second
UInt32 GetCurrentOceanFishingScore()

-- Info text here when I get the second
UInt32 GetCurrentOceanFishingTotalScore()

-- Info text here when I get the second
Single GetAccursedHoardRawX()

-- Info text here when I get the second
Single GetAccursedHoardRawY()

-- Info text here when I get the second
Single GetAccursedHoardRawZ()

-- Info text here when I get the second
List`1 GetNearbyObjectNames(Single distance = 0, Byte objectKind = 0)

