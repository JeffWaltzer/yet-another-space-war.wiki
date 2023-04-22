# In Progress Stories
* Keyboard input sees web-socket close itself.
 * Appears to be because engine.io wants a response to its initial ping
 * We need to send "3probe" (just barely possible it's "2probe") back.
 * We _might_ need to implement a "ping" handler; the websocket spec says we have to reply to pings. The server is not required to send pings, and may not be. If it's not sending them, then we're fine. Perhaps if we are, we should look into turning it off on the servier.
# To be worked on next Stories
* Keyboard input - We need to review the descriptions for the failing specs
* Update packages
* Joystick input

# To be considered Stories
* Finish extracting as much code as possible from index.js and get it under test
* Update to ES6 syntax
* Separate clients into separate projects.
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
* There can be 'AI' controlled ships for opponents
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
* Extract PhysicsState from ScreenObject
* Integrate PhysicsState with physics model.
* Extract out physics model
* Multiple button mappings (e.g., two fire buttons)
* Configurable button mappings UI.
* Begin disentangling sockets from players (players still have a command socket, but there's a separate screen update socket).
* End to End tests
* spike n-body physics
* Move keycode constants from client/ship_command.js to somewhere global.
* Sounds

#BUG 
* Preserve players scores on browser redraw.

# Needs tests
* The screen will update at a rate of at least 20 FPS
* There can be at least 5 users per game
* There can be at least 100 games
