# Expense Tracker — AGENTS.md

## Stack
- React 19 + Vite 8, JSX (no TypeScript), ESLint 10 flat config
- Single-page app, in-memory state via `useState` (no backend, no router, no persistence)

## Commands
| Command | Action |
|---------|--------|
| `npm run dev` | Start Vite dev server with HMR |
| `npm run build` | Production build to `dist/` |
| `npm run preview` | Serve `dist/` locally |
| `npm run lint` | ESLint check (flat config in `eslint.config.js`) |

No test runner or test files exist.

## Architecture
- Entry: `index.html` → `src/main.jsx` → `src/App.jsx`
- Components live in `src/components/`: `Summary`, `TransactionForm`, `TransactionList`
- Categories are hardcoded in `App.jsx`: `food`, `housing`, `utilities`, `transport`, `entertainment`, `salary`, `other`
- Transactions are stored in component state (no API, no database)
- Project uses ESM (`"type": "module"` in package.json)
- Component files use `.jsx` extension (not `.js`)
