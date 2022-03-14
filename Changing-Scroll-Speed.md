# Changing scroll Speed through LUA or source code.

### For Lua:
Once you have made your modchart.lua at your song's json folder 
<br>You can make scroll Speed changes through this function:
<br>`changeScrollSpeed(v:Float,t:Float,e:String)`.

<br>`v` is the number to multiplicate your scroll Speed to increase or decrease it.
<br>`t` is the time to take to scrollSpeed to change.
<br>`e` is the ease effect you want to make when scrollSpeed changes. Ex: `SineOut`, `CubeIn`, `SmootherStepInOut`, `Linear`.

**If you want to modify scrollSpeed directly just use:**
<br>`setScrollSpeed(v:Float)` 
<br>Where v is the number the scrollSpeed will be set.

### For source code:
<br>Do the same steps like in LUA in PlayState.hx.
<br>**If you want to modify scrollSpeed directly:**
<br>Edit scrollSpeed var in PlayState.hx
<br><br>Messing with this shit you can do cool modchart effects or crashing the fucking game.