## Coming soon!

#### Next release (1.2.7):
+ Modifications to easily work in multiple environments (had to change the config files to make them work with Heroku). **[DONE]**.
+ Included the "dist" folder in GIT. **[DONE]**.
+ Server collisions fix to perfectly match game graphics. **[DONE]**.
+ Colyseus upgrade to v0.10.x. **[WORK IN PROGRESS]**.
+ Basic game layout modifications to work cross-resolutions (the current example is a fixed size and the movement buttons are miss placed).
+ Game Chat - General, by room, and private messages.

#### [Check our full Road Map here!](https://github.com/damian-pastorini/dwdgame/wiki/Road-Map "Road Map")

## News!

#### June 14, 2019:
Ok, hold on for a bit please Colyseus upgrade will take some time, the client side changed a lot. Work in progress...

#### June 13, 2019:
Quick update, maps limits were wrong and the town map JSON file had some wrong transparent objects as well, that said... one issue less! 😄 Now it's time to upgrade Colyseus!

#### June 12, 2019:
Slowly but surely I've started to push some changes into the next release branch. The main issue with the server collisions on the server seems to be with the maps borders (work in progress), and in the default map (town), the tree on the left seems to have two extra points of collision at the top (by now, I think the layers in the map JSON are the problem), I will give if a few tries on it but if I can't getting fixed easily I'll move on to get the last Colyseus update and push the new release.

#### June 4, 2019:
Training myself on ES6 and TS to upgrade the project, the new version release is quite delayed by now but it's still ongoing hope to get it soon.

#### May 10, 2019:
Back from holidays, moved to Spain, a lot of personal stuff kept me busy to continue with the project but now I'm looking to get back on track.

#### April 19, 2019:
Work in progress related to the demo server (still giving some lag issues).
Applied some modifications for easier environment deployments.
Check the last updates in the [version branch 1.2.7](https://github.com/damian-pastorini/reldens/tree/1.2.7).
Holidays starting next week so I'll see you on my return next month!

#### April 11, 2019:
We are preparing to make this project real! I'm working on the new image and website which are [coming soon](https://www.dwdeveloper.com/reldens/ "Reldens - Coming soon!").
The first demo for our current version 1.2.6 is available in [dev.reldens.com](https://dev.reldens.com/ "dev.reldens.com"), unfortunately it seems to be quite unstable and the lag is making the movement really bad, so I need to work in a better server (since that's a really basic one, and I'm guessing that's the main deal), and also start to work on the data optimization. For now, if you get an application error, please just re-try, it will work eventually.

#### March 31, 2019:
After a considerable time I'm really happy to release v1.2.6!
This release includes the game-world implementation on the server to avoid possible client-hacks, which is a huge deal on multi-player games. So far the collisions implementation still needs some work to perfectly match the game graphics, but I'm hopping to make it better for the next release.
From now on the plan is to get the new versions done faster than this one!

#### March 27, 2019:
So far it's been hard to make the change rooms work properly now that we have the P2.World involved since for example I need to remove the players body when they leave the room, between other things. Also, I've had to update the maps JSON to properly work in the P2.World, and now I think I need to update some data in the sample DB dump (for example the scenes return points).
I'm including all my updates in the v1.2.6rc branch, I'm looking to fix the change scene as soon as possible.

#### March 8, 2019:
Close to launch 1.2.6, you will find a new RC branch. Note the client prediction part will be a future feature and for now we will only have the server side movement to avoid hacks. The biggest pending modification that's keeping the branch to be merged is to make the scene change happen on the server, and for last some minor modifications to fix the current test maps.

#### Feb 19, 2019:
Preparing a Vagrant VM ready to run the project (considering I've broke my environment after update the Node version, and also because there are a lot of updates on Phaser and Colyseus).

#### Feb 13, 2019:
I've been a bit short on time to continue with the project (considering it's free), but for sure I'll continue with it over the next months, so keep in touch!
