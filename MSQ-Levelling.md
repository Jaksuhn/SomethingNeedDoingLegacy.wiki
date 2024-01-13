### Auto Ocean Fishing
**Author**: slurpe
**Link**: (discord)[https://discord.com/channels/1162031769403543643/1162799234874093661/1170492807790735511]
```
-- It teleport to Limsa then get a fishing spot, run to near by bell waiting for retainer. Then check is it on the boat yet once on the boat run to edge start casting
-- Teleport to Lisma
yield("/tp Limsa Lominsa Lower Decks <wait.5>")
yield("/waitaddon _ActionBar <maxwait.600><wait.5>")
yield("/target Aetheryte <wait.6>")
yield("/send D")
yield("/send D")
yield("/send W")
yield("/send W")
yield("/send W")
yield("/send W")
yield("/send W")
yield("/send W")
yield("/send W")
yield("/send W")
yield("/send W")

yield("/lockon on")
yield("/automove on <wait.2>")

yield("/pinteract <wait.2>")
yield("/pcall SelectString true 0")
yield("/pcall TelepotTown false 11 3u <wait.1>") -- Arcanists' Guild
yield("/pcall TelepotTown false 11 3u <wait.1>")
yield("/waitaddon _ActionBar <maxwait.600><wait.5>")

-- from Arcanists' Guild to Ocean Fishing

yield("/visland execonce OC_Arc_Guild") -- create a path from Arcanists' Guild to Dryskthota
yield("<wait.18>")
yield("/visland stop")
yield("<wait.1.0>")

yield("/target Dryskthota")
yield("/pinteract <wait.2>")
yield("/wait 1")
yield("/send ESCAPE <wait.1.5>")
yield("/send ESCAPE <wait.1.5>")
yield("/send ESCAPE <wait.1.5>")
yield("/send ESCAPE <wait.1>")
yield("/wait 1")

-- from Ocean fishing to Hawkers Alley Bell

yield("/visland execonce Arc_Guild_OC")  -- create a path to Arcanists' Guild from Dryskthota
yield("<wait.18>")
yield("/visland stop")
yield("<wait.1.0>")

yield("/targetnpc <wait.1>")
yield("/lockon on")
yield("/pinteract <wait.2>")
yield("/pcall SelectString true 0")
yield("/pcall TelepotTown false 11 6u <wait.1>") -- Hawkers' Alley
yield("/pcall TelepotTown false 11 6u <wait.1>")
yield("/waitaddon _ActionBar <maxwait.600><wait.5>")

yield("/visland execonce Hawkers_Alley_Bell_wait")  -- a path from Hawkers alley to bell
yield("<wait.2>")
yield("/visland stop")
yield("<wait.1.0>")
```

### Unlock all Limsa Aetherytes
**Author**: slurpe
**Link**: (discord)[https://discord.com/channels/1162031769403543643/1162799234874093661/1174830114979192904]
```
-- Talk to Swozblaet
function getAllAetheryte1()
yield("/visland execonce getAllAetheryte1") 
yield("/wait 17")
yield("/at <wait.1>")

yield("/target Swozblaet <wait.1>")


yield("/lockon on")
--yield("/automove on <wait.2>")
  
yield("/pinteract <wait.3>")
end

-- all aetheryte - Hawkers' Alley
function getAllAetheryte2()
yield("/visland execonce getAllAetheryte2") 
yield("/wait 14")

yield("/target Aethernet Shard <wait.1>")


yield("/lockon on")
--yield("/automove on <wait.2>")
  
yield("/pinteract <wait.5>")
end

-- all aetheryte - Arcanists' Guild
function getAllAetheryte3()
yield("/visland execonce getAllAetheryte3") 
yield("/wait 23")


yield("/targetnpc <wait.1>")
--yield("/target Aethernet Shard <wait.3>")


yield("/lockon on")
--yield("/automove on <wait.2>")
  
yield("/pinteract <wait.5>")
end

function getAllAetheryte3_teleport()
yield("/targetnpc <wait.1>")
yield("/pinteract <wait.3>")
yield("/lockon on")
yield("/pinteract <wait.2>")
yield("/pcall SelectString true 0")
yield("/pcall TelepotTown false 11 6u <wait.1>") -- Hawkers' Alley
yield("/pcall TelepotTown false 11 6u <wait.1>")
end


-- all aetheryte - Fisherman's Guild
function getAllAetheryte4()
yield("/visland execonce getAllAetheryte4") 
yield("/wait 52")

yield("/send Left")
yield("/send Left")

yield("/targetnpc <wait.1>")
--yield("/target Aethernet Shard<wait.1>")


yield("/lockon on")
--yield("/automove on <wait.2>")
  
yield("/pinteract <wait.5>")
end

function getAllAetheryte4_teleport()

yield("/targetnpc <wait.1>")
--yield("/target Aethernet Shard <wait.1>")
yield("/pinteract <wait.3>")
yield("/lockon on")
yield("/pinteract <wait.2>")
yield("/pcall SelectString true 0")
yield("/pcall TelepotTown false 11 0u <wait.1>") -- Limsa Lominsa Plaza
yield("/pcall TelepotTown false 11 0u <wait.1>")
end

-- all aetheryte - Lift Attendant
function getAllAetheryte5()
yield("/visland execonce getAllAetheryte5") 
yield("/wait 23")

yield("/send Right")
yield("/send Right")

-- yield("/targetnpc <wait.1>")
yield("/target Grehfarr <wait.1>")

yield("/lockon on")
--yield("/automove on <wait.2>")
  
yield("/send NUMPAD0 <wait.2>")
yield("/send NUMPAD2 <wait.1>")
yield("/send NUMPAD0 <wait.1>")

end


-- all aetheryte - The Aftcastle
function getAllAetheryte6()
yield("/visland execonce getAllAetheryte6") 
yield("/wait 17")


--yield("/targetnpc <wait.1>")
yield("/target Aethernet Shard <wait.1>")


yield("/lockon on")
--yield("/automove on <wait.2>")
  
yield("/pinteract <wait.5>")
end


-- all aetheryte - Culinarians' Guild
function getAllAetheryte7()
yield("/visland execonce getAllAetheryte7") 
yield("/wait 47")


--yield("/targetnpc <wait.1>")
yield("/target Aethernet Shard <wait.1>")


yield("/lockon on")
--yield("/automove on <wait.2>")
  
yield("/pinteract <wait.5>")
end


-- all aetheryte - Marauders' Guild
function getAllAetheryte8()
yield("/visland execonce getAllAetheryte8") 
yield("/wait 32")

yield("/echo done")
yield("/targetnpc <wait.1>")
-- yield("/target Aethernet Shard <wait.1>")


yield("/lockon on")
--yield("/automove on <wait.2>")
  
yield("/pinteract <wait.5>")
yield("/send NUMPAD0 <wait.5>")



end



-- all aetheryte - Guild Receptionist
function getAllAetheryte9()
yield("/visland execonce getAllAetheryte9") 
yield("/wait 10")

yield("/echo done")
--yield("/targetnpc <wait.1>")
yield("/target Blauthota <wait.1>")


yield("/lockon on")
--yield("/automove on <wait.2>")
  
yield("/pinteract <wait.5>")
yield("/send NUMPAD0 <wait.5>")

-- talk 2nd time to access quest
yield("/target Blauthota <wait.1>")


yield("/lockon on")
--yield("/automove on <wait.2>")
  
yield("/pinteract <wait.5>")
yield("/send NUMPAD0 <wait.5>")


end


-- all aetheryte - Start Quest
function getAllAetheryte10()
yield("/visland execonce getAllAetheryte10") 
yield("/wait 6")

yield("/echo done")
--yield("/targetnpc <wait.1>")
yield("/target Wyrnzoen <wait.1>")


yield("/lockon on")
--yield("/automove on <wait.2>")
  
yield("/pinteract <wait.5>")
yield("/send NUMPAD0 <wait.1>")

yield("/wait 6") -- before was wait 7
yield("/send NUMPAD0 <wait.1>")
yield("/send NUMPAD4 <wait.1>")
yield("/send NUMPAD0 <wait.1>")


end

getAllAetheryte1()
yield("/wait 2") 

getAllAetheryte2()
yield("/wait 2") 

getAllAetheryte3()
yield("/wait 2") 

getAllAetheryte3_teleport()
yield("/wait 2") 

getAllAetheryte4()
yield("/wait 2") 

getAllAetheryte4_teleport()
yield("/wait 2") 

getAllAetheryte5()
yield("/wait 2") 

getAllAetheryte6()
yield("/wait 2") 

getAllAetheryte7()
yield("/wait 2") 

getAllAetheryte8()
yield("/wait 2") 

getAllAetheryte9()
yield("/wait 2") 

getAllAetheryte10()
```

### Fishing Levelling
**Author**: Curiou Salso
**Link**: (discord)[https://discord.com/channels/1162031769403543643/1162799234874093661/1177609010355109949]
```
yield("/waitaddon _ActionBar <maxwait.600><wait.5>")
--yield("<wait.10>")
-- Teleport to Lisma
yield("/tp Limsa Lominsa Lower Decks <wait.5>")
yield("/waitaddon _ActionBar <maxwait.600><wait.5>")
--yield("<wait.12>")
yield("/target Aetheryte <wait.6>")

yield("/lockon on")
yield("/automove on")
yield("/send D")
yield("/send D")
yield("<wait.3>")

yield("/pinteract <wait.2>")
yield("/pcall SelectString true 0")
yield("/pcall TelepotTown false 11 3u <wait.1>") -- Arcanists' Guild
yield("/pcall TelepotTown false 11 3u <wait.1>")
--yield("/waitaddon _ActionBar <maxwait.600><wait.5>")
yield("<wait.10>")

-- from Arcanists' Guild to Ocean Fishing

yield("/visland execonce OC_Arc_Guild") -- create a path from Arcanists' Guild to Dryskthota
yield("/ac sprint")
 yield("/wait 3")
 while IsMoving() == true do
  yield("/wait 1")
 end
yield("/visland stop")
yield("<wait.1.0>")

yield("/target Dryskthota")
yield("/pinteract <wait.2>")
yield("/wait 1")
yield("/send ESCAPE <wait.1.5>")
yield("/send ESCAPE <wait.1.5>")
yield("/send ESCAPE <wait.1.5>")
yield("/send ESCAPE <wait.1>")
yield("/wait 1")

-- Teleport back to FC House
yield("/tp Estate Hall <wait.10>")
yield("/waitaddon _ActionBar <maxwait.600><wait.5>")
for i=1, 20 do
  yield("/send W")
end

yield("/send Left")
yield("/send Left")

yield("/target Entrance <wait.1>")
yield("/lockon on")
yield("/automove on <wait.2.5>")
yield("/automove off <wait.1.5>")

--get current area
yield("/echo Current area"..GetZoneID())
zown = GetZoneID()
fzown = GetZoneID()
--check if area has changed every 5 seconds.
while (zown == fzown) do
fzown = GetZoneID()
yield("<wait.5.0>")
end
--if so then wait for 30 seconds then start heading to the visland location
yield("<wait.30.0>")
--yield("/visland execonce OceanFishing")
yield("/visland moveto 7.451 6.750 -4.043")
--keep checking for that original area - once it is back. turn /ays multi back on
--also spam fishing

while (zown ~= fzown) do
fzown = GetZoneID()
yield("/send KEY_2")
yield("<wait.5.0>")
end

yield("<wait.30.0>")
yield("/ays multi")
```

### Marauder Job Quests 1-4
**Author**: slurpe
**Link**: (discord)[https://discord.com/channels/1162031769403543643/1162799234874093661/1179870393901789306]
```
/runmacro "JobQuest1-1"
/wait 1.5
/runmacro "JobQuest1-2"
/wait 1.5
/runmacro "JobQuest1-3"
/wait 1.5
/runmacro "JobQuest1-4"
/echo "You are Done with Job quest 10"

-- around 40min to finish
```
JobQuest1-1
```