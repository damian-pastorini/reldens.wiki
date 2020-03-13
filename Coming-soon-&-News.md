## Coming soon!

#### Last updates on:
* [NPM Package](https://www.npmjs.com/package/reldens)
* [Installation Guide](https://github.com/damian-pastorini/reldens/wiki/New-v4.0.0-beta.x-Installation)
* [Game Skeleton](https://github.com/damian-pastorini/reldens-skeleton)


#### Next release (4.0.0-beta.x):
+ Items system.
+ Quests system.
+ Add forgot password feature.
+ Implement Facebook and Google login.

... and much more.

#### [Check our full Road Map here!](https://github.com/damian-pastorini/dwdgame/wiki/Road-Map "Road Map")

## News!

#### March 13, 2020:
Hello everyone! Almost a month without news here! It's been crazy times but I never stopped making progress. Slowly but surely new stuff is coming. Next release will be beta.8 in which you will find long distance attacks, these are bullets like and using a physics body! The related code right now is a quite a mess but it works, the bullets implementation made me re-think how battle events (PvP and PvE) should work along with the attacks, for example don't start a PvE if the bullet never hits the target and the async events I had to wait to run actions that I was running automatically when a short-distance attack started the battle instead. I'll publish this beta over this weekend if possible and will start with the release beta.9 to introduce what I consider the last base-features we need, which are items system, equipment and quests. For last, the beta.9 will probably take me a bit longer, the idea is to implement this features as external packages, yes, I will use these as example of how I will refactor ALL the current modules to make them work as standalone packages, using events and API specifications, so wish me luck and I'll keep you posted!

#### February 19, 2020:
FINALLY! Beta 7 is up and running! I still need to update the Demo and the Skeleton! But will be done in the next days! NPCs, enemies and path finder is available now, and though it still need a lot of work is working really good so far.

+ New architecture.
+ Upgrade Colyseus (0.x) and Phaser (3.x).
+ Improve registration error messages.
+ Add scene label in the database and the scene name in the game.
+ Add an option in the game config file to show/hide the scene label.
+ Add example animations (doors and river).
+ Implement non-player characters entity.
+ Implement collision between players.
+ Implement short distance attacks.
+ Implement respawn areas and enemies entity.

#### February 2, 2020:
Progress is been made! I will soon push a new video on the last features and fixes! Between the new features included in the beta.7 now we have pathfinder! It still can be improved but already you can use click-to-go. We also have enemies! And they will follow you to hit you using the pathfinder. There are other fixes for animations and NPC's behaviors. Will keep you posted soon!


#### [Looking for old news?](https://github.com/damian-pastorini/reldens/wiki/News-Archive)