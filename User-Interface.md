# Wrapper Components

![image](https://github.com/LakiDIV/Expense-Management-System/assets/51769692/692ce21d-3f43-453f-acbd-312f1732a826)

Wrapper components are a powerful concept in React that allows you to create reusable pieces of UI that can be used throughout your project. In the example below, I'll explain how to create a wrapper component called `Card` that encapsulates a common card layout and styling.

To begin, create a file named `Card.js` (or any other desired name) in your project directory. In this file, define the `Card` component:

```jsx
import './Card.css';

function Card(props) {
    const classes = 'card ' + props.className;
    return (
        <div className={classes}>
            {props.children}
        </div>
    );
}

export default Card;

```

Here's how the `Card` component works:

- The `Card` component takes in `props` as an argument.
- The `className` prop is used to allow customization of the card's styling.
- The `classes` variable combines the default 'card' class with any additional classes passed via props.
- The component renders a `div` element with the combined classes and displays the content passed within the `Card` component's tags.

Now you can use the `Card` component in your project by importing it where needed and using it like a custom HTML tag:

```jsx
import React from 'react';
import Card from './Card';

function App() {
    return (
        <div>
            <Card className="custom-card">
                {/* Content for the card */}
            </Card>
        </div>
    );
}

export default App;
```

By using wrapper components like the `Card` component, you can keep your project's styling consistent and create reusable UI elements that save you time and effort.

