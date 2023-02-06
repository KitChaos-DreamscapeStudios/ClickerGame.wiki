One Key part of the game is modifiers. Here is the tutorial on how to make a new modifier.

## **Step One: Declaration**

The most important step of creating a new modifier is the declaration. This is structured as follows:


***
```js
const Investment = new Modifier(0.15, "Investment", "Production", Second(300))
```
Lets break this down step by step.
First, the modifier must be declared as a `const`, to make it accessible from functions such as `Tick`. The second word is the name of variable for referencing. Next, we get to the meat of the declaration, the `new` statement. Within the `new` the first number is the modifier, as a percentile. For debuffs, use negative numbers. This modifier improves production by 15%. The second param is the name of the modifier. The third param is what number the modifier is affecting. The list of possible stats to modify is as follows:
```
"Production" : Modifiers food per second.

"Click Power" : Modifiers food per click.
```

More will be added in the future.

The last parameter is how long the modifier is active for. For modifiers that don't expire or expire only via a special condition, use `-100` as the time limit. 

## **Step Two: Implementation**
Giving the player a modifier is as simple as:
```js
Mainplayer.Modifiers.push(Investment)
```
However, for more complex activation, you can use `AddPlayerEffects()`. `AddPlayerEffects()` Is used by events and the like, and is formatted like so:
```js
AddPlayerEffects({Modifers:[Investment]})
```
With `AddPlayerEffects()`, you can add multiple modifiers or add other things, like so:
```js
AddPlayerEffects({Modifiers:[Investment, OtherModifier], Food:1000})
```
This above code adds two modifiers and also gives the player more food.
Full usage of `AddPlayerEffects()` is documented [here](https://github.com/KitChaos-DreamscapeStudios/ClickerGame/wiki/AddPlayerEffects())
Now you know how to make a new modifier! If the above tutorial doesn't work, please contact Kit, the person who wrote it.