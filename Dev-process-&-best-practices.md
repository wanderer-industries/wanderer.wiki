# Best Practices for Front-End Part of Wanderer

## Table of Contents
1. [[Common Rules in the Project](https://chatgpt.com/c/67c7ca9f-9e48-8007-954e-45c1e7ec7e45#common-rules-in-the-project)](#common-rules-in-the-project)
2. [[Styles](https://chatgpt.com/c/67c7ca9f-9e48-8007-954e-45c1e7ec7e45#styles)](#styles)
   - [[General Styling Rules](https://chatgpt.com/c/67c7ca9f-9e48-8007-954e-45c1e7ec7e45#rules)](#rules)
3. [[Code Rules](https://chatgpt.com/c/67c7ca9f-9e48-8007-954e-45c1e7ec7e45#code-rules)](#code-rules)
   - [[ESLint Syntax Rules](https://chatgpt.com/c/67c7ca9f-9e48-8007-954e-45c1e7ec7e45#eslint-syntax-rules)](#eslint-syntax-rules)
   - [[Best Practices](https://chatgpt.com/c/67c7ca9f-9e48-8007-954e-45c1e7ec7e45#best-practices)](#best-practices)
   - [[Folder and File Structure](https://chatgpt.com/c/67c7ca9f-9e48-8007-954e-45c1e7ec7e45#folder-and-file-structure)](#folder-and-file-structure)
4. [[React Part of the Project](https://chatgpt.com/c/67c7ca9f-9e48-8007-954e-45c1e7ec7e45#react-part-of-the-project)](#react-part-of-the-project)
5. [[Examples](https://chatgpt.com/c/67c7ca9f-9e48-8007-954e-45c1e7ec7e45#examples)](#examples)

## Common Rules in the Project

## Styles
1. In the project, we use [[PrimeReact](https://primereact.org/)](https://primereact.org/) as the component and style base. This means that all buttons, checkboxes, and other UI elements should be taken from there.
2. We also use the LiveView [[Phoenix](https://www.phoenixframework.org/)](https://www.phoenixframework.org/) SSR framework for almost all pages except the Map.
3. For easy maintenance of classes and styles, we use [[Tailwind](https://tailwindcss.com/docs)](https://tailwindcss.com/docs).
   - It has excellent search functionality, and you can ask ChatGPT about classes—almost everything exists there.
4. **RULES**
   - We use _**SCSS**_, meaning that any other style extensions will not be approved.
   - We use the module approach for styles, which means the correct way is to use `*.module.scss`.
   - A `*.module.scss` file should only be related to one corresponding file. Example: `Test.tsx` should only use styles from `Test.module.scss`.
   - You SHOULD avoid creating classes for hooks, e.g., `useMyHook.module.scss`.
   - If you need to access some global styles, you can use `:global`, and inside this block, you can override any classes.
   - We use Tailwind. If you think about creating a custom class for a `div`, stop yourself and check if it can be done with Tailwind. If it's not possible, then you may use your own classes.

## Code Rules
### ESLint Syntax Rules
1. You MUST apply autofix for all files you modify. It is recommended to set up a hotkey for it (WebStorm and VSCode support this).
2. Avoid using `any` as much as possible. (Yes, you may encounter it in some files, but that is not a reason to add more.)
3. Use only `export const MyComponent = () => {...}`.
4. All constants should be written in `UPPER_SNAKE_CASE`.

### Best Practices
1. Use the [[exit-first](https://en.wikipedia.org/wiki/Guard_(computer_science))](https://en.wikipedia.org/wiki/Guard_(computer_science)) syntax for conditions.
2. Avoid the **ternary** operator if it spans more than one line.
3. Follow [[Occam's razor](https://en.wikipedia.org/wiki/Occam%27s_razor)](https://en.wikipedia.org/wiki/Occam%27s_razor).
4. Do not declare pure functions inside a component body.
5. Do not declare [[type guards](https://www.typescriptlang.org/play/?#example/type-guards)](https://www.typescriptlang.org/play/?#example/type-guards) inside a component body.
6. **(Recommended)** Before creating your own button, icon, or other UI element, check `PrimeReact >> Wanderer UI-Kit >> ask in Discord` first.
7. Avoid long components (more than 250 lines).
8. Remove unused imports (`Ctrl+Alt+O` in WebStorm).
9. Keep your component files clean. If a component is complete, move `hooks/helpers/constants` to a separate file.

### Folder and File Structure
1. Components should be placed in their own folders.
2. Example (* - optional):
```
MyComponent/
├── index.ts
├── MyComponent.tsx
├── *MyComponent.module.scss
├── *components/
├── *helpers/
├── *hooks/
├── *types.ts
└── *constants.ts
```
3. If `constants` are globally used, check `assets/js/hooks/Mapper/constants.ts`.
4. If a `type` is globally used, check `assets/js/hooks/Mapper/types`.
5. Otherwise, you may place it inside the `types` folder within the component's directory.

## React Part of the Project
1. The Mapper FE React part has two core components:
    - **`MapInterface`** - Located at `assets/js/hooks/Mapper/components/mapInterface/MapInterface.tsx`
      - This is a widget component that contains all widgets.
      - To access all data, use `useMapRootProvider`.
    - **`MapWrapper`** - Located at `assets/js/hooks/Mapper/components/mapWrapper/MapWrapper.tsx`
      - This is a React Flow component that handles rendering Systems and Connections.
      - To access all data, use `useMapProvider`.
      - **DO NOT USE** `useMapRootProvider` inside `Map.tsx` or any hooks/components that are children of `Map.tsx`.

