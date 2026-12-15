# TATVA

Ten browser games inspired by the Ramayana and Mahabharata. Choose a story and a character to play. Chapter completion is saved in your browser.

## Run locally

Use Node.js 22.12+ and npm.

```sh
npm ci
npm run dev
```

Open the local URL printed by Vite. Run `npm run build` to create the static site in `dist/` and `npm run preview` to test it.

## Project layout

- `src/ramayana/` and `src/mahabharata/` contain the character games.
- `src/palace/` contains Vidura’s React investigation game.
- `src/components/`, `src/styles/` and `public/images/` hold shared UI, styles and artwork.
