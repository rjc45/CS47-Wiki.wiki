# Base Components

## View

Fundamental component for building a user interface.

`import { View } from 'react-native';`

`<View style={{backgroundColor: 'blue'}}> </View>`

## Text

Component for displaying text.

`import { Text } from 'react-native';`

`<Text style={{fontSize: 20}}> Some text here </Text>`

## Image

`import { Image } from 'react-native';`

Local files: `<Image source={require('../Images/image1.png')}/>`

Other hosted files: `<Image source={{uri: 'https://reactnative.dev/img/tiny_logo.png'}}/>`

## Stylesheet

```
import { StyleSheet } from 'react-native';

<View style={styles.container}> </View>

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 24,
  },
});
```

# Action/Interaction Components

## TextInput

`import { TextInput } from 'react-native';`

```
const UselessTextInput = () => {
  const [text, onChangeText] = React.useState("Useless Text");

  return (
    <TextInput
      style={styles.input}
      onChangeText={onChangeText}
      value={text}
    />
  );
};
```

## Button

`import { Button } from 'react-native';`

```
<Button
  onPress={() => Alert.alert('pressed')}
  title="Learn More"
  color="#841584"
  accessibilityLabel="Learn more about this purple button"
/>
```

Based on default iOS and Android styling of buttons, with the only customization being color

## Pressable

`import { Pressable } from 'react-native';`

```
<Pressable onPress={() => Alert.alert('pressed')}>
  <Text>I'm pressable!</Text>
</Pressable>
```

## Button vs. Pressable

TLDR; Buttons are styled based on default iOS/Android styling, Pressables can have a lot more customizability on styling and have more flexibility for press interactions.

# Viewing Data

## Flatlist

`import { Flatlist } from 'react-native';`

```
const DATA = [
  {
    id: 'bd7acbea-c1b1-46c2-aed5-3ad53abb28ba',
    title: 'First Item',
  },
  {
    id: '3ac68afc-c605-48d3-a4f8-fbd91aa97f63',
    title: 'Second Item',
  },
];

const Item = ({ title }) => (
  <View style={styles.item}>
    <Text style={styles.title}>{title}</Text>
  </View>
);

const App = () => {
  const renderItem = ({ item }) => (
    <Item title={item.title} />
  );

  return (
    <FlatList
      data={DATA}
      renderItem={renderItem}
      keyExtractor={item => item.id}
    />
  );
}
```

Will throw an error if there is no `keyExtractor` property passed in, which can be solved in the following ways:
* Add an id field to your data - `keyExtractor={item => item.id}`
* Use the index - `keyExtractor={(item, index) => index.toString()}`

## SectionList

`import { SectionList } from 'react-native';`

```
const DATA = [
  {
    title: "Main dishes",
    data: ["Pizza", "Burger", "Risotto"]
  },
  {
    title: "Sides",
    data: ["French Fries", "Onion Rings", "Fried Shrimps"]
  },
];

const Item = ({ title }) => (
  <View style={styles.item}>
    <Text style={styles.title}>{title}</Text>
  </View>
);

const App = () => (
  <SectionList
    sections={DATA}
    keyExtractor={(item, index) => item + index}
    renderItem={({ item }) => <Item title={item} />}
    renderSectionHeader={({ section: { title } }) => (
      <Text style={styles.header}>{title}</Text>
    )}
  />
);
```

## Flatlist vs. SectionList

For most use cases, either works fine

* SectionList has section headers that you can add in (look at their example in the docs)

* FlatList can be horizontal or vertical

# Other Useful Components (although less common)

## ImageBackground

`import { ImageBackground } from 'react-native';`

```
<ImageBackground source={image} resizeMode="cover" style={styles.image}>
  <Text style={styles.text}>Inside</Text>
</ImageBackground>
```

## SafeAreaView

iOS only - automatically sets margins on top and bottom to avoid the camera notch and bottom swipe gesture bar

`import { SafeAreaView } from 'react-native';`

```
const App = () => {
  return (
    <SafeAreaView style={styles.container}>
      <Text style={styles.text}>Page content</Text>
    </SafeAreaView>
  );
}
```

## ActivityIndicator

Indicator for loading - useful for displaying that asynchronous functions are still running and the app is not broken

`import { ActivityIndicator } from 'react-native';`

`<ActivityIndicator size="small" color="#0000ff" />`

## Dimensions

Useful for styling - can get the dimensions for the current device the app is running on

```
import { Dimensions } from 'react-native';
const windowWidth = Dimensions.get('window').width;
const windowHeight = Dimensions.get('window').height;
```

## KeyboardAvoidingView

Automatically moves views out of the way of the Keyboard

`import { KeyboardAvoidingView } from 'react-native;`

`Keyboard.dismiss()`

