# Lab briefs

Three deliverables. Each one extends the last.

---

## Lab 1 — Mini-blog · 15% · due week 4

Everything you need was covered in Part 1.

| Requirement | Detail |
|---|---|
| **Routes** | `/` lists posts, `/posts/[slug]` renders one, `/about` is static |
| **Data** | Read from a local `posts.ts` array, then swap to a public JSON API |
| **States** | `loading.tsx` skeleton, `error.tsx` retry, `not-found.tsx` for bad slugs |
| **Client leaf** | One `'use client'` component only — a theme toggle or search box |
| **Polish** | `next/image` for covers, `next/font` for type, metadata per post |

**Marked on:** it runs (`npm run build` with zero errors) · correct Server/Client split ·
no unused files or dead routes · readable commits at each checkpoint.

**Stretch:** add pagination via `searchParams` — no new dependencies.

---

## Lab 2 — Task manager · 25% · due week 8

The app you grow in Part 3. Build it properly now.

| Requirement | Detail |
|---|---|
| **Auth** | Register, log in, log out. Cookie session. `/tasks` is protected |
| **CRUD** | Create, complete, edit and delete via Server Actions only |
| **Validation** | One zod schema per action, field-level errors rendered in the form |
| **Feel** | Pending buttons, optimistic complete toggle, streamed task list |
| **Cache** | Invalidate on every write — no full-page reloads |

**Definition of done:** no `fetch()` to your own `/api` routes · no `useEffect` for loading
data · works with JavaScript disabled · zero secrets in Client Components ·
`npm run build` passes clean · README explains how to run it.

---

## Final capstone — Team workspace · 45% · due week 12

Extend Lab 2 into a deployed, multi-user workspace. All three tracks, one codebase.

**Track A — Frontend**
- Token-based design system, no magic numbers
- At least one modal via an intercepting route
- Under 170 kB first-load JS on every route
- Keyboard-complete, AA contrast, reduced motion respected

**Track B — Logic**
- URL-driven search, sort and pagination
- Indexed queries; no filtering in the browser
- Debounced input and optimistic writes
- Unit tests on every edge case: empty, boundary, hostile

**Track C — Backend**
- PostgreSQL via Prisma, migrated, with a committed migration history
- All queries behind the data access layer
- Transactions on multi-step writes
- Role checks plus row-ownership checks on every action

**Submit:**
- Live URL
- Public repository with readable commit history
- README: setup, schema diagram, decisions you made and why
- Lighthouse report
- **AI interaction log** — every prompt you used, and what you changed about the output

The AI log is marked. Using a model is expected; being unable to explain what it produced
is not.
