# LogoComponent

LogoComponent is a React component designed for developers to easily create and customize logos in their applications. It provides a flexible and intuitive way to display logos with titles, allowing for seamless integration into different projects.

## Installation

To use LogoComponent in your React app, you need to import it from the 'logo-component' package. Use the following command to install the package via npm:

```bash
npm install logo-component
```

## Usage

Once the package is installed, you can import LogoComponent in your React component:

```javascript
import LogoComponent from 'logo-component';
```

To use the LogoComponent, pass the necessary props to customize it:

```javascript
<LogoComponent 
    active={true} 
    imgName="logo.png" 
    image={require('./images/logo.png')}
    title="My Logo"
/>
```

The available props are:

- `active`: Specifies whether the logo should be displayed as active.
- `imgName`: The name of the logo image file.
- `image`: The path to the logo image file.
- `title`: The title that will be displayed next to the logo.

### Example

```javascript
import React from 'react';
import LogoComponent from 'logo-component';

function App() {
    return (
        <div className="App">
            <LogoComponent 
                active={true} 
                imgName="logo.png" 
                image={require('./images/logo.png')}
                title="My Logo"
            />
        </div>
    );
}

export default App;
```

## Styling

LogoComponent uses Aphrodite, a library for CSS-in-JS. You can customize the component's styles by modifying the provided `styles` object in the code.

For example, to change the font family and size of the title, you can modify the `title` style in the `styles` object:

```javascript
const styles = StyleSheet.create({
    title: {
        fontFamily: 'Arial',
        fontSize: 20,
    },
    //...
});
```

The available styles include:

- `title`: Styles for the title text.
- `activeBar`: Styles for the active bar displayed beside the logo.
- `activeContainer`: Styles for the container when the logo is active.
- `activeTitle`: Styles for the title text when the logo is active.
- `container`: Styles for the main container of the logo.

## Summary

LogoComponent is a versatile React component that simplifies the process of creating and customizing logos in your applications. By providing a straightforward API and easy-to-use styling options, this component is ideal for developers looking to enhance the visual appeal of their projects.