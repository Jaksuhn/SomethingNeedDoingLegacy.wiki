### Checks how much crystals you have and will stop when materials are low to not be able to craft and then turn multi back on. Meant for crafting repair mats via artisan quick synth  
**Author**: Curiou Salso  
**Link**: [discord](https://discord.com/channels/1162031769403543643/1162799234874093661/1162837829580230736)
```
--new way to get vctarget
VCtarget = 0
CrystalsUsed = 0
VCnum = 0

Fire_Crystal = GetItemCount(8)
Ice_Crystal = GetItemCount(9)
Wind_Crystal = GetItemCount(10)
Earth_Crystal = GetItemCount(11)
Lightning_Crystal = GetItemCount(12)
Water_Crystal = GetItemCount(13)
DarkMC = GetItemCount(10335)
Grade6DM = GetItemCount(10386)

tempMAKE = 0
--woodsmith
if (Wind_Crystal >= 5 and Ice_Crystal >=5) then
	if (Wind_Crystal >= Ice_Crystal) then
		VCtarget = VCtarget + math.floor(Ice_Crystal/5)
		CrystalsUsed = 5 * math.floor(Ice_Crystal/5)
	end
	if (Wind_Crystal < Ice_Crystal) then
		VCtarget = VCtarget + math.floor(Wind_Crystal/5)
		CrystalsUsed = 5 * math.floor(Wind_Crystal/5)
	end
	Wind_Crystal = Wind_Crystal - CrystalsUsed
	Ice_Crystal = Ice_Crystal - CrystalsUsed
	tempMAKE = CrystalsUsed / 5
	CrystalsUsed = 0
end
yield("/echo woodsmith repair kits: "..tempMAKE.." Total Kits: "..VCtarget)
tempMAKE = 0
--blacksmith	Fire_Crystal		Earth_Crystal
if (Fire_Crystal >= 5 and Earth_Crystal >=5) then
	if (Fire_Crystal >= Earth_Crystal) then
		VCtarget = VCtarget + math.floor(Earth_Crystal/5)
		CrystalsUsed = 5 * math.floor(Earth_Crystal/5)
	end
	if (Fire_Crystal < Earth_Crystal) then
		VCtarget = VCtarget + math.floor(Fire_Crystal/5)
		CrystalsUsed = 5 * math.floor(Fire_Crystal/5)
	end
	Fire_Crystal = Fire_Crystal - CrystalsUsed
	Earth_Crystal = Earth_Crystal - CrystalsUsed
	tempMAKE = CrystalsUsed / 5
	CrystalsUsed = 0
end
yield("/echo blacksmith repair kits: "..tempMAKE.." Total Kits: "..VCtarget)
tempMAKE = 0
--armorsmith	Ice_Crystal			Earth_Crystal
if (Ice_Crystal >= 5 and Earth_Crystal >=5) then
	if (Ice_Crystal >= Earth_Crystal) then
		VCtarget = VCtarget + math.floor(Earth_Crystal/5)
		CrystalsUsed = 5 * math.floor(Earth_Crystal/5)
	end
	if (Ice_Crystal < Earth_Crystal) then
		VCtarget = VCtarget + math.floor(Ice_Crystal/5)
		CrystalsUsed = 5 * math.floor(Ice_Crystal/5)
	end
	Ice_Crystal = Ice_Crystal - CrystalsUsed
	Earth_Crystal = Earth_Crystal - CrystalsUsed
	tempMAKE = CrystalsUsed / 5
	CrystalsUsed = 0
end
yield("/echo armorsmith repair kits: "..tempMAKE.." Total Kits: "..VCtarget)
tempMAKE = 0

--leathersmith	Earth_Crystal		Wind_Crystal
if (Earth_Crystal >= 5 and Wind_Crystal >=5) then
	if (Earth_Crystal >= Wind_Crystal) then
		VCtarget = VCtarget + math.floor(Wind_Crystal/5)
		CrystalsUsed = 5 * math.floor(Wind_Crystal/5)
	end
	if (Earth_Crystal < Wind_Crystal) then
		VCtarget = VCtarget + math.floor(Earth_Crystal/5)
		CrystalsUsed = 5 * math.floor(Earth_Crystal/5)
	end
	Earth_Crystal = Earth_Crystal - CrystalsUsed
	Wind_Crystal = Wind_Crystal - CrystalsUsed
	tempMAKE = CrystalsUsed / 5
	CrystalsUsed = 0
end
yield("/echo leathersmith repair kits: "..tempMAKE.." Total Kits: "..VCtarget)
tempMAKE = 0

--clothsmith	Lightning_Crystal	Wind_Crystal
if (Lightning_Crystal >= 5 and Wind_Crystal >=5) then
	if (Lightning_Crystal >= Wind_Crystal) then
		VCtarget = VCtarget + math.floor(Wind_Crystal/5)
		CrystalsUsed = 5 * math.floor(Wind_Crystal/5)
	end
	if (Lightning_Crystal < Wind_Crystal) then
		VCtarget = VCtarget + math.floor(Lightning_Crystal/5)
		CrystalsUsed = 5 * math.floor(Lightning_Crystal/5)
	end
	Lightning_Crystal = Lightning_Crystal - CrystalsUsed
	Wind_Crystal = Wind_Crystal - CrystalsUsed
	tempMAKE = CrystalsUsed / 5
	CrystalsUsed = 0
end
yield("/echo clothsmith repair kits: "..tempMAKE.." Total Kits: "..VCtarget)
tempMAKE = 0

--goldsmith		Fire_Crystal		Wind_Crystal
if (Fire_Crystal >= 5 and Wind_Crystal >=5) then
	if (Fire_Crystal >= Wind_Crystal) then
		VCtarget = VCtarget + math.floor(Wind_Crystal/5)
		CrystalsUsed = 5 * math.floor(Wind_Crystal/5)
	end
	if (Fire_Crystal < Wind_Crystal) then
		VCtarget = VCtarget + math.floor(Fire_Crystal/5)
		CrystalsUsed = 5 * math.floor(Fire_Crystal/5)
	end
	Fire_Crystal = Fire_Crystal - CrystalsUsed
	Wind_Crystal = Wind_Crystal - CrystalsUsed
	tempMAKE = CrystalsUsed / 5
	CrystalsUsed = 0
end
yield("/echo goldsmith repair kits: "..tempMAKE.." Total Kits: "..VCtarget)
tempMAKE = 0

--foodsmith		Fire_Crystal		Water_Crystal
if (Fire_Crystal >= 5 and Water_Crystal >=5) then
	if (Fire_Crystal >= Water_Crystal) then
		VCtarget = VCtarget + math.floor(Water_Crystal/5)
		CrystalsUsed = 5 * math.floor(Water_Crystal/5)
	end
	if (Fire_Crystal < Water_Crystal) then
		VCtarget = VCtarget + math.floor(Fire_Crystal/5)
		CrystalsUsed = 5 * math.floor(Fire_Crystal/5)
	end
	Fire_Crystal = Fire_Crystal - CrystalsUsed
	Water_Crystal = Water_Crystal - CrystalsUsed
	tempMAKE = CrystalsUsed / 5
	CrystalsUsed = 0
end
yield("/echo foodsmith repair kits: "..tempMAKE.." Total Kits: "..VCtarget)
tempMAKE = 0


--drugsmith		Lightning_Crystal		Water_Crystal
if (Lightning_Crystal >= 5 and Water_Crystal >=5) then
	if (Lightning_Crystal >= Water_Crystal) then
		VCtarget = VCtarget + math.floor(Water_Crystal/5)
		CrystalsUsed = 5 * math.floor(Water_Crystal/5)
	end
	if (Lightning_Crystal < Water_Crystal) then
		VCtarget = VCtarget + math.floor(Lightning_Crystal/5)
		CrystalsUsed = 5 * math.floor(Lightning_Crystal/5)
	end
	Lightning_Crystal = Lightning_Crystal - CrystalsUsed
	Water_Crystal = Water_Crystal - CrystalsUsed
	tempMAKE = CrystalsUsed / 5
	CrystalsUsed = 0
end
yield("/echo drugsmith repair kits: "..tempMAKE.." Total Kits: "..VCtarget)
tempMAKE = 0




--Code for checking for repair mats
VCnum = GetItemCount(10373)
--old way
--VCtarget = 3000
VCtotal = VCnum + VCtarget

yield("/echo Number of repair mats right now: "..GetItemCount(10373))
yield("/echo Number of repair mats to make: "..VCtarget)
yield("/echo Total Number of repair mats after make: "..VCtotal)
tempg6 = 0
tempDMC = 0
while (VCnum < VCtotal) do
	--dont do anything just wait
    yield("<wait.5.0>")
    VCnum = GetItemCount(10373)
	tempg6 = GetItemCount(10386)
	tempDMC = GetItemCount(10335)
	--if g6dm or dmc runs below craftable amounts we will assume its exit time also
	if (tempg6 < 6 or tempDMC < 1) then
		VCnum = VCtotal + 1
	end
end
yield("<wait.5.0>")
yield("/xltoggleprofile Artisan")
yield("/pcall SynthesisSimple true -1")
yield("<wait.5.0>")
yield("/stopcrafting")
yield("<wait.5.0>")
yield("/ays multi")

```

### Send all retainers to do gc stuff, return home and turn multi back on  
**Author**: Curiou Salso  
**Link**: [discord](https://discord.com/channels/1162031769403543643/1162799234874093661/1164355152661184582)
```
--first turn on FC buffs
chars = {
 'asdfasdfs@Halicarnassus',
 "asdfasdfs'gil@Maduin",
 'asdfasdfs@Marilith',
 'asdfasdfs@Seraph'
}
FirstRun = 1
for _, char in ipairs(chars) do
 if FirstRun==0 then
	yield("/echo "..char)
	yield("/ays relog " ..char)
	yield("<wait.45.0>")
	--yield("/waitaddon NowLoading <maxwait.15>")
	yield("/waitaddon NamePlate <maxwait.600><wait.5>")
 end
FirstRun = 0
yield("/freecompanycmd <wait.1>")
yield("/pcall FreeCompany false 0 4u <wait.1>")
yield("/pcall FreeCompanyAction false 1 0u <wait.1>")
yield("/pcall ContextMenu true 0 0 1u 0 0 <wait.1>")
yield("/pcall SelectYesno true 0 <wait.1>")
--Then you need to /pyes the "Execute"
 end
yield("<wait.3.0>")

--next run everyone to GC desk
chars = {
 'asdfasdfs',
 "asdfasdfs'form@Halicarnassus",
 'Fuel Goblin@Halicarnassus'
}

--FirstRun = 1
for _, char in ipairs(chars) do
-- if FirstRun==0 then
	yield("/echo "..char)
	yield("/ays relog " ..char)
	yield("<wait.45.0>")
	--yield("/waitaddon NowLoading <maxwait.15>")
	yield("/waitaddon NamePlate <maxwait.600><wait.5>")
 --end
 --FirstRun = 0
 yield("/tp New Gridania <wait.8>")
 yield("/waitaddon NamePlate <wait.1>")
 yield("/target Aetheryte <wait.1>")
 yield("/lockon")
 yield("/automove")

 yield("/pinteract <wait.1>")
 yield("/pcall SelectString true 0")
 yield("/pcall TelepotTown false 11 1u")
 yield("/pcall TelepotTown false 11 1u")

 yield("<wait.5>")
 yield("/ac Sprint")
 yield("/ac Sprint")
 yield("/ac Sprint")
 yield("/visland execonce GCgrid")
 yield("/equipguud")
 yield("<wait.55>")
 --yield("/waitaddon SelectString <maxwait.120>")
 yield("/visland stop")
end

chars = {
 'asdfasdf@Halicarnassus',
 'ffffff@Maduin',
 'Pfffffm@Seraph'
}

for _, char in ipairs(chars) do
 yield("/echo "..char)
 yield("/ays relog " ..char)
 yield("<wait.65.0>")
 --yield("/waitaddon NowLoading <maxwait.15>")
 yield("/waitaddon NamePlate <maxwait.600><wait.5>")

 yield("/tp Ul'dah - Steps of Nald <wait.8>")
 yield("/waitaddon NamePlate <wait.1>")
 yield("/target Aetheryte <wait.1>")
 yield("/lockon")
 yield("/automove")

 yield("/pinteract <wait.1>")
 yield("/pcall SelectString true 0")
 yield("/pcall TelepotTown false 11 2u")
 yield("/pcall TelepotTown false 11 2u")

 yield("<wait.5>")
 yield("/ac Sprint")
 yield("/ac Sprint")
 yield("/ac Sprint")
 yield("/visland execonce GCuld")
 --simple tweaks
 --/tweaks
 --auto equip -> alias /equipguud
 yield("/equipguud")
 yield("<wait.80>")
--yield("/waitaddon SelectString <maxwait.120>")
 yield("/visland stop")
end


---time to do the turnins
------------------------------------------------
chars = {
 'asdfasdf@Halicarnassus',
 'asdfasdfasdf@Halicarnassus',
 "asdfasdf'form@Halicarnassus",
 'Fuel Goblin@Halicarnassus',
 'Gerolt Woodcutter@Halicarnassus'
}
 

-- Main loop
for _, char in ipairs(chars) do
--put in escape if we finished processing chars
        yield("/echo "..char)
        yield("/ays relog " .. char)
        yield("<wait.45.0>")
        --yield("/waitaddon NowLoading <maxwait.15>")
        yield("/waitaddon NamePlate <maxwait.600><wait.5.0>")

yield("/waitaddon NamePlate <maxwait.600>")
yield("/echo AutoED is starting...")
step = "Startup"

--turn around in case we aren't facing the correct way
--this attempts to target serpent or flame personnel or even storm.  assuming you have a separate line in a hotkey for each type.
--the purpose of this section is to get your char to face the npcs and orient the camera properly. otherwise the rest of the script might die

--no targeting needed with deliveroo
--yield("/send KEY_3")
--yield("<wait.1.0>")
--yield("/lockon on")
--yield("/automove on")
--yield("<wait.1.0>")

--deliveroo i choose you
yield("/deliveroo enable")
yield("<wait.1.0>")

--loop until deliveroo done
dellyroo = true
dellyroo = DeliverooIsTurnInRunning()
while dellyroo do
	yield("<wait.5.0>")
	dellyroo = DeliverooIsTurnInRunning()
end

yield("/tp Estate Hall")
yield("<wait.1>")
--yield("/waitaddon Nowloading <maxwait.15>")
yield("<wait.15>")
yield("/waitaddon NamePlate <maxwait.600><wait.5>")

--walk back to entrance properly
local islanders = {
	['asdfasdf'] = '/visland execonce FChalicarnassus',
	["Acasdfasdf'gil"] = '/visland execonce FCmaduin',
	['asdfasasdfdf'] = '/visland execonce FCmarilith'
}

if islanders[GetCharacterName()] then
  yield(islanders[GetCharacterName()])
end
yield("<wait.5>")
yield("/visland stop")

--Code for opening venture coffers
yield("<wait.3.0>")
yield("/echo Number of Venture Coffers to open: "..GetItemCount(32161))
VCnum = GetItemCount(32161)
while (VCnum > 0) do
	--this is no longer reliable
	--yield("/item Venture Coffer")
	yield("/send X")
	yield("<wait.6.0>")
	VCnum = GetItemCount(32161)
	yield("/echo Number of Venture Coffers left: "..GetItemCount(32161))
end
--yield("/autorun off")
--Code for opening FC menu so allagan tools can pull the FC points
yield("/freecompanycmd")
yield("<wait.3.0>")

end

--last one out turn off the lights
yield("/ays multi")
yield("/pcraft stop")
```

### Craft for xHxM in Artisan before resuming multi
Author: Curiou Salso
Link: [discord](https://discord.com/channels/1162031769403543643/1162799234874093661/1164363368228990976)
```
--how long to craft for
gotime = "1h40m"
--os.time() and os.difftime()
start_time = os.time()

-- Function to convert time string to seconds
function convertTimeToSeconds(timeStr)
    local hours, minutes = timeStr:match("(%d+)h(%d+)m")
    hours = tonumber(hours) or 0
    minutes = tonumber(minutes) or 0
    local seconds = hours * 3600 + minutes * 60
    return seconds
end

-- Convert and assign to gosecondtime
gosecondtime = convertTimeToSeconds(gotime)

-- Print the result
print("Equivalent seconds: " .. gosecondtime)

--old way
--yield("<wait."..gosecondtime..".0")

--new way
while gosecondtime > 0 do
    yield("/echo "..gosecondtime.." seconds left till multi")
    gosecondtime = gosecondtime - 1
    yield("<wait.1.0>")
end

yield("/xltoggleprofile Artisan")
yield("/pcall SynthesisSimple true -1")
yield("<wait.5.0>")
yield("/stopcrafting")
yield("<wait.5.0>")
yield("/ays multi")
```

### Craft x amount of items before resuming multi  
**Author**: Curiou Salso  
**Link**: [discord](https://discord.com/channels/1162031769403543643/1162799234874093661/1164982898026364998)
```
--Code for checking for repair mats
VCnum = GetItemCount(36170)
VCtarget = 200
VCtotal = VCnum + VCtarget

yield("/echo Number starting: "..GetItemCount(36170))
yield("/echo Number to make: "..VCtarget)
yield("/echo Total Number after make: "..VCtotal)

while (VCnum < VCtotal) do
--dont do anything just wait
    yield("<wait.4.0>")
    VCnum = GetItemCount(36170)
    yield("<wait.1.0>")
    yield("/echo Number right now: "..VCnum)
end

yield("<wait.5.0>")
yield("/send ADD")
yield("/send ADD")
yield("/send ADD")
yield("/send ADD")
yield("<wait.5.0>")
yield("/ays multi")
```

### Reprice all retainer listings across characters before turning multi back on  
**Author**: Plotting Creeper  
**Link**: [github](https://github.com/plottingCreeper/FFXIV-scripts-and-macros/blob/main/SND/MarketBotty/MarketBotty.lua)