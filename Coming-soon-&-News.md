## Coming soon!

#### Next release (3.0.0):
+ Code re-factorization. A good re-factorization in which we will try to make a better clean integration for Colyseus + Phaser, and also we will try to fix all the @TODO's marked over time. **[DONE]**.
+ Improve graphics and fix animation issue. **[WORK IN PROGRESS]**.
+ Basic game layout modifications to work cross-resolutions (the current example is a fixed size and the movement buttons are miss placed). **[DONE]**.
+ Game Chat - General, by room, and private messages. **[DONE]**.
+ Phaser 3 upgrade to last version. **[DONE]**.

#### [Check our full Road Map here!](https://github.com/damian-pastorini/dwdgame/wiki/Road-Map "Road Map")

## News!

#### July 12, 2019:
Chat feature was implemented in v3, so the only pending task before this huge release is the new graphics set! Only one to go!

#### July 3, 2019:
With the last modifications I've got fixed a lot of the TODO's for now just keep the ones related to future features.
There's a new GameClient class and the IU inside the game is now under Phaser DOM so the objects get the same behavior as the game box. You can give it a try if you get the v3.0.0 branch.

#### June 30, 2019:
Since the code modifications I'm making on the client are considerable mayor and making it incompatible with previous version I'm considering to release it as first version 3.0.0. But for that I'll include the new assets which will probably be the finals.

#### June 19, 2019:
Fixed the P2world body issues, last version seems to be working really good, hope you like it and hope not to find anymore issues like the last one. In the next release I'll focus on get some code improvements and start to put new features.

#### June 18, 2019:
Found an issue on rooms change with the bodies index 😞, the modifications in progress will fix it.

#### June 17, 2019:
Now it's working! 😄 give it a try! https://reldens.herokuapp.com/

#### June 16, 2019:
*** Alright! Colyseus 0.10.x upgrade complete and ALMOST 😛 working! Just saw an issue on the second client connection not seeing the first client. Is too late now 😴 so I'll fix it tomorrow 😄.

#### June 16, 2019:
Alright! Colyseus 0.10.x upgrade complete and working! Additionally Since that's a big change and the project is having real progress from now on I've decided so follow up on SEMVER guidelines and moved to version 2.x.

#### June 14, 2019:
Ok, hold on for a bit please Colyseus upgrade will take some time, the client side changed a lot. Work in progress...

#### June 13, 2019:
Quick update, maps limits were wrong and the town map JSON file had some wrong transparent objects as well, that said... one issue less! 😄 Now it's time to upgrade Colyseus!

#### June 12, 2019:
Slowly but surely I've started to push some changes into the next release branch. The main issue with the server collisions on the server seems to be with the maps borders (work in progress), and in the default map (town), the tree on the left seems to have two extra points of collision at the top (by now, I think the layers in the map JSON are the problem), I will give if a few tries on it but if I can't getting fixed easily I'll move on to get the last Colyseus update and push the new release.

#### June 4, 2019:
Training myself on ES6 and TS to upgrade the project, the new version release is quite delayed by now but it's still ongoing hope to get it soon.
#### [Looking for old news?](https://github.com/damian-pastorini/reldens/wiki/News-Archive)