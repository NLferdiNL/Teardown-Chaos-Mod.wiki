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