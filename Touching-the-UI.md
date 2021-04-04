In Teardown you can only draw something on the UI through the draw() function call. But the effects happen in the tick() call.
In order to still allow effects to edit the UI, there is the drawCallQueue table.

Every time draw() gets called, this queue gets processed and emptied. 
So you will have to apply your effect each tick. This follows the way Teardown handles UI changes.
Through this table you can queue up draw calls to apply effects to the user interface.

In order to have something be queued in the UI, add a function to this queue table.

Below is an example of a effect using this drawCallQueue
```lua
myGlasses = {
	name = "My Glasses!",
	effectDuration = 12,
	effectLifetime = 0,
	hideTimer = false,
	effectSFX = {},
	effectSprites = {},
	effectVariables = {},
	onEffectStart = function(vars) end,
	onEffectTick = function(vars)
		table.insert(drawCallQueue, function() UiBlur(1) end)
	end,
	onEffectEnd = function(vars) end,
},
```

[Next Page: Using sound](https://github.com/NLferdiNL/Teardown-Chaos-Mod/wiki/Using-sound)