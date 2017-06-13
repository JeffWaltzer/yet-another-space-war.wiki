# Test drive gamepad socket code.
Tests pass, but game is broken if gamepad plugged in. Gamepad socked disrupting keyboard socket, maybe?
Find out if player id cookie is set on gamepad socket request

* spike server: Remove user cookie code?  (needed for refresh page).
* client: When we open a new socket send a create player.
* server: On new socket wait for create player command.
* client: Attach socket to gamepad (keyboard?).
* server: Do not send redundant screen updates.
* client: Continue extracting out keyboard object.
* client: Don't automatically create keyboard player

# End to End tests

# Setup more colors for ships
