# Repository Guidelines

## Project Structure & Module Organization

This repository is a React 19 single-page application built with Vite. Application code lives in `src/`:

- `src/main.jsx` mounts the React application.
- `src/App.jsx` contains the expense tracker UI and state logic.
- `src/App.css` and `src/index.css` provide component and global styles.
- `src/assets/` stores images imported by source modules.
- `public/` contains static files served unchanged, such as icons and the favicon.

Build output is generated in `dist/` and must not be edited or committed. There is currently no test directory; add tests beside their modules (for example, `src/App.test.jsx`) or under `src/__tests__/`.

## Build, Test, and Development Commands

- `npm install`: install dependencies from `package-lock.json`.
- `npm run dev`: start the Vite development server with hot module replacement.
- `npm run build`: create an optimized production build in `dist/`.
- `npm run preview`: serve the production build locally for final verification.
- `npm run lint`: run ESLint across JavaScript and JSX files.

No automated test command is configured yet. When adding a test framework, expose it through `npm test` and document any additional commands here.

## Coding Style & Naming Conventions

Use modern ES modules and functional React components with hooks. Follow the existing two-space indentation style. Name components in PascalCase (`TransactionList`), functions and state variables in camelCase (`handleSubmit`, `filterType`), and CSS classes in kebab-case (`summary-card`). Keep component-specific styles near their component and use relative imports.

ESLint is the source of truth for JavaScript quality. It enables recommended JavaScript, React Hooks, and Vite React Refresh rules. Run `npm run lint` before submitting changes.

## Testing Guidelines

For new behavior, add focused tests covering transaction creation, totals, filtering, and invalid input. Prefer user-visible assertions over implementation details. Test files should use `.test.jsx` or `.test.js` suffixes. Until a runner is added, verify changes with lint, a production build, and manual browser testing.

## Commit & Pull Request Guidelines

The repository has no commit history yet. Use concise, imperative commit subjects, optionally following Conventional Commits, such as `fix: calculate numeric transaction totals`.

Pull requests should include a short summary, validation steps, and linked issues where applicable. Include before-and-after screenshots for UI or styling changes. Keep each pull request focused and ensure `npm run lint` and `npm run build` pass.
