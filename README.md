# Desktop-style portfolio (unfinished)

An idea for a portfolio site that looks like a computer desktop: a dock of app icons, a
moving background, a clock, and windows you can open and drag around.

**Status:** stopped in December 2025. The desktop works, but every window only holds
placeholder text. My finished portfolio is at [jordangrieve.com](https://www.jordangrieve.com).

## What works

- Opening, dragging and closing windows
- Bringing a window to the front when you click it
- A video background and a clock

The window code is in [`src/App.jsx`](src/App.jsx) and
[`src/components/Window/Window.jsx`](src/components/Window/Window.jsx).

## Tech stack

React 19, Vite, Tailwind CSS 4 and React Draggable.

## Run it

You need Node.js 20.19 or newer in the 20 series, or 22.12 or newer.

```bash
npm install
npm run dev
```

Then open the address Vite prints, usually http://localhost:5173.
