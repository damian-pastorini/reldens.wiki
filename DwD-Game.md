# Coming soon

### Multi Colyseus rooms
In the current implementation v.1.2.1 we are using a single Colyseus Room for every player that connects to the game.
Once we release the multiple Colyseus Rooms implementation each Phaser scene will be handled by (for now), a single Colyseus room. 
This will improve performances since we will only need to broadcast information for the players in each Room/Scene, instead of filter the full players list for each scene.
In order to make the new implementation works we will use a single initial room for login the players and then assign them to the proper saved scene in each player state.

### Scenes information from the DB
In the current implementation the Phase scenes are encoded by creating a custom class for each Scene + the map image file + the map JSON file.
This will be replaced by a single class that will dynamically load the scene information from the DB.