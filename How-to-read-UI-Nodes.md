This is ultimately a very simple procedure, but there's a lot of pitfalls to avoid. Please bear with us for this long explanation!

# Getting the text contents of a single node

1: Make sure you have SimpleTweaks installed. It has a debugger that you can access with the following command:
```
/tweaks Debug
```
**_THIS IS CASE SENSITIVE!_** Do not type ```/tweaks debug```, because it will not work! This is the voice of experience and frustration talking.

(An alternative way to view the same information is to use ```/xldata ai```, which is built into Dalamud itself. This page uses screenshots from SimpleTweaks, because it's more user-friendly and has other purposes like logging addon calls for writing ```pcall``` statements.)

3: On the left bar, click on "UI Debugging". This section has a LOT of information, but we'll be focusing on two main subsections, ```Loaded Units``` and ```Focused Units```.

Loaded Units shows all the UI elements that exist in the game. The ones currently active are colored green. For example, if you go from having no target to targeting an enemy, you'll see ```_TargetInfo``` turn from grey to green:

![image](https://github.com/Jaksuhn/SomethingNeedDoing/assets/12886590/5525e3b6-a18a-4be0-8dc5-2d965656ffd6)
![image](https://github.com/Jaksuhn/SomethingNeedDoing/assets/12886590/7523404b-4303-43b4-86cd-154da3fa0d53)

Focused Units shows whichever UI element is currently "active". This is whatever you last clicked on or opened with keys or in any way interacted with.

![image](https://github.com/Jaksuhn/SomethingNeedDoing/assets/103514618/ff096bf9-7aa0-44b4-95c9-e6aeef1248dc)

![image](https://github.com/Jaksuhn/SomethingNeedDoing/assets/103514618/204e45d5-eb90-4d88-af65-2fd57f6187ef)

4: For this example, we'll go under Focused Units and click ContentsFinder to expand it.

When you select a UI window in the middle column, dropdowns will appear on the right. The one to focus on is the _blue_ dropdown named "Node List":
![image](https://github.com/Jaksuhn/SomethingNeedDoing/assets/103514618/50f27953-eb36-461b-aa84-e90cfc8e4f24)
(Do not be tricked by the green one above it. That will give you the wrong ID!)

The subnodes of this node list also turn green to indicate that they are currently visible. Hovering your mouse over one of these green nodes will pop up a green box surrounding the visual element that node corresponds to:

![image](https://github.com/Jaksuhn/SomethingNeedDoing/assets/103514618/79b745a9-2394-4b68-ba1c-0e83ebb6c396)

If you want to output this directly to echo chat, this command:
```lua
yield("/echo Get Node Text: " .. GetNodeText("ContentsFinder", 46))
```

will create the output:
```
Get Node Text: Reaper
```
![image](https://github.com/Jaksuhn/SomethingNeedDoing/assets/103514618/e6721652-4050-4b97-abd0-e0b19956f8c7)

You can also assign this to a value to a variable and reuse it later: 
```lua
VariableNameHere = GetNodeText("ContentsFinder", 46)
yield("/echo Get Node Text: " .. VariableNameHere)
```

# Nested Node Text

Lets say that there is a text that's hidden with a node (in this case, it's node 8, and it's reading the description of the quest)

![image](https://github.com/Jaksuhn/SomethingNeedDoing/assets/103514618/1bb639dc-4a62-41af-80cf-3a6c68ced9aa)

To access this text, you need to scroll down to the blue text "Node List" and click it to expand its contents:

![image](https://github.com/Jaksuhn/SomethingNeedDoing/assets/103514618/f3683f93-1da1-490c-a1fa-4bab9c176a7f)

This node right here, whenever you hover over it, is the text node that corresponds with the subtext under "Reunited at Last"

If you want to save this text as a variable and echo it out to chat, you would use:
```lua
VariableNameHere = GetNodeText("_ToDoList", 17, 2)

yield("/echo Get Node Text: " .. VariableNameHere)
```