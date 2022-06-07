# Syntax Differences

## Functional Component
```
import React from 'react';
import { View, Text } from 'react-native';

const Home = () => {
  return <View> <Text> Home </Text> </View>;
};
```

## Class Component
```
import React, { Component } from 'react';
import { View, Text } from 'react-native';

class Home extends Component {
 render() {
   return <View> <Text> Home </Text> </View>;
 }
}
```