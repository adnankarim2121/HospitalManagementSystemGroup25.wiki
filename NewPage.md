# LogoComponent

LogoComponent is a React component that renders a logo with a title. It is designed for use by developers in their React applications.

## Installation

To use LogoComponent in your project, you need to have React and Aphrodite installed. You can install them using npm or yarn.

```shell
npm install react
npm install aphrodite
```

or

```shell
yarn add react
yarn add aphrodite
```

## Usage

Once you have React and Aphrodite installed, you can import and use LogoComponent in your code.

```javascript
import React from 'react';
import { Row } from 'simple-flexbox';
import { StyleSheet, css } from 'aphrodite';
import LogoComponent from './LogoComponent';

// ... your code ...

function App() {
    return (
        <LogoComponent
            active={true}
            imgName="/path/to/image"
            title="My Logo"
        />
    );
}

export default App;
```

## Props

LogoComponent accepts the following props:

- `active` (boolean): Indicates whether the logo is active or not. Default is `false`.
- `imgName` (string): The path to the image file for the logo.
- `title` (string): The title of the logo.

## Styling

LogoComponent uses Aphrodite for styling. Here are the available styles that can be customized:

- `title` (object): Styling for the title text.
- `activeBar` (object): Styling for the active bar.
- `activeContainer` (object): Styling for the active container.
- `activeTitle` (object): Styling for the active title.
- `container` (object): Styling for the container.

Styles can be customized by providing your own StyleSheet.create object and passing it as a prop to the component.

```javascript
const styles = StyleSheet.create({
    // ... your custom styles ...
});

function App() {
    return (
        <LogoComponent
            active={true}
            imgName="/path/to/image"
            title="My Logo"
            customStyles={styles}
        />
    );
}
```

## Contributing

If you find any issues with LogoComponent or have suggestions for improvements, feel free to contribute by submitting a pull request or creating an issue on GitHub.

## License

LogoComponent is open source and released under the MIT License. You can find the source code and license information on [GitHub](https://github.com/your/repo).