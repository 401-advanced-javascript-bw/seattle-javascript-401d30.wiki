### React

- Make something that uses components and something that is fast.
- Diffing: taking the differences between virtual dom and real DOM, changing the real DOM with only the smallest differences.
- Virtual DOM is faster because all the changes you make happen in RAM, then final changes occur in the real DOM.
- Uses JSX (basically HTML).
- State: All the information a component needs to be able to interact with user. If not tied to user, there is no state.
- State-based rendering: 
  - this.setState( {property: value});
  - set state is async function, you can't assume that the state has been changed

#### Components

- An encapsulation of UI functionality (behavior in javascript, style in CSS, and structure in HTML).
- Components are classes (or functions - old school way).
- Every component must define a render method which must return JSX.
- Dummy components only render information
- Components communicate with one another using props (like argument to function).
- Every component keeps track of its own state. Once there is a change in state, it reacts and renders between virtual DOM and actual DOM.

#### Setup

- `npx create-react-app day26` installs everything you need for react app.
- `cd day26`
- `npm run start`

