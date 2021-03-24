Once you have your effect ready for testing, you don't want to have to sit there and wait for it to randomly get picked.

In Main.Lua at the top you can find this line

```lua
local testThisEffect = "" -- Leave empty to let RNG grab effects.
```

Put the unique identifier you gave your effect in between the quotation marks and the mod will always pick this effect.
Like this:

```lua
local testThisEffect = "explosionAtPlayer"
```

Be sure to empty this string once you're done testing to reset the mod back to normal.

Now you're ready for [Timed Effects](https://github.com/NLferdiNL/Teardown-Chaos-Mod/wiki/Timed-effects)