# Glossary

**App Router** — the routing system where a folder with a `page.tsx` is a route. Replaced the
Pages Router.

**Cache profile** — the second argument `revalidateTag` now requires in Next.js 16:
`'seconds'`, `'minutes'`, `'hours'`, `'days'`, `'weeks'`, `'max'`, or `{ expire }`.

**Client Component** — a component in a file beginning `'use client'`. Runs in the browser,
costs bundle size, can hold state and handle events.

**Composite index** — a database index across more than one column. Its column order must
match the query's.

**CLS (Cumulative Layout Shift)** — how much the page jumps while loading. Fixed by giving
images explicit dimensions.

**Data access layer** — the single module that owns all reads and writes. In this repository,
`src/lib/data/`.

**Dynamic segment** — a folder in square brackets, `[id]`, whose value arrives in `params`.

**Hydration** — the browser attaching event handlers to server-rendered HTML.

**IDOR (Insecure Direct Object Reference)** — reading or writing another user's row by
guessing its id. Prevented by scoping every query by ownership.

**Intercepting route** — a route prefixed `(.)` that renders in place of a sibling on
client navigation, typically as a modal.

**ISR (Incremental Static Regeneration)** — a static page that rebuilds on a timer.

**LCP (Largest Contentful Paint)** — how long until the biggest visible element renders.

**N+1** — one query for a list, then one more per row. Fixed with a join or `include`.

**Optimistic update** — showing the result of a write before the server confirms it, and
rolling back if it fails.

**Parallel route** — a named slot folder, `@modal`, passed to the layout as a prop.

**Proxy** — the file that runs before a matched route. Called `middleware.ts` before
Next.js 16.

**Route Handler** — a `route.ts` file exporting HTTP methods. An endpoint, not a page.

**Server Action** — a function marked `'use server'` that the browser can call directly. It
is a public endpoint and must validate its own input.

**Server Component** — the default. Runs on the server, ships no JavaScript, can be `async`,
can read secrets and the database.

**`server-only`** — a package that makes it a build error to import a module into a Client
Component.

**Streaming** — sending the page shell immediately and filling slow sections in as they
resolve, via `<Suspense>`.

**Transaction** — a group of writes that all succeed or all roll back.

**Turbopack** — the bundler, default since Next.js 16.

**WCAG 2.2 AA** — the accessibility standard this course marks against: 4.5:1 contrast for
body text, keyboard reachability, visible focus, labelled controls.
