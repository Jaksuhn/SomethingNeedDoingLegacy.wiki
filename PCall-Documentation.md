Hey! This is where I try and let everyone know where all the protentional pcalls that can be done through commands!

This is a very WIP since it's just mainly me working on it. But I'll try and update it as I actually go through and do so

If you see this symbol below
* <- 

Then that means that this is a function for the submenu within the one above it 

# Quick Links  
* [Character Window](https://github.com/Jaksuhn/SomethingNeedDoing/wiki/PCall-Documentation#character-window)
* [Duty Actions](https://github.com/Jaksuhn/SomethingNeedDoing/wiki/PCall-Documentation/_edit#duty-actions)

## Character Window
All the in's/outs of your character window/information

### Close window  
`/pcall CharacterStatus True -2`

### Recommended Gear  
`/pcall Character True 12`  
* Recommended Equip  
  `/pcall RecommendEquip True [-1 or -2]`
* Equip  
  `/pcall RecommendEquip True 0`

### Glamour Plate  
`/pcall Character True 13`  
* Select Plate #1-20  
  `/pcall MiragePrismMiragePlate True 17 [0-19]`
* Apply Plate  
  `/pcall MiragePrismMiragePlate True 15`  
* Glamour Dispell [Switch to]  
  `/pcall MiragePrismMiragePlate True 19 1`  
* Glamour Plate [Switch to]  
  `/pcall MiragePrismMiragePlate True 19 0`

### Gear Sets  
`/pcall Character True 14`

### Sync Gear  
`/pcall Character True 15`

## Duty Actions  
### Single Button/Right Action
`/pcall _ActionContents True 9 0`  
### Double Button/Left Action
`/pcall _ActionContents True 9 1`