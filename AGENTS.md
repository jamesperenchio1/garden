<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

# Garden: agent guide

Local-first garden companion: plants, 3D designer, soil, nutrients, weather. Next.js App Router,
TypeScript, Tailwind, Dexie (IndexedDB), Zustand, React Three Fiber. There is no backend: user data
lives only in the browser.

**Two versions exist.** `main` and `v2-rewrite` have diverged completely. Confirm which one is meant
before editing. This guide describes `main`.

## Commands

```bash
npm run dev
npm run lint && npm run build
npx vitest run            # __tests__/, there is no npm test script
npx playwright test       # e2e/
```

## Where things live

| Area | Path |
|---|---|
| Pages | `src/app/` |
| Database schema | `src/lib/db.ts` |
| Data access | `src/hooks/` |
| UI state | `src/store/` |
| 3D designer | `src/app/designer/`, `src/components/designer/`, `src/store/designer-store.ts` |
| Plant, hazard and nutrient reference data | `src/data/` |
| Weather and plant APIs | `src/lib/api/` |

## Rules

- **Never change an existing `this.version(n)` in `src/lib/db.ts`.** Add the next version with an
  upgrade, or people lose their garden.
- `NEXT_PUBLIC_*` keys are visible to every visitor. Don't add a secret one.
- Dexie and 3D components run only in the browser: keep them in client components.
- `README.md` is the framework default. `HOMELAB.md` is about the home server, not this app.
