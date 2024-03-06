* Temp Text Here while we try and figure things out

OKAY. This is kinda complicated in it's own right, so bear with us. 

Getting a node text can be both... easy and hard in a way. 

Quick Shortcuts in this:

# Getting the text off a single node

1: you will want to install "SimpleTweaks" this is because you can you the debugger from here. 

2: You will want to type in the following:
```
/tweaks Debug
```
**_THIS IS CASE SENSITIVE_**

3: On the left bar, click on "UI Debugging"  
This will pull up A LOT of info to dig through, but we'll focus only on 2 parts here:  
  -> 1: Loaded Units  
  -> 2: Focused Units  
Loaded Units will show all the UI elements that exist in the game  
Focused Units will show whichever UI element that you are currently clicked on

![image](https://github.com/Jaksuhn/SomethingNeedDoing/assets/103514618/ff096bf9-7aa0-44b4-95c9-e6aeef1248dc)

![image](https://github.com/Jaksuhn/SomethingNeedDoing/assets/103514618/204e45d5-eb90-4d88-af65-2fd57f6187ef)

4: (Going to be using focused units for this, and ContentsFinder as an example)

when you click on the UI of your choice, it'll pop up with a couple of dropdowns on the right side, the one we want to focus on is "Node List" 
![image](https://github.com/Jaksuhn/SomethingNeedDoing/assets/103514618/50f27953-eb36-461b-aa84-e90cfc8e4f24)

Hovering over the greens will make it pop up a box that associates w/ that node. 

![image](https://github.com/Jaksuhn/SomethingNeedDoing/assets/103514618/79b745a9-2394-4b68-ba1c-0e83ebb6c396)

If I wanted to directly pull this directly to a chat echo, the command would be:
```lua
yield("/e Get Node Text: "..GetNodeText("ContentsFinder", 46))
```

This will output to the chat 
```
Get Node Text: Reaper
```
![image](https://github.com/Jaksuhn/SomethingNeedDoing/assets/103514618/e6721652-4050-4b97-abd0-e0b19956f8c7)

If you want to assign this to a value to reference, it would be:
```lua
VariableNameHere = GetNodeText("ContentsFinder", 46)
yield("/e Get Node Text: "..VariableNameHere)
```

And this would make it to where you can reference it as well.

```lua
VariableNameHere = GetNodeText("_ToDoList", 17, 2)

yield("/e Get Node Text: "..VariableNameHere)
```

# Nested Node Text

Lets say that there is a text that's hidden with a node (in this case, it's node 8, and it's reading the description of the quest)

![image](https://github.com/Jaksuhn/SomethingNeedDoing/assets/103514618/1bb639dc-4a62-41af-80cf-3a6c68ced9aa)

To access this text, you need to scroll down to you see the blue text "Node List" and pop up that dropdown menu.

![image](https://github.com/Jaksuhn/SomethingNeedDoing/assets/103514618/f3683f93-1da1-490c-a1fa-4bab9c176a7f)

This node right here, whenever you hover over it, is the text node that corresponds with the subtext under "Reunited at Last"

If you want to pull this text into an echo, it would be:
```lua
VariableNameHere = GetNodeText("_ToDoList", 17, 2)

yield("/e Get Node Text: "..VariableNameHere)
```