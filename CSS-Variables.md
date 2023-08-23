CSS Variables, also known as Custom Properties, are a powerful way to store and reuse values in your stylesheets. They make it easier to maintain large stylesheets, provide greater flexibility, and can be used in conjunction with JavaScript to dynamically adjust styles.

Here's a rundown on how to use CSS Variables:

### 1. Declaring a CSS Variable:

Variables are declared in properties prefixed with `--`. They can be set globally within the `:root` pseudo-class or locally within any selector.

```css
:root {
  --main-bg-color: #f9f9f9;
  --main-font-color: #333;
}

.button {
  --button-bg-color: #007BFF;
}
```

### 2. Using a CSS Variable:

To use a CSS variable, you use the `var()` function.

```css
body {
  background-color: var(--main-bg-color);
  color: var(--main-font-color);
}

.button {
  background-color: var(--button-bg-color);
}
```

### 3. Fallback Value:

You can provide a fallback value in case a variable hasn't been set.

```css
body {
  color: var(--main-font-color, #666); /* If --main-font-color is not set, #666 will be used. */
}
```

### 4. Working with JavaScript:

CSS variables can be both read and set using JavaScript, allowing for dynamic theme adjustments, among other possibilities.

```javascript
// Getting the value of a CSS variable
let bgColor = getComputedStyle(document.documentElement).getPropertyValue('--main-bg-color');

// Setting the value of a CSS variable
document.documentElement.style.setProperty('--main-bg-color', '#ffffff');
```

### 5. Advantages:

- **Maintainability**: Easier to manage and update styles, especially in large stylesheets.
  
- **Dynamic Styling**: Easily adjust styles on-the-fly using JavaScript.

- **Scope**: Variables can be globally or locally scoped, allowing for flexibility in theming.

- **Reactivity**: Changes to variables are automatically reflected wherever the variable is used.

### 6. Browser Support:

While most modern browsers support CSS variables, older versions (like Internet Explorer) do not. It's essential to consider fallbacks or other methods (like preprocessing or postprocessing tools) if you need to support these older browsers.

### 7. Use Cases:

- **Theming**: Easily switch between light and dark modes or allow for customizable themes.

- **Spacing and Layout Systems**: Create consistent spacing or grid systems using variables.

- **Typography**: Define a consistent set of font sizes and line heights.

### Conclusion:

CSS variables are a robust tool for modern web development. They offer maintainability and dynamic styling capabilities that previously required preprocessing tools like Sass or Less. By mastering CSS variables, you can create more flexible, maintainable, and interactive styles for your projects.