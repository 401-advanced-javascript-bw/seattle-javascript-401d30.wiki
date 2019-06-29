### Socket.io and React

- Import and construct: 

  - `npm i socket.io`
  - `const io = require('socket.io')();`

- Emit `subscribeToTimer` event to the server and feed back results of the timer event to the consuming code.

  ```
  function subscribeToTimer(interval, cb) {
  } export { subscribeToTimer }
  ```

