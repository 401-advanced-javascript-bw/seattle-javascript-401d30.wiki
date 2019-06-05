### socket.io

- TCP -> WebSockets -> Socket.io
- Real Time (keeping communication open so that communicating is faster.. but more expensive)
- enables real-time bidirectional event-based communication.
- Works on every platform, browser or device.
- Build on top of WebSockets API and Node.js
- Artillery.io: lets you test and see how many users you can host before your app crashes
- `socketIO.of` creates a subsection of the server ( a route for more control)

#### WebSocket vs Socket.io

WebSocket: communication protocol providing bidirectional communication between client and server over TCP connection.

- Remains open all the time to allow real-time data transfer
- Provides full duplex communication
- Removes overhead and reduce complexity

Socket.IO: Library that enables real-time full duplex communication between client and web servers.

- Uses WebSocket protocol to provide interface.
- Divided into two parts:
  - Client Side: Library that runs in the browser
  - Server Side : Library for Node.js
- Works on all platform, server or device
- Automatically upgrades requirement to WebSocket if needed.
- IO works on work-based events.
- Handle all degradation of technical alternaties to get full duplex communication in real time.
- Handles various support level and inconsistencies from browser.
- Gives additional feature room support for basic publish infrastructure and thinks like automatic reconnect

Overall differences:

- WS provides connection over TCP while Socket.io is a library to abstarct the WebSocket connections.
- WS doesn't have fallback options.
- WS is technology while Socket.io is library for WebSockets.



#### Object Oriented Programming

- 4 pillars: support the SOLID principles
  - Abstraction
  - Encapsulation: 
    - Verb: Take an entity and put it in a container, the act of creaitng the container
    - Noun: Talking about the container itself
    - supports single responsibility principle
  - Inheritance
  - Polymorphism

#### Load Testing

- Not test driven development
- Major goal is to break the server then examine why and how it broke

#### Things to know:

- Response Time: time between sending request and getting response back
- Latency Time: time between sending request and start processing (10 ms for industry standard)
- RPS (Requests per second): how many requests before it breaks (1k rps for industry standard for basic CRUD requests)
- Scenario -> flow -> phase
  - Scenario: create account, buy product, play a game, etc.
  - Flow: specific step to perform action (get, post, get…)
  - Phase: composed of duration, rps, scenario, how many rps you'll get at a certain time

```javascript
//server.js
const socketIO = require('socket.io')(3000)

const SPEAK_EVENT = 'speak';
const RECEIVED_EVENT = 'received';

socketIO.on('connection,' socket => {
            console.log('new socket connected', socket.id);
socket.on(SPEACK_EVENT, payload => {
  	console.log(payload);
  socket.broadcast.emit(RECEIVED_EVENT, {id:socket.id, payload});
	});
});
```

```javascript
//client.js
const socketIOClient = require('socket.io-client');
const SERVER_URL = 'http://localhost:3000';
const TIMEOUT_BETWEEN_MESSAGES = 1000;
const SPEAK_EVENT = 'speak';

const socket = socketIOCLIENT.connet('SERVER_URL');

setInterval(() => {
  socket.emit(SPEAK_EVENT, 'kali is cute');
},TIMEOUT_BETWEEN_MESSAGES);
```

```javascript
//logger-client.js
const socketIOClient = require('socket.io-client');
const SERVER_URL = 'http://localhost:3000';
const RECEIVED_EVENT = 'received';
const socket = socketIOClient.connect(SERVER_URL);

socket.on(RECEIVED, payload) => {
  console.log(payload);
}
```

