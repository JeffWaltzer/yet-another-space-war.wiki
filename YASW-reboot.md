# 10 August 2021

* client and server both run without complaint
* client shows a blank space field
* client attempts to establish a websocket; unclear whether it succeeds
* client never receives anything over the websocket
* server on_new_socket callback is never hit

### Plan:
Spike a minimal websocket client/server pair. Use the spike client to test the real server.

### ToDo:
fix package.json in client and server to specify version numbers.

### Notes
Use react-create-app to create real client.
