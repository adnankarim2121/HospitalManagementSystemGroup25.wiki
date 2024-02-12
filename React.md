# React Native Toast Message

React Native Toast Message is a library for displaying toast messages in a React Native application. It provides a flexible and customizable way to show informative and user-friendly messages to the users.

## Installation

To use React Native Toast Message in your project, follow these steps:

1. Install the library using npm or yarn:

```bash
npm install react-native-toast-message
```
or
```bash
yarn add react-native-toast-message
```

2. Import the necessary components and functions from the library in your project:

```javascript
import Toast, { BaseToast } from 'react-native-toast-message';
```

3. Optionally, you can also import additional dependencies, such as React Native Navigation, for implementing navigation in your application:

```javascript
import { createStackNavigator } from '@react-navigation/stack';
```

4. Create a stack navigator if required:

```javascript
const Stack = createStackNavigator();
```

## Usage

React Native Toast Message can be used by following these steps:

1. Wrap your application or a specific component with the `Toast` component. It handles displaying and managing toast messages:

```javascript
const App = () => {
  return (
    <Toast>
      {/* Your application or component code goes here */}
    </Toast>
  );
};
```

2. Customize the toast messages by modifying the `toastConfig` object:

```javascript
const toastConfig = {
  success: (props) => (
    <BaseToast
      {...props}
      style={{ borderLeftColor: '#D5CAE4' }}
      text1Style={{
        fontSize: 12,
        fontWeight: '400'
      }}
    />
  ),
};

const App = () => {
  return (
    <Toast config={toastConfig}>
      {/* Your application or component code goes here */}
    </Toast>
  );
};
```

3. Use the `BaseToast` component to define the appearance and layout of the toast messages.

4. Use the `Toast.show` method to display a toast message:

```javascript
Toast.show({
  type: 'success',
  text1: 'Success',
  text2: 'Your action was successful!',
});
```

## Context Integration

If you want to integrate React Native Toast Message with a context provider, follow these steps:

1. Import the necessary context and provider from your application:

```javascript
import { AuthProvider } from './Context/AuthContext';
```

2. Wrap your application or a specific component with the context provider:

```javascript
const App = () => {
  return (
    <AuthProvider>
      {/* Your application or component code goes here */}
    </AuthProvider>
  );
};
```

## Example

Here is an example showing how to use React Native Toast Message in a React Native application:

```javascript
import React from 'react';
import { StyleSheet, Text, View } from 'react-native';
import { createStackNavigator } from '@react-navigation/stack';
import Toast, { BaseToast } from 'react-native-toast-message';
import { AuthProvider } from './Context/AuthContext';
import AppNav from './Navigation/AppNav';
import { registerRootComponent } from 'expo';

const Stack = createStackNavigator();

const toastConfig = {
  success: (props) => (
    <BaseToast
      {...props}
      style={{ borderLeftColor: '#D5CAE4' }}
      text1Style={{
        fontSize: 12,
        fontWeight: '400'
      }}
    />
  ),
};

const App = () => {
  return (
    <AuthProvider>
      <AppNav />
      <Toast config={toastConfig}/>
    </AuthProvider>
  );
};

registerRootComponent(App);
```

In this example, we have imported the necessary components and functions, created a stack navigator, defined a toast configuration, and wrapped our application with a context provider and the Toast component.

## Conclusion

React Native Toast Message is a powerful library that allows developers to easily display toast messages in their React Native applications. With its customizable configuration and easy integration with other libraries and context providers, it provides a great user experience and helps developers effectively communicate important information to the users.