If you want to create an event that lasts for a little while, or does something while it's active.
You can create an active effect.

Below is an example of an active effect that does something while it is active.
```lua
jetpack = {
	name = "Jetpack",
	effectDuration = 15,
	effectLifetime = 0,
	effectVariables = {},
	onEffectStart = function(vars) end,
	onEffectTick = function(vars)
		if InputDown("space") then
			local tempVec = GetPlayerVelocity()
	
			tempVec[2] = 5
					
			SetPlayerVelocity(tempVec)
		end
	end,
	onEffectEnd = function(vars) end,
},
```

Alternatively here is an example of an effect that does something when started and stopped.

(This example is based on an outdated version of the mod, it no longer handles timescale and leaves that to effect ticks.)
```lua
slomo25 = {
	name = "0.2x Gamespeed",
	effectDuration = 12,
	effectLifetime = 0,
	effectVariables = {},
	onEffectStart = function(vars) 
		timeScale = 0.25
	end,
	onEffectTick = function(vars) end,
	onEffectEnd = function(vars) 
		timeScale = 1
	end,
},
```