### ToDo
- Extract PhysicsState from ScreenObject
- Integrate PhysicsState with physics model.
- Extract out physics model
- Update to ES6 syntax
- Multiple button mappings (e.g., two fire buttons)
- Preserve players scores on browser redraw.
- Configurable button mappings UI.
- Begin disentangling sockets from players (players still have a command socket, but there's a separate screen update socket).
- End to End tests
- spike n-body physics
- Move keycode constants from client/ship_command.js to somewhere global.
- Sounds

### Gamepad GUI
- Help message to guide the user. (Div?)
- Close widget
- List of gamepads, with button bindings for each
- Click on a binding to select it, then press a button on the gamepad to re-bind.
- If you press a button on a different gamepad, the gamepad's row is flashed red (fart noise?)
- If you select a different binding, or close the gamepad editor, without pressing a gamepad button, the original binding (if any) is unchanged.