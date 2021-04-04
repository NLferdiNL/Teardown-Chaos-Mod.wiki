In the effects.lua file, you can find a table containing all the data to effects.
If you wish to add your own effect you will have to add it to this file in the chaosEffects.effects table.

Below is the example also found in the chaosEffects table.
With comments explaining each variable and its usage.
From here on out I'll be using the template without comments.
```lua
effectTemplate = {
	name = "Name", -- This is what shows up on the UI.
	effectDuration = 0, -- If more than 0 this is a timed effect and will last.
	effectLifetime = 0, -- Keep this at 0, this is how long the effect has been running for.
	hideTimer = false, -- For effects that trick the player.
	effectSFX = {}, -- Locations of SFX. Will be replaced by their handle during setup.
	effectSprites = {}, -- Locations of sprites. Will be replaced by their handle during setup.
	effectVariables = {}, -- Any variables the effect has access to. 
			      -- The reason you want your variables in here rather than its parent Table is readability.
			      -- The effect does get full access to itself so you can edit every variable in it.
	onEffectStart = function(vars) end, -- Called when the effect is instantiated. Also called if the effect is not timed.
	onEffectTick = function(vars) end, -- Program your effect in this function. Not called for non-timed effects.
	onEffectEnd = function(vars) end, -- Called for timed effects on end.
},
```

To start, name your effect. Both the table name itself and the name in the table.
Make sure to give the table name something unique, this is never shown to the player so feel free put your name in it if you wish.
It is required to be unique so it doesn't conflict with other effects.
```lua
explosionAtPlayer = {
	name = "Explode Player",
	effectDuration = 0,
	effectLifetime = 0,
	hideTimer = false,
	effectSFX = {},
	effectSprites = {},
	effectVariables = {},
	onEffectStart = function(vars) end,
	onEffectTick = function(vars) end,
	onEffectEnd = function(vars) end,
},
```

Because this is a once only effect we can work in the onEffectStart here to make our effect work.
```lua
explosionAtPlayer = {
	name = "Explode Player",
	effectDuration = 0,
	effectLifetime = 0,
	hideTimer = false,
	effectSFX = {},
	effectSprites = {},
	effectVariables = {},
	onEffectStart = function(vars) 
		Explosion(GetPlayerPos(), 7.5)
	end,
	onEffectTick = function(vars) end,
	onEffectEnd = function(vars) end,
},
```
This will now when it gets picked spawn an explosion on the player with a size of 7.5.

Now put this table into the chaosEffects.effects table. (You'll find this effect there already.)
Make sure to check your commas so it doesn't abruptly end the table.

[Next page: Testing your effects](https://github.com/NLferdiNL/Teardown-Chaos-Mod/wiki/Testing-your-effects.)