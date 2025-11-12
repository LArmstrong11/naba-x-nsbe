# Market Masters – NABA × NSBE ($25,000 Portfolio Challenge)

A tiny single-page React app that lets participants allocate a $25,000 virtual portfolio across preselected tickers and compares results using 10-year total-return multipliers.

## Quick start

```bash
npm install
npm run dev
# then open the printed localhost URL
```

## Build for static hosting

```bash
npm run build
npm run preview
```

You can deploy the `dist/` folder to Netlify, Vercel (as a static site), GitHub Pages, etc.

## Where to edit
- Change the starting cash: `STARTING_CASH` constant in `src/App.jsx`
- Add/remove tickers or update multipliers: `defaultMultipliers` in `src/App.jsx`
- Company display names: `friendlyNames` in `src/App.jsx`

## Notes
- Multipliers are treated as total-return multipliers over ~10 years (incl. dividends).
- Inputs are capped so total allocation cannot exceed starting cash.
- Leaderboard is in-memory for demo purposes.
