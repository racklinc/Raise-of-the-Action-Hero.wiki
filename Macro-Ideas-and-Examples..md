Many spells can be tedious to use, particularly if you want a more action-oriented combat gameplay. Consider the following macros as ideas to speed up combat!

***
**Ground-targeted spells** - many ground target spells can be told to target the ground at the player's feet. While not what you want in every circumstances, positioning your character in advance can reduce the time it takes to move your cursor around.

Ring of Peace<br>
```
#showtooltip
/use [mod:alt] Ring of Peace
/use [nomod,@player] Ring of Peace
```
<br>
This macro will default cast Ring of Peace at the player's feet, but if alt is pressed, it will bring up the game's default mouse targeting for Ring of Peace.


***
**Defensive auto-self cast with mods to change behavior** - many defensive spells require clicking on a target to begin the cast. To speed things up a macro that has the default behavior of targeting you. Then if you can have it wait for a target if you use a mod key.<br>

Detox<br>
```
#showtooltip
/use [mod:alt] Detox
/use [mod:ctrl,@focus] Detox
/use [nomod,@player] Detox
```
<br>
This macro will auto-cast on the player with the keybinding, cast at your focus target with the control key, or require a target with the alt key.

***
**Cast / Cancel an aura** - many auras are critical for combat, but may be just as critical to cancel in a timely manner. Rushing Jade Wind is part of a Brewmaster's core rotation, but can cause aggro on non-hostile mobs in dungeons if it isn't canceled quickly.

Rushing Jade Wind<br>
```
#showtooltip
/cancelaura [mod:alt] Rushing Jade Wind
/use [nomod] Rushing Jade Wind
```
<br>
This macro will cast Rushing Jade Wind by default, but if alt is pushed will cancel the buff.