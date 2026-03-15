![Preview](./docs/assets/preview.png)

# Generated CSS Tracing

This repository contains my solution for the JetBrains internship tasks on investigating how generated CSS can be traced back to its original source.

The project is a small frontend application built with **Vue**, **TypeScript**, **SCSS**, and **Vite**. It renders a simple profile card centered on the page.

## Setup

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Build the project:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

---

# How authored CSS is transformed

The authored styles in this project are written in SCSS inside Vue single-file components and shared SCSS files. During development and build, the styling goes through several transformation steps:

1. **SCSS preprocessing:**
   SCSS variables, nesting, and other SCSS syntax are compiled into standard CSS.
2. **Vue style transformation:**
   Scoped styles in Vue components are transformed so that selectors are associated with generated scope attributes.
3. **Bundling by Vite:**
   Vite collects the resulting CSS and emits generated production assets in `dist/assets`.

To preserve the connection between generated CSS and the original SCSS files, **CSS source maps are enabled** as you can see in the Vite configuration (`vite.config.ts`):

```ts
css: {
  devSourcemap: true,
},
build: {
  sourcemap: true,
},
```

---

# Generated CSS and source maps

After running `npm run build` the generated production assets are written to: `dist/assets/`. The generated CSS used by the browser can be found there, for example as `dist/assets/index-*.css`. In my current setup, JavaScript source maps are emitted in the production build, while CSS source tracing is primarily investigated in development mode through Chrome DevTools with Vite's CSS dev sourcemaps enabled. This is itself a relevant observation for the task, since current CSS source mapping behavior depends on the toolchain and is not always represented as a separate emitted `.css.map` file in the final production output.

# Task 2 - Investigate how computed CSS styles of a page element relate to the original CSS in your project

Documentation could be found [here](./docs/task2.md).
