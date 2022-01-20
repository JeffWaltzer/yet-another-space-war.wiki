# In Progress Stories
* Add test that pipe gets called by yasw_server#on_open.
* Finish cleaning up game_data_spec (un-comment stuff)
* Maybe move test(s) for static file handling out of game_data_spec and into static_file_spec
* Inspect yasw_server original tests vs. current ones for test coverage.
* Review yasw_server and specs for coherence and clarity.

### Make server tests pass without client code present
* Steps 
  * Restore game.html file
  * Remove network stack from specs
  * Remove game.html file and debug
* Need to get filesystem mocks working properly. See spec/obj/game_data_spec.js:137
* yasw_server.js:119 mock fs.createReadStream and readStream methods.
* In  order to test, public/ must be empty.
* First try failed mysteriously; proceed in baby steps.
* Check for multiple server instantiations. Does introducing FS mocks cause this?
# To be worked on next Stories
* Figure out how to implement 'When deploying, copy the build directory to the public directory.'
* Write React client
* Figure out client selection mechanism. 
* Figure out mechanism for releasing client code to server.
* Remove server startup message from test output
  (Inject stdout into yasw_server.create; use a dummy for tests)

# To be considered Stories
* get angularjs unit tests running again.
* Move documentation out of old wiki
* The game can be deployed to a production server.
* The user can see a list of high scores
* Accelerating a ship burns fuel.
* The user can see his current fuel level.
* When there is no fuel left in a ship, the user cannot accelerate.
* The user can put up shields which will prevent bullets and other objects from hitting their ships.
* When shields are up, they burn fuel
* If a ship is out of fuel, it cannot put up shields.
* The user can refuel (base of some sort?)
* There can be computer-controlled ships for opponents
* The user has a specified number of lives.
* The user can specify the victory conditions when they create a game. (last standing, specified # of kills, capture the flag)
* There can be goal points (specific locations) for capture the flag.
* The user can sign up (specify username, name, password)
* The user can see a list of other users
* User can log in (session)
* User can chat with other users
* User can see games
* User can create a game
* Bounce off edge of Universe
* Replace CoffeeScript tests with generated JS code (review and clean)
* Extract PhysicsState from ScreenObject
* Integrate PhysicsState with physics model.
* Extract out physics model
* Update to ES6 syntax
* Multiple button mappings (e.g., two fire buttons)
* Preserve players scores on browser redraw.
* Configurable button mappings UI.
* Begin disentangling sockets from players (players still have a command socket, but there's a separate screen update socket).
* End to End tests
* spike n-body physics
* Move keycode constants from client/ship_command.js to somewhere global.
* Sounds

# Done stories
* Sun has gravity
* The user can see his ship
* The user can rotate his ship
* The user can accelerate his ship (thrust)
* The user can see other elements of the gamefield (sun, planets, etc.)
* The user can see other users' ships.
* The user can join a game
* The user can fire photon torpedoes from his ship
* When a torpedo hits a ship it is destroyed or damaged
* The user gets points for destroying other users' ships.
* The gamefield can contain other objects (asteroids, etc)
* Multiple users can play at once.
* A ship shows a jet when thrusting.
* When a new controller is plugged into a client, a new user is created.
* Per-controller bindings can be set up.
* Update the [[ServerDataFormat]] wiki page to match current communication protocol.
* Add README and license files
* Console log when server is up.
* Get server tests running

# Needs tests
* The screen will update at a rate of at least 20 FPS
* There can be at least 5 users per game
* There can be at least 100 games
