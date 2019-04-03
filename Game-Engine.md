### Server.Js

Start and listens for incoming connections

**Parameters:**

| Name          | Type          | Description |
| ------------- |:-------------:| -------------------------------------------:|
| serverID| Number | Identifies the server.|
| port | Number | The port the server listens for connections on.|

**Variables:**

| Name          | Type          | Description |
| ------------- |:-------------:| -------------------------------------------:|
| server | Socket.IO | IO socket|
| eh | EventHandler | Eventhandler instance that sets up listeners and broadcasts events.|
| nm | NetworkManager | NetworkManager handles the transmitting and receiving of packets to and from the clients.|

**Functions:**

| Name          | Type          | Description |
| ------------- |:-------------:| -------------------------------------------:|
| start() | void | Starts the server listening on it's port.
| playerConnected(socket) | void | Registers a new connection and broadcasts the event. |
| playerDisconnected(socket) | void | Broadcasts player has disconnected. |




