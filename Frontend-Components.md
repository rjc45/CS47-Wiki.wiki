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

`import { StyleSheet } from 'react-native';`

`<View style={styles.container}> </View>`

`const styles = StyleSheet.create({`

> `container: {`

> > `flex: 1,`

> > `padding: 24,`

> `},`

`});`

# Action/Interaction Components

## TextInput

## Button

## Pressable

# Viewing Data

## Flatlist

## SectionList

# Other Useful Components (although less common)

## ImageBackground

## SafeAreaView

## ActivityIndicator

## Dimensions

## KeyboardAvoidingView