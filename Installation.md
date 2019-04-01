## Local files

- Change the port configuration file as you need: ./server/config:
```json
{
    "port": "8080",
    "colyseus_monitor": true
}
```
- Then run the following commands:
```
$ git clone git@github.com:damian-pastorini/dwdgame.git
$ cd dwdgame
$ mkdir dist
$ npm install
$ npm start
```

The project runs on localhost or any domain that points to the server and the proper port.

## Database

Server configuration samples:

/server/config/database.json
```json
{
    "host": "localhost",
    "user": "root",
    "password": "root",
    "database": "database_name"
}
```

/server/config/database_pool.json
```json
{
    "host": "localhost",
    "user": "root",
    "password": "root",
    "database": "database_name",
    "connectionLimit": 10
}
```

### Users Entity

This is the basic entity for users. In future implementations this will be related to multiple players creation by user.

##### Table creation:

```mysql
CREATE TABLE `users` (
    `id` INT(10) UNSIGNED NOT NULL AUTO_INCREMENT,
    `email` VARCHAR(255) NOT NULL,
    `username` VARCHAR(255) NOT NULL,
    `password` VARCHAR(255) NOT NULL,
    `role_id` INT(10) UNSIGNED NOT NULL,
    `status` INT(10) UNSIGNED NOT NULL,
    `state` TEXT NOT NULL,
    PRIMARY KEY (`id`),
    UNIQUE INDEX `email` (`email`),
    UNIQUE INDEX `username` (`username`)
)
ENGINE=InnoDB;
```

### Scenes Entity

This entity is related to scenes creation from the administration panel (future feature not implemented yet).

##### Table creation:

```mysql
CREATE TABLE `scenes` (
	`id` INT(11) NOT NULL AUTO_INCREMENT,
	`name` VARCHAR(255) NOT NULL,
	`scene_map` VARCHAR(255) NOT NULL COMMENT 'The map JSON file name.',
	`image` VARCHAR(255) NOT NULL,
	`collisions` VARCHAR(255) NOT NULL COMMENT 'Collisions in JSON format.',
	`layers` VARCHAR(255) NOT NULL COMMENT 'Layers data in JSON format.',
	`return_positions` VARCHAR(255) NOT NULL COMMENT 'Return positions in JSON format.',
	PRIMARY KEY (`id`),
	UNIQUE INDEX `key` (`key`)
)
ENGINE=InnoDB
;
```

Here's the INSERT to create the example scenes:
```mysql
INSERT INTO `scenes` (`id`, `name`, `scene_map`, `image`, `collisions`, `layers`, `return_positions`) VALUES
	(1, 'Town', 'town', 'town', '[{"L":6,"C":"btw","A":0,"B":1021},{"L":7,"C":"btw","A":105,"B":110},{"L":7,"C":"btw","A":125,"B":130},{"L":7,"C":"btw","A":145,"B":150},{"L":7,"C":"btw","A":165,"B":170},{"L":7,"C":"btw","A":207,"B":207},{"L":7,"C":"btw","A":226,"B":228},{"L":7,"C":"btw","A":245,"B":249},{"L":7,"C":"btw","A":264,"B":270},{"L":7,"C":"btw","A":284,"B":290},{"L":7,"C":"btw","A":304,"B":310},{"L":7,"C":"btw","A":324,"B":330},{"L":7,"C":"btw","A":344,"B":350},{"L":7,"C":"btw","A":1661,"B":1663},{"L":8,"C":"btw","A":5,"B":25},{"L":9,"C":"btw","A":213,"B":215},{"L":9,"C":"btw","A":233,"B":256},{"L":9,"C":"btw","A":273,"B":296}]', '{"collider":[6,8,9],"main":7,"change_points":[{"i":167,"n":"House_1"},{"i":168,"n":"House_1"},{"i":367,"n":"House_2"}]}', '[{"P":"House_1","X":224,"Y":280,"D":"down","De":1},{"P":"House_2","X":657,"Y":494,"D":"down"}]'),
	(2, 'House_1', 'house-1', 'house', '[{"L":1,"C":"btw","A":0,"B":100},{"L":2,"C":"exc","A":[-1, 67, 68, 69]}]', '{"collider":[2,3],"main":1,"change_points":[{"i":2684354609,"n":"Town"}],"animations":[2]}', '[{"X":256,"Y":352,"D":"up","De":1}]'),
	(3, 'House_2', 'house-2', 'house', '[{"L":1,"C":"exc","A":[-1]},{"L":2,"C":"exc","A":[-1,117,118,146,147]}]', '{"collider":[2],"main":1,"change_points":[{"i":2684354609,"n":"Town"}],"animations":[2]}', '[{"X":256,"Y":384,"D":"up","De":1}]');
```

The user.state should be:
```mysql
UPDATE users set state = '{"scene":"Town","x":"511.99","y":"450.94","dir":"down"}' WHERE username = '[YOUR-USERNAME-HERE]';
```

##### Fields description:

In the scenes entity, the scene_map field will be the json file for the exported tiled map.

Collisions JSON sample:

For:
```javascript
this.layers[6].setCollisionBetween(0, 1021);
this.layers[7].setCollisionBetween(105, 110);
this.layers[2].setCollisionByExclusion([-1, 67, 68, 69]);
``` 

We will have:
```json
[
    {"L":6, "C":"btw", "A":0, "B":1021},
    {"L":7, "C":"btw", "A":105, "B":110},
    {"L":2, "C":"exc", "A":[-1, 67, 68, 69]}
]
```

Layers collider, change points configuration and titleset animations:
For example:
```javascript
    create()
    {
        super.create(share.MAP_HOUSE_1, share.IMAGE_HOUSE, true);
        this.registerTilesetAnimation(this.layers[2]);
    }
```
And then:
```javascript
        this.physics.add.collider(player, this.layers[6]);
        this.physics.add.collider(player, this.layers[8]);
        this.physics.add.collider(player, this.layers[9]);
        this.physics.add.collider(player, this.layers[7], (sprite, tile) => {
            if (tile.index === 167) {
                this.nextSceneKey = share.HOUSE_1;
                this.onChangeScene();
            } else if (tile.index === 1661 || tile.index === 1662) {
                this.nextSceneKey = share.HOUSE_2;
                this.onChangeScene();
            }
        });
``` 

Will be:
```json
{
    "animation":[2],
    "collider":[6,8,9],
    "main":7,
    "change_points":
    [
        {"i":167, "n":"other_scene_key_1"},
        {"i":1661, "n":"other_scene_key_2"},
        {"i":1662, "n":"other_scene_key_2"}
    ]
}
```

The return positions are for scenes with multiple starting points.
For example:
```javascript
if (data === share.HOUSE_1 || Object.getOwnPropertyNames(data).length === 0){
    return { x: 225, y: 280, direction: share.DOWN };
} else if(data === share.HOUSE_2){
    return { x: 655, y: 470, direction: share.DOWN };
}
```

Will be:
```json
[
    {"P":"other_scene_key_1", "X":225, "Y":280, "D":1},
    {"P":"other_scene_key_2", "X":655, "Y":470, "D":0}
]
```
Note: the D=1, is to specified the default initial position.


