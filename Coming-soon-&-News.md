## Coming soon!

#### Next release (4.0.0):
+ New architecture. **[**[WIP](https://github.com/damian-pastorini/reldens/wiki/New-architecture-specs "New architecture")**]**
+ Upgrade Colyseus (0.11.x) and Phaser (3.x). **[DONE]**
+ Improve registration error messages. **[DONE]**
+ Add scene label in the database and the scene name in the game.**[DONE]**
+ Add an option in the game config file to show/hide the scene label.**[DONE]**
+ Add example animations (doors and river).**[DONE]**
+ Implement non-player characters entity.**[WIP]**
+ Implement collision between players (almost done actually since collisions are already working).
+ Implement enemies entity.
+ Implement short distance attacks.

#### And following in 4.x:
+ Add forgot password feature.
+ Re-implement Facebook and Google login.

... and much more.

#### [Check our full Road Map here!](https://github.com/damian-pastorini/dwdgame/wiki/Road-Map "Road Map")

## News!

#### November 23, 2019:
If you like to try [V4 NPM Ready](https://github.com/damian-pastorini/reldens/tree/v4.0.0-npm-setup-v1), the you should try it with this test repo: [https://github.com/damian-pastorini/reldens-game-test](https://github.com/damian-pastorini/reldens-game-test). Though progress has been slow over this month, a lot of optimizations and changes were been applied. I'm trying to focus on the events to get the features working an much better way.

#### November 1, 2019:
Finally I've got some amazing help! Thanks [@Seiyria](https://github.com/seiyria) for your time! Now: all the latest updates were merged into the [NPM branch](https://github.com/damian-pastorini/reldens/tree/v4.0.0-npm-setup-v1) as from this day I'll only focus on clean up the architecture. The final structure is still been decided but considering the events implementation I would even probably extract all the example code, configurations and assets into a new repository. So this is going to be a huge change, also the code quality will be improved a lot. The good part is that the branch is going to always work, I don't have the minimal intention of push something that would break the current functionality. Please be patient, it will worth it! 😄 

#### October 30, 2019:
Some time without pushing any updates here, so: A LOT of improvements has been pushed in the different branches that have PRs opened about to be merged in the v4.0.0 branch. I'm focused on get the project NPM ready (getting some help to review that implementation), but also adding new features and keep adding stuff with the mind that it has to work as well when it gets merged in the NPM branch. As soon that's ready I'll update the documentation include some videos and examples.

#### October 13, 2019:
I'm doing some work in parallel, in between I decide and finish with the NPM implementation [v4.0.0-npm-setup-v1](https://github.com/damian-pastorini/reldens/tree/v4.0.0-npm-setup-v1), I've started to do some small progress on the other pending features. This way we will keep up on the new features without getting behind because the code structure modifications for NPM which are slower and have small impact on the platform features itself. So the last updates in the v4 branch are now the tilesets animations (river is moving 😄). The next feature will be the doors example, along with the NPC's implementation since both will be implemented as "objects with actions on collision", but for this I'm also thinking on implement a new button/controller (like space bar OR click while you are in the "action area"), to run the action.

#### October 2, 2019:
A lot of fixes were already applied in V4! Chat is now a fully loaded feature. Between the next steps I'll change the pending configurable hard-coded values and implement the custom events and callbacks. I'm closer than ever to finish with this version and move on the new features!

#### [Looking for old news?](https://github.com/damian-pastorini/reldens/wiki/News-Archive)