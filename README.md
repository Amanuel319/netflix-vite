# Netflix Clone (Vite + React)

## Run locally

1. Install Node.js (LTS).
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file in the project root and add your TMDB API key:
   ```env
   VITE_TMDB_API_KEY=your_tmdb_api_key_here
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```

## Production build

```bash
npm run build
npm run preview
```

The production output is generated in `dist/`. For Vercel, use the Vite preset, build command `npm run build`, and output directory `dist`. Add `VITE_TMDB_API_KEY` under Project Settings → Environment Variables.
