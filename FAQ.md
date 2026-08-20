# FAQ

### Do I need permission to use this for my own course?

No. It is MIT licensed. Fork it, rename it, translate it, strip the parts you do not teach.
No request, no notification. Keep the licence file and you have met every obligation.

### Do I need a database to start?

No. Parts 1 and 2 run with `npm install` and nothing else. PostgreSQL appears in Part 3,
Track C, and lives in its own folder so it cannot get in your way before then.

### Why does the repository target Next.js 16 when the slides say 15?

Because `create-next-app@latest` gives you 16, and three of the slides no longer compile
against it. Rather than teach code that errors on your machine, the repository targets 16 and
[`docs/deck-errata.md`](../docs/deck-errata.md) records every difference.

### Why `proxy.ts` and not `middleware.ts`?

Renamed in Next.js 16. The old name still works but warns.

### Why is there no state management library?

Because the URL and the server cover almost everything a course app needs. If you reach for
a store, first check whether the state belongs in `searchParams` or on the server.

### Why self-hosted fonts instead of `next/font/google`?

So the repository builds with no network access — in CI, behind a university proxy, or on a
laptop tethered to a phone. The Google Fonts version is one line and is documented in
[`src/lib/fonts.ts`](../src/lib/fonts.ts).

### Can I use pnpm, yarn or bun?

Yes. The lockfile committed here is npm's; delete it and use whatever you prefer. CI uses
`npm ci`, so update the workflow if you switch.

### Is the file-backed store safe for real use?

No, and it says so in its own comments. It has one in-process lock and no transactions. It
exists so week 1 needs no database. Track C replaces it — that replacement is the lesson.

### Can I use AI to write my coursework?

Yes, and you are expected to say so. Every submission includes an AI interaction log listing
your prompts and what you changed about the output. You will be asked to explain any line.

### My build fails on `revalidateTag`. Why?

Next.js 16 requires a second argument. See
[`docs/deck-errata.md`](../docs/deck-errata.md).

### Something here is wrong. What do I do?

Open an issue, or a pull request if you already know the fix. Corrections from students are
merged the fastest.
