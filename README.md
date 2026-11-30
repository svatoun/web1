# My first HTML page

A beginner-friendly example with paragraphs, headings, bulleted and numbered lists, a table, and two local illustrations. The page includes brief tag explanations and comments in the HTML source.

## Run

Use Node.js 20.13.x or 22+ and install dependencies with `npm install`.

```sh
npm run dev
```

Open the local URL printed by Vite. You can also press **F5** in VS Code to start the existing Chrome debug configuration.

## Try editing

- Change a paragraph in `index.html`.
- Add an `<li>` inside a list.
- Add a `<tr>` with three `<td>` cells inside the table's `<tbody>`.
- Change an image's `src` and `alt` attributes. The example pictures live in `public/images/`.
- Change colours or spacing in `src/style.css`.

All example content is written directly in `index.html`. `src/main.ts` loads the stylesheet through Vite; no JavaScript is needed for the examples themselves.

## Commands

- `npm run dev`: start the development server.
- `npm run check`: check TypeScript.
- `npm run build`: check TypeScript and generate the site in `dist/`.
- `npm run preview`: serve the built site locally.
