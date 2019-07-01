//component file

import React from 'react';
import {connect} from 'react-redux'; //connect is a curried function

class Name extends React.Component {
  render(){
    return(
      //since we only have one reducer, we don't have to specify which reducer
    <h2>My name is{this.props.name} </h2>
    )
  }
}

//this function lets you get values from the store
const mapStoreStateToProps = state => ({
  //every key you return will become a new prop
  name:state.name,
});

//this function lets you dispatch actions
const mapDispatchToProps = () =>{
  
}

//curried arguments
export default connect(mapStoreStateToProps, mapDispatchToProps)(Name);