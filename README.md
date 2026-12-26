# School Website (React + Vite + Tailwind)

GitHub Pages deploys the Vite production build from `dist` using the workflow in
`.github/workflows/pages.yml`. In **Settings → Pages**, set **Build and deployment →
Source** to **GitHub Actions**. The project base path is configured for
`https://algorydhem.github.io/your-school-website/` in `vite.config.js`.

For local development, run `npm ci && npm run dev`. Create a production build with
`npm run build`.

Edit all school content in `src/config.js`. Image slots (`img: ''`) show a gradient until you add URLs or files in `/public`.
Forms are front-end validated only; connect a backend/service to receive submissions.
