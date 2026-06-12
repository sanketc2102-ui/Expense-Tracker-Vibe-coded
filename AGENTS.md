# Repository Guidelines

## Project Structure & Module Organization

This is a React 19 single-page application built with Vite:

- `src/main.jsx` mounts the React application.
- `src/App.jsx` composes the page and owns the transaction collection.
- `src/components/` contains focused UI components: `Summary`, `TransactionForm`, and `TransactionList`.
- `src/App.css` and `src/index.css` provide application and global styles.
- `src/assets/` contains imported assets; `public/` contains files served unchanged.

Do not edit or commit generated `dist/` output. Add tests beside modules, such as `src/components/Summary.test.jsx`, or under `src/__tests__/`.

## Architecture & Data Flow

`App` is the source of truth for transactions and passes them through props. `Summary` derives income, expense, and balance totals. `TransactionList` owns filter state and derives visible rows. `TransactionForm` owns controlled inputs, validates amounts, and calls `onAddTransaction`; `App` adds the ID and date.

Keep shared state in the nearest common parent and temporary UI state locally. Pass data down and actions up through callbacks. Transactions use `{ id, description, amount, type, category, date }`; `amount` is a positive number and `type` is `income` or `expense`.

## Build, Test, and Development Commands

- `npm run dev`: start the Vite development server with hot module replacement.
- `npm run build`: create an optimized production build in `dist/`.
- `npm run preview`: serve the production build locally for final verification.
- `npm run lint`: run ESLint across JavaScript and JSX files.

No test runner is configured. When adding one, expose it through `npm test`.

## Coding Style & Naming Conventions

Use ES modules and functional components with hooks. Follow two-space indentation. Name components in PascalCase (`TransactionList`), functions and state in camelCase (`handleSubmit`), and CSS classes in kebab-case (`summary-card`). Use relative imports.

ESLint enforces recommended JavaScript, React Hooks, and Vite React Refresh rules. Run it before submitting changes.

## Testing Guidelines

Add focused tests for transaction creation, totals, filtering, and invalid input. Prefer user-visible assertions and `.test.jsx` or `.test.js` filenames. Until a runner exists, verify with lint, a production build, and manual browser testing.

## Commit & Pull Request Guidelines

Use concise Conventional Commit subjects, such as `fix: calculate numeric transaction totals` or `refactor: extract transaction summary component`.

Pull requests need a summary, validation steps, and linked issues where applicable. Include screenshots for UI changes. Keep changes focused and ensure lint and build pass.
