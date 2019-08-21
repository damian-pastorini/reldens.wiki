Note: this backlog will be implemented over the releases.

### Small features and improvements:

* Add loading image after login and registration.
* Add forgot password feature.
* Add scene label in the database and the scene name in the game, and an option in the game config file to show/hide the scene label.
* Add example animations (doors and river).
* Add scenes music.
* Add environmental sound.
* Upgrade Colyseus to last version.
* Upgrade Phaser to last version.

### Code modifications and known issues:

* Modify code structure, rename "objects" folder to "modules" and create sub-folders for more visible code type.
* Create new classes and split the current ones to get decoupled functionalities: data entities, user interface handler, etc.
* Replace Promises by async/await to clean up the code and avoid Promises callbacks hell.
