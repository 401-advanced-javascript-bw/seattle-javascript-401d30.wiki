#### Namespaces

- Assign different endpoints or paths to minimize the number or resources and separate concerns within your app by introducing separation between communication channels.
- Default namespace is /.
- Each namespace emits a connection event that receives each Socket instance as a parameter.
- Call of function on server-side to create a custom namespace.

### Rooms

- define arbitrary channels that sockets can join and leave.
- call join to subscribe the socket to a channel.
- use to or in when broadcasting or emitting: `io.to('room').emit('event')`.
- call leave to leave a channel.
- sockets are identified by a random id which is used to automatically join a room.

### Disconnection

- upon disconnection, sockets leave all channels they were part of.
- `socket.io-redis` and `socket.io-emitter` are used to like implementing your own channel to send messages into the process.