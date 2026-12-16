# Repository Guidelines

"Biblioteka ABE": a read-only book catalog SPA over the Wolne Lektury public API, built with React 18, Vite 5, TypeScript, TanStack Query, react-router-dom 6 and SCSS. It is the oldest implementation: vue and next-js were ported from it, and angular, astro and nuxt from vue. Before larger changes read @context/map/repo-map.md; workflow conventions live in `context/` (see @context/foundation/README.md).

## Hard Rules

- `dist/` is tracked in git, but Vercel builds from source on every push to `main`. Stage only source files (`git add src/ ...`), never `dist/` or `node_modules/`.
- Do not use `simple_thumb` or `cover_thumb` from `/api/books/`: they return 404. The list uses `cover` prefixed with `https://wolnelektury.pl/media/` (@src/modules/product/infrastructure/adapters/ProductListAdapter.ts).
- Fetch license XML through the same-origin `/wl-xml/` proxy (no CORS upstream). Keep @vite.config.ts and @vercel.json rewrites in sync when changing it.
- Keep `<meta name="robots" content="noindex, nofollow">` in @index.html; it is intentional.
- @README.md is stale (mentions `axios-mock-adapter` mocking and `.js` files). Trust the code over it.

## Project Structure

- `src/modules/product/` follows layers: `presentation/` (pages, components) → `hooks/` → `application/` (`ProductFacade`, `ProductFilterFacade`, `ProductContext`) → `domain/` (`Product`, filter service) ← `infrastructure/` (axios `ProductDataService`, DTO adapters).
- Map API DTOs to `Product` only in `infrastructure/adapters/`; presentation imports `domain` types, never DTO interfaces.
- `src/modules/{banner,shell,shared}/`: home banner, layout, shared UI (`Breadcrumbs`, `Skeleton`).
- Route paths come from @src/routes.ts (`ROUTES`); do not hard-code URLs.
- Styles: one `Component.scss` per component, BEM class names (`product-box__image`). Tokens and mixins in `src/styles/` are auto-injected by @vite.config.ts; do not `@use` them manually. The leftover `.css` files are not imported.
- Keep @src/styles/_tokens.scss identical in all six `katalog-ksiazek-*` repos (angular's copy differs only in its header comment). Change tokens in all six or not at all.

## Commands

Scripts are in @package.json.

- `npm run dev`: Vite dev server with the `/wl-xml` proxy.
- `npm run build`: `tsc` type-check plus production build. This is the only automated check.

## Testing

There are no tests, linter config or CI. Verify with `npm run build` and a manual check of `/`, `/products` and `/produkt/<slug>` (covers and license block).

## Commits

One-line, lowercase, Conventional prefix (`feat: ...`, `fix: ...`), no AI co-author trailer. Single author.
