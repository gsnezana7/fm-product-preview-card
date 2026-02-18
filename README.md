# Frontend Mentor - Product Preview Card Component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io).

## Overview

### The challenge

Users should be able to:
- View the optimal layout for the interface depending on their device's screen size.
- See hover and focus states for all interactive elements on the page.


### Screenshot

![](./screenshot.jpg)

### Links

- Solution URL: [Add solution URL here](https://github.com/gsnezana7/social-links-profile)
- Live Site URL: [Add your GitHub Pages/Vercel link here](https://gsnezana7.github.io/fm-product-preview-card/)

## My process

### Built with
- Semantic HTML5 markup
- SCSS (Variables, Modules, BEM)
- **Fluid Design**: Implementation of `clamp()` and `calc()` for seamless scaling.
- **AI-Assisted Workflow**: Used AI to calculate precise interpolation formulas for responsive spacing.

### What I learned
The core focus of this project was mastering **Fluid Typography and Spacing**. Instead of relying on numerous media queries, I implemented "rubber-like" behavior using CSS `clamp()`.

One of the challenges was handling the SCSS compiler's behavior with modern CSS functions. I learned how to use string interpolation `#{}` and `unquote()` to ensure `calc()` is correctly passed to the browser.

Example of fluid margin:
```scss
margin-bottom: #{"clamp(1.45rem, calc(1.4113rem + 0.1653vw), 1.56rem)"};
