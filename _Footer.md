# Examples for Best Practices in Wanderer Front-End

## Common Rules in the Project
General guidelines that should be followed throughout the project.

#### Example
```txt
- Use consistent coding practices.
- Follow project guidelines strictly.
- Ensure code is readable and maintainable.
```

## Styles

### Using [PrimeReact](https://primereact.org/) Components
In the project, we use [PrimeReact](https://primereact.org/) as the base for components and styles. This means that all buttons, checkboxes, and other UI elements should be taken from there.

#### Example
```typescript
// Correct
import { Button } from 'primereact/button';

const MyComponent = () => <Button label="Click me" />;

// Incorrect
const MyComponent = () => <button>Click me</button>;
```

### Using LiveView ([Phoenix](https://www.phoenixframework.org/)) for SSR
We use LiveView [Phoenix](https://www.phoenixframework.org/) as an SSR framework for almost all pages except the Map.

#### Example
```elixir
# Example of LiveView usage
defmodule MyAppWeb.PageLive do
  use MyAppWeb, :live_view
  
  def render(assigns) do
    ~L"""
    <h1><%= @title %></h1>
    """
  end
end
```

### Using SCSS Modules Correctly
```scss
// MyComponent.module.scss
.myComponent {
    color: red;
}
```
```typescript
// MyComponent.tsx
import styles from './MyComponent.module.scss';

const MyComponent = () => <div className={styles.myComponent}>Hello</div>;
```

### SCSS Modules Should Be Bound to One File
A `*.module.scss` file should only be related to a single component.

#### Example
```typescript
// Correct
import styles from './MyComponent.module.scss';
const MyComponent = () => <div className={styles.myComponent}>Hello</div>;

// Incorrect
import styles from './Global.module.scss';
const MyComponent = () => <div className={styles.someOtherClass}>Hello</div>;
```

### Avoid Creating SCSS Files for Hooks
You should avoid creating SCSS module files for hooks like `useMyHook.tsx`.

#### Example
```tsx
// Correct
const useMyHook = () => {
    return { someData: 'Hello' };
};

// Incorrect
import styles from './useMyHook.module.scss';
const useMyHook = () => {
    return { someData: styles.someClass };
};
```

### Using `:global` to Access Global Styles
```scss
// styles.module.scss
:global {
    .global-class {
        color: blue;
    }
}
```

```tsx
// MyComponent.tsx
import styles from './styles.module.scss';
const MyComponent = () => <div className="global-class">Hello</div>;
```

### Code Rules

### Using `export const` for Components
```tsx
// Correct
export const MyComponent = () => {
    return <div>Hello</div>;
};

// Incorrect
export default function MyComponent() {
    return <div>Hello</div>;
}
```

### Using `UPPER_SNAKE_CASE` for Constants
```tsx
// Correct
const API_URL = "https://api.example.com";

// Incorrect
const apiUrl = "https://api.example.com";
```

### Applying Occam's Razor Principle
Use the simplest solution that works.

#### Example
```tsx
// Correct (simpler approach)
const getStatus = (isLoading: boolean) => isLoading ? "Loading" : "Ready";

// Incorrect (unnecessary complexity)
const getStatus = (isLoading: boolean) => {
    if (isLoading) {
        return "Loading";
    }
    return "Ready";
};
```

### Avoid Declaring Functions Inside Component Body
```tsx
// Correct
const processData = (data: string) => data.toUpperCase();
const MyComponent = () => {
    const result = processData("hello");
    return <div>{result}</div>;
};

// Incorrect
const MyComponent = () => {
    const processData = (data: string) => data.toUpperCase();
    const result = processData("hello");
    return <div>{result}</div>;
};
```

### Checking for Existing Components Before Creating New Ones
Before creating your own button, icon, or UI element, check `PrimeReact >> Wanderer UI-Kit >> ask in Discord`.

#### Example
```tsx
// Before making a new component, verify if PrimeReact has an alternative
import { Button } from "primereact/button";
```

### Avoiding Long Components
Keep components under 250 lines.

#### Example
```tsx
// Refactor large components by splitting into smaller ones.
// If component exceeds 250 lines, break it into multiple files.
```

### Project React Part

### Using `useMapRootProvider` in `MapInterface`
```tsx
const Component = () => {
    const { data } = useMapRootProvider();
    return <div>{data}</div>;
};
```

### Using `useMapProvider` in `MapWrapper`
```tsx
const MapWrapper = () => {
    const { nodes, edges } = useMapProvider();
    return <Graph nodes={nodes} edges={edges} />;
};
```