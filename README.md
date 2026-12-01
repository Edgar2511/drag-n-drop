# Drag & Drop

A three-column board (Start, In progress, Ready) where you drag one card between columns with the native HTML5 drag-and-drop events.

Early learning project (2023), built while following an online JavaScript course. It is plain HTML, CSS and JavaScript with no dependencies and no build step.

**Live demo:** https://edgar-voskanayan-portfolio.netlify.app/playground/drag-n-drop/

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Notes

- Best with a mouse: native HTML5 drag and drop does not work with touch on most phones.
- Fixes made after the course: handlers now use `event.currentTarget`, and the layout is fluid instead of a fixed 600px width.

