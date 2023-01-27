To add a new building to the game, take the following steps:

Go To Main.js, pan to around line 34, where buildings are defined.

Following the model of previous buildings, add a `new` declaration like so:


`const [NameOfBuilding] = new Building(["Name as a string"], [Production Per MS], [Base Price])`
***
This will add a new building to the game. To make it accessible, do the following.
add `<p class="mainText", id="KibbleChestBuyer", onclick="BuyBuilding(KibbleChest)">Buy Kibble Crate</p>` to the index.html, filling in all associated data with your new building. (Styling subject to change under the jurisdiction of the styling team)
***
Your Building should now be purchasable! However, you will notice that the price does not change, and the amount owned does not visibly change. If you want, you can commit this and tell the rest of the team to fill in all this stuff. However, if you want to do it yourself, please do the following:
***
Go to about line 57, where the horrendous code is outlined. Following the model, add `var [Buildingname]Amount = 0`, and then add the following code,  replacing with your variable and Building name respectively: 

![image](https://user-images.githubusercontent.com/97907903/215175200-c824672b-adf7-4f4b-8b83-325fe79986f4.png)
After this, add the following line (Replacing accordingly)
***
`document.getElementById("KibbleWormBuyer").innerHTML = "Purchase Kibble Worm: ${Math.round(KibbleWorm.Cost)}<br>You have ${KibbleWormAmount} Kibble Worms"` Be sure to denote in backticks instead of quotes as I couldn't put backticks here bcause formatting!
***
Your building should now work. Please contact the team if it doesn't!
