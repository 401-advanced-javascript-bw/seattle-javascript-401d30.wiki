## React Native

- React Native is like React, but it uses native components instead of web components as building blocks. So to understand the basic structure of a React Native app, you need to understand some of the basic React concepts, like JSX, components, `state`, and `props`.

- Most components can be customized when they are created, with different parameters. These creation parameters are called `props`.

- There are two types of data that control a component: `props` and `state`. `props` are set by the parent and they are fixed throughout the lifetime of a component. For data that is going to change, we have to use `state`.

- With React Native, you don't use a special language or syntax for defining styles. You just style your application using JavaScript. All of the core components accept a prop named `style`. The style names and [values](https://facebook.github.io/react-native/docs/colors) usually match how CSS works on the web, except names are written using camel casing.

- A component's height and width determine its size on the screen

- The simplest way to set the dimensions of a component is by adding a fixed `width` and `height` to style. All dimensions in React Native are unitless, and represent density-independent pixels.

- A component can specify the layout of its children using the flexbox algorithm. Flexbox is designed to provide a consistent layout on different screen sizes.

  You will normally use a combination of `flexDirection`, `alignItems`, and `justifyContent` to achieve the right layout.

  

  