Usage:

Is used by the game to add things to the player dynamically, such as adding food or multiple modifiers.

Can currently change:
```
Add modifiers to the player

Change player food

Change Inflation

Change the food cap

Add buildings to the player
```

Example:
```js
AddPlayerEffects({Modifiers:[Investment], Food:100, Inflation:-20})//This code Will add the investment modifier, give the player 100 food, and reduce inflation by 20%
```


Implementation: Main.js about line 45 (Since last check)

Planned futures: Give this function more things that it can edit, such as dog hunger when it gets implemented.

Possible Issues: Not tested whether or not the order of the optional params matters upon usage.