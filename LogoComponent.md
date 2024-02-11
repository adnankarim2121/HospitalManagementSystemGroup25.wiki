# LogoComponent

LogoComponent is a React component that displays a logo image and a title. It is primarily used in web development projects by developers.

## Usage

To use the LogoComponent, you need to import the necessary modules and define the component in your code.

```javascript
import React from 'react';
import { Row } from 'simple-flexbox';
import { StyleSheet, css } from 'aphrodite';

const styles = StyleSheet.create({
    // styles for the component are defined here
});

function LogoComponent(props) {
    // component logic goes here
}

export default LogoComponent;
```

In the above code, the `React` module is imported to create a React component. The `Row` component from the `simple-flexbox` library is imported to structure the layout. The `StyleSheet` and `css` modules from the `aphrodite` library are imported to define and apply CSS styles.

## Props

The LogoComponent accepts the following props:

- `active` (boolean, optional): Specifies whether the component is active or not. When the component is active, it applies specific styles. Default is `false`.
- `imgName` (string, required): The name or URL of the image to be displayed in the logo component.
- `image` (object, optional): Additional image properties, such as height and width.
- `title` (string, required): The title or text to be displayed alongside the logo image.

## Styling

The LogoComponent uses the `StyleSheet.create` function from the `aphrodite` library to define its styles. The styles object `styles` contains the following properties:

- `title`: Specifies the styles for the component's title, including font family, size, color, and margins.
- `activeBar`: Specifies the styles for the active bar, including height, width, and background color.
- `activeContainer`: Specifies the styles for the active container, including background color.
- `activeTitle`: Specifies the styles for the active title, including color.
- `container`: Specifies the styles for the container, including height, cursor, and hover effects.

These styles can be customized or overridden according to the specific requirements of the project.

## Example Usage

Here's an example of how to use the LogoComponent in a React component:

```javascript
import React from 'react';
import LogoComponent from './LogoComponent';

function App() {
    return (
        <div>
            <LogoComponent imgName="logo.png" title="My Logo" />
        </div>
    );
}

export default App;
```

In the above code, the `LogoComponent` is rendered with the `imgName` prop set to the name or URL of the logo image and the `title` prop set to the desired title.