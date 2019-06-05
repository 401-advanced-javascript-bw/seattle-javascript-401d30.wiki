### TCP

- Transmission Control Protocol

- HTTP(application layer) is text over TCP (transport layer)

- Works together with IP(Internet Protocol)

  - IP deals with addressing and forwarding data packets from source to dstination
  - TCP manage reliability of transmission.

- Function of TCP is to control the transfer of data in a reliable way.

- TCP is lower level so we send data as buffers.

- DigitalOcean deploys apps with TCP more easily.

- ```javascript
  //client.js in charge of making socket
  
  const net = require('net'); //allows you to use TCP
  const socket = new net.Socket(); //socket is connection between client and server/ doorway for many files
  
  //opening up connection to listen for communications. Client only has to connect and listen. should use process.env.PORT
  socket.connect(port:3000, 'localhost', () => {}); listen for communications
  
  const events = [];
  
  const EVENT_TIMEOUT = 1000;
  
  setInterval(()=>{
    //send events to everyone connected to socket
    const randomIndex = Math.floor(Math.random() * events.length);
    const randomIndex = events[randomIndex];
    //event being sent to server message format: "TYPE:payload"
    socket.write(`${randomEvent}: just happened!`)
  }, EVENT_TIMEOUT);
  
  socket.on('close', () => {
    console.log('connection closed');
  })
  
  ```

  ```javascript
  //server.js creating the server now, in charge of listening to connections
  const net = require('net');
  const PORT = 3000; //should use process.env.PORT
  const server = net.createServer();
  
  server.listen(PORT, (socket) =>{
    console.log(`Server has been created on port ${PORT}`);
  })
  const socketPool = {};
  
   //only respond to these commands!!!
    const allowedCommands = ['CREATE','UPDATE','READ','HORROR'];
  
  const handleEventFromSocket = (buffer => {
    const eventRawText = buffer.toString().trim();
    const [eventType,eventPayload] = eventText.split(':');
    
    if(allowedCommands.includes(eventType)){
      //broadcast events to every socket that's connect. Later you can send events to sockets that are interested in a certain type.
      const messageToSocket = {eventType, eventPayload};
      for(let socket in socketPool){
        socketPool[socketIndex].write(JSON.stringify(messageToSocket));
      }
    } else{
      console.log('ignore')
    }
   
  })
  
  server.on('connection', socket => {
    //event is placed on socket
    console.log('server just got a new socket')
    
    const socketId = Math.random();
    socketPool[socketId] = socket;
    
    //things to be done when new connection made
    //in closure, scope is closed withing function and things can still be accessed
    socket.on('data', (buffer) => {
     return handleEventFromSocket(buffer);
    });
    
    socket.on('close', () => {
      delete socketPool[socketId];
    })
  });
  ```

  