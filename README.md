<div align="center">

# DevQuiz

**Paste your notes, get a graded multiple-choice quiz back — powered by a real call to Gemini, parsed by hand.**

[![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-rolldown-646CFF?logo=vite&logoColor=white)](https://vite.dev)
[![Gemini](https://img.shields.io/badge/Gemini-2.5--flash-8E75B2?logo=googlegemini&logoColor=white)](https://ai.google.dev)
[![React Router](https://img.shields.io/badge/React_Router-7-CA4245?logo=reactrouter&logoColor=white)](https://reactrouter.com)

</div>

---

> [!NOTE]
> This is a client-only learning project — no backend. Auth, storage, and the
> AI call all happen in the browser. Passwords are hashed client-side
> (PBKDF2 via the Web Crypto API, not stored raw) and `.env` is gitignored,
> but see [Status](#status) for what's still inherent to having no server —
> there's no session to actually enforce, and the Gemini key still ships
> inside the client bundle.

## What it does

DevQuiz turns raw study notes into a 5-question multiple-choice quiz. You
paste text, it sends a hand-written prompt straight to the **Gemini
2.5-flash** API from the browser, and a small regex-based parser turns the
model's plain-text reply into structured question objects the rest of the
app can render, grade, and store. There's also a fully manual quiz builder
for people who'd rather write their own questions, and a results view with a
recharts-powered accuracy breakdown. The interesting part isn't the AI call
itself — it's that the whole pipeline (prompt → free-text response → parsed
UI state) has no backend to fall back on, so the parser has to be defensive
about a model that doesn't always follow instructions.

## How it works

<!-- prettier-ignore -->
```mermaid
sequenceDiagram
    actor User
    participant Study as Study.tsx
    participant Gemini as Gemini API
    participant Parser as parseQuizText()
    participant Auth as AuthContext
    participant LS as localStorage

    User->>Study: paste notes, click "Generate Quiz"
    Study->>Study: build detailedPrompt (fixed Q/A/Correct format)
    Study->>Gemini: POST generateContent (VITE_GEMINI_API_KEY in URL)
    Gemini-->>Study: free-text response
    Study->>Parser: split on /(Q\d+:)/ and extract A-D + "Correct: X"
    Parser-->>Study: QuizQuestion[]
    alt parse produced 0 questions
        Study-->>User: toast "Failed to parse AI response"
    else parsed OK
        Study-->>User: render editable question preview
        User->>Study: click "Save AI Quiz"
        Study->>Auth: addCreatedQuiz(quizData)
        Auth->>LS: persist under current user
        User->>Auth: take quiz, submit answers
        Auth->>LS: persist score + per-question results
    end
```

The prompt asks Gemini for an exact `Q1: … A) … B) … Correct: A` layout with
no markdown and no extra text — there's no JSON mode or function calling
involved, just a plain-text contract the parser trusts and falls back to an
error toast if the model doesn't follow it.

## Status

| Piece | State |
|---|---|
| Manual quiz builder (title, questions, options, correct answer) | done |
| AI quiz generation — real Gemini 2.5-flash call, prompt in `Study.tsx` | done |
| Text-format parser for the AI's response | done |
| Quiz player — question nav, progress dots, per-question results | done |
| Accuracy pie chart (recharts) on results | done |
| Auth (signup/login/logout) | done — passwords hashed with PBKDF2 (100k iterations, per-user salt) via Web Crypto, not stored raw. Still no server session, so this is a client-side gate, not real access control |
| Persistence | `localStorage`, no backend, no database |
| Dark mode | done, per-user setting |
| Automated tests | 1 component test (`Button.test.tsx`); Vitest + RTL configured but not used broadly |
| API key handling | `.env` is gitignored, but `VITE_GEMINI_API_KEY` is still inlined into the built JS bundle at build time — inherent to calling a paid API with no backend, fine for a local demo, not how you'd ship a key to production |

This is an honest snapshot, not a pitch: the AI call is real and does the
work described above. Hashing the password and gitignoring `.env` close the
two most careless gaps, but the auth is still a client-side-only gate and
the API key is still shipped to the browser — that's what having no backend
actually means, not something a bit of hashing fixes.

## Quick start

Requires Node.js and a [Gemini API key](https://ai.google.dev/).

```bash
git clone https://github.com/devinder-dev/AI-Assistant-App.git
cd AI-Assistant-App

npm install
echo "VITE_GEMINI_API_KEY=your_key_here" > .env

npm run dev        # http://localhost:5173
```

```bash
npm run test        # Vitest
npm run lint         # ESLint
npm run build         # tsc + vite build
```

<details>
<summary><b>Component & route structure</b> (click)</summary>

```
src/
├── App.tsx                  routes + global theme wrapper
├── contexts/
│   ├── AuthContext.tsx       context definition + useAuth hook
│   ├── AuthContextProvider.tsx  login/signup/quiz CRUD, all localStorage-backed
│   └── ThemeContext.tsx      light/dark, per-user
├── pages/
│   ├── Home.tsx               landing
│   ├── Login.tsx / Signup.tsx  auth forms
│   ├── Study.tsx               AI generation: prompt, fetch, parser, save
│   ├── CreateQuiz.tsx          manual quiz builder
│   ├── TakeQuiz.tsx            quiz player + results + detailed breakdown
│   └── Profile.tsx             quiz history, accuracy chart, account settings
├── components/
│   ├── AccuracyPieChart.tsx    recharts pie chart, correct vs incorrect
│   ├── Navbar.tsx, Card.tsx, Button.tsx, QuizCard.tsx
│   └── ProtectedRoute.tsx      redirects unauthenticated users to /login
└── utils/storage.ts           thin localStorage wrapper (users, current user id)
```

Every protected route (`/profile`, `/study`, `/create-quiz`, `/take-quiz/:id`)
goes through `ProtectedRoute`, which checks `AuthContext` and redirects to
`/login` if there's no signed-in user — there's no server session to check
against, so this is purely a client-side gate.

</details>

<details>
<summary><b>Why these choices, and the trade-offs</b> (click)</summary>

| Choice | Why | Trade-off accepted |
|---|---|---|
| React Context, not Redux | App is small enough that Context is plenty | Wouldn't scale past this size |
| `localStorage`, no backend | Lets the project stay focused on the frontend | No real security or multi-device sync — hashing the password (PBKDF2) stops a casual look at localStorage from handing over the raw password, but there's still no server to actually enforce a session |
| Plain-text prompt contract, not JSON mode | Simple to write and debug against | Parser has to defensively handle a model that ignores formatting |
| Vite (`rolldown-vite`) | Fast dev server and build | Newer/less battle-tested than stock Vite |
| Vitest + Testing Library | Modern, fast, easy to write against | Only wired up for one component so far — not a safety net yet |

</details>

<div align="center">

Built as a learning project — React, TypeScript, and a first real integration
with an LLM API.

</div>
