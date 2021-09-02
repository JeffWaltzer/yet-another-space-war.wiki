Here are the [[Stories To Be Implemented|Stories]]

Here are the [[Installation Instructions|InstallationInstructions]]

Here is the [[Data Format Sent By The Server|ServerDataFormat]]

Here is the [[Gamepad Editor Design|GamepadEditorDesign]]

ToDo: (debug path) Write a toy client that just connects and dumps the initial screen

Chrome and Wireshark both show the websocket as being opened, but no data flowing after that, even when the user hits keys and the client swears it's sending commands.
The server-side on('connection') callback isn't getting called.
Working hypothesis: Things would be fine if that darn callback got hit.
