# Assessment rubric

| Component | Weight |
|---|---|
| Lab 1 — mini-blog | 15% |
| Lab 2 — task manager | 25% |
| Final capstone | 45% |
| Code review + AI interaction log | 15% |

## The five criteria

Each is marked 0–4. The weights above scale them.

### 1. It runs

| Mark | Standard |
|---|---|
| 4 | Clean production build, deployed link works, no console errors |
| 3 | Builds and runs; minor warnings |
| 2 | Runs in development only, or needs undocumented steps |
| 1 | Runs after the marker fixes something |
| 0 | Does not build |

### 2. Correct boundaries

| Mark | Standard |
|---|---|
| 4 | Server/Client split is deliberate; no secrets client-side; no `db.*` in pages |
| 3 | One misplaced boundary, no security consequence |
| 2 | Client components used by reflex; bundle carries work that belongs on the server |
| 1 | `'use client'` at the top of the tree |
| 0 | Secrets or credentials reachable from the browser |

### 3. Data discipline

| Mark | Standard |
|---|---|
| 4 | Every input validated; queries indexed; transactions where multi-step; ownership enforced |
| 3 | Validation complete; one query that should be indexed is not |
| 2 | Validation present but partial; N+1 in a hot path |
| 1 | Trusts client input somewhere it matters |
| 0 | Any user can read or write another user's rows |

### 4. Craft

| Mark | Standard |
|---|---|
| 4 | Accessible, responsive, within the performance budget, honest empty and error states |
| 3 | Good; one budget missed or one unlabelled control |
| 2 | Works with a mouse on a laptop |
| 1 | Keyboard-inaccessible or fails contrast broadly |
| 0 | Unusable on a phone |

### 5. Honesty

| Mark | Standard |
|---|---|
| 4 | AI log complete; you can explain any line on request |
| 3 | Log complete; one section explained shakily |
| 2 | Log thin, but the work is clearly yours |
| 1 | Log missing; explanations vague |
| 0 | Submitted work you cannot explain at all |

## On using AI

Use it. Then read what it gave you, change what is wrong, and be able to defend every line.
The log is how you show that work — it is marked on the quality of your judgement, not on
how little help you took.

Submitting code you cannot explain is the one thing that fails outright.

## Late work

Standard institutional policy applies. A broken deployment on the due date is not an
extension — deploy in week 11 and fix it in week 12.
