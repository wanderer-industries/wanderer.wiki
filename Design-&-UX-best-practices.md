Review general rules [here](https://github.com/wanderer-industries/wanderer/wiki/Dev-process-&-best-practices#styles) first

1. Use [Tailwind](https://tailwindcss.com) first approach, think twice before bring any custom styles in project.
2. Use scss modules: Component.module.scss (check 1 before creating it)
3. Use tailwind colors pallete: https://tailwindcss.com/docs/colors
4. If you need to override some components styles (ex. prime-react component), create a wrapper class and use :global inside, avoid using global without wrapper classes.
