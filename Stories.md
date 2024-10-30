> # In Progress Stories

* Joystick input
    * Use joystick events api to pick up new joysticks.
      We did the polling loop wrong. The GamePad objects need to remember the DOM gamepads and we call through them.
    * Should we use gamepad id to route updates, instead of relying on position in navigator.getGamepads?
    * We need to mock the ServerConnection constructor.
        * https://jestjs.io/docs/jest-object#jestcreatemockfrommodulemodulename
    * Manual test
    * We don't handle websockets the same for keyboards and gamepads. Especially, the gamepad sockets are never used for a redraw, but they get all the data anyway. We have a mechanism for turning that off in the server.
    * Continue test driving polling. Next test is that we notice when we drop a gamepad.
    * Use window.Gamepad and window.setInterval methods (browser).
* Update packages for server
* Figure out how to run subsets of the tests.

# Notes
* Websocket fails with using a https secure connection.

* Try to get application on websocket open under test.
gamepad websockets ignore screen redraws, while keyboard websocket pays attention to them. Maybe split keyboard websocket into a command socket and a screen-update socket?

# To be worked on next Stories
* Handle flexible mapping for gamepad buttons and axes.
* Go "pew!" for bullets
* Go "vroom" for thrust
* Go "boom" when exploding
* Go "thunk" when shooting a rock
* Go "sizzle" when you hit the sun.
* (unprioritized) Get eslint.
* Refactor Gameboard lines 5-10 to make nil polygons testable
* Add testing for console message on error in run (console.log is not magic; mock as per usual)
* Remove mock for build_keyboard() and fake_keyboard in application.test.js
* Delete angular client

# To be considered Stories
* supply a way to turn off the keyboard if player only wants to use joystick
* support XBox controllers
* We also need to implement a ping handler  (Do we need this?)
 * [EngineIO protocol reference](https://github.com/socketio/engine.io-protocol#handshake)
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
