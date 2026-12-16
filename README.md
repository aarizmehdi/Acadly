<div align="center">
  <img src="public/favicon.svg" alt="Acadly Logo" width="96" height="96" />
  <h1>Acadly</h1>
  <p><strong>AI-powered academic workspace unifying syllabus parsing, milestone planning, context-aware tutoring, Pomodoro focus tracking, and cloud sync.</strong></p>

  <p>
    <a href="https://acadlyx.vercel.app"><strong>Live Application</strong></a>
    &nbsp;&bull;&nbsp;
    <a href="#what-it-is">Overview</a>
    &nbsp;&bull;&nbsp;
    <a href="#features">Features</a>
    &nbsp;&bull;&nbsp;
    <a href="#architecture">Architecture</a>
    &nbsp;&bull;&nbsp;
    <a href="#getting-started">Getting Started</a>
    &nbsp;&bull;&nbsp;
    <a href="#limitations">Limitations</a>
  </p>

  <p>
    <a href="https://acadlyx.vercel.app"><img src="https://img.shields.io/badge/Live-acadlyx.vercel.app-6366f1?style=for-the-badge&logo=vercel&logoColor=white" alt="Live on Vercel" /></a>
    <img src="https://img.shields.io/badge/React-19.0.1-0ea5e9?style=for-the-badge&logo=react&logoColor=white" alt="React 19" />
    <img src="https://img.shields.io/badge/TypeScript-5.8.2-3178c6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 5.8" />
    <img src="https://img.shields.io/badge/Vite-6.2.3-646cff?style=for-the-badge&logo=vite&logoColor=white" alt="Vite 6" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-4.1.14-06b6d4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" />
    <img src="https://img.shields.io/badge/Firebase-11.3.1-ffca28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase 11" />
    <img src="https://img.shields.io/badge/AI-Gemini_2.5_Pro_via_OpenRouter-10b981?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini 2.5 Pro via OpenRouter" />
  </p>
</div>

---

## Table of Contents

- [What It Is](#what-it-is)
- [Who It Is For & The Problem It Solves](#who-it-is-for--the-problem-it-solves)
- [How It Works](#how-it-works)
- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Interfaces, Routes & Data Schema](#interfaces-routes--data-schema)
- [Data Flow](#data-flow)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Deployment](#deployment)
- [Security & Privacy](#security--privacy)
- [Limitations](#limitations)
- [Roadmap](#roadmap)
- [Contributing, License & Author](#contributing-license--author)

---

## What It Is

### Plain Overview

**Acadly** is an AI study companion built by [Aariz Mehdi](https://aarizm.dev) that turns scattered syllabi, homework deadlines, and unstructured study hours into one synchronized workspace. Students sign in with Google, paste raw syllabus text or add courses manually, break heavy assignments into dated milestones with AI, track focused Pomodoro work blocks, and ask a planner-aware Study Assistant for guidance without switching tabs or losing context.

### Technical Overview

Acadly is a client-side Single-Page Application (SPA) built with **React 19**, **TypeScript 5.8**, **Vite 6**, and **Tailwind CSS 4**. Authentication and user state persistence run directly against **Firebase Authentication** (Google OAuth popup flow) and **Cloud Firestore** (`users/{uid}` documents) paired with immediate `localStorage` caching (`acadly_*` keys). All generative AI features, including syllabus extraction, assignment milestone decomposition, and conversational tutoring, run through a centralized `executeAICall` client dispatcher targeting **OpenRouter** (`https://openrouter.ai/api/v1/chat/completions`) using `google/gemini-2.5-pro`.

---

## Who It Is For & The Problem It Solves

### Target Audience

- **University and college students** juggling multiple courses, overlapping assignment deadlines, and multi-week projects.
- **Self-directed learners** who want structured syllabus ingestion, time-boxed study sessions, and an AI tutor aware of their active workload.

### Problem vs. Solution

| Academic Friction | How Acadly Solves It |
| :--- | :--- |
| **Manual syllabus entry** requires copying course codes, titles, and due dates one by one from PDFs or learning portals. | **AI Syllabus & Homework Parser** extracts structured courses, color accents, difficulty levels, and ISO due dates from pasted raw text, then previews them before merging into planner state. |
| **Large assignments cause procrastination** because single due dates hide intermediate execution steps. | **AI Milestone Breakdown** decomposes an assignment into dated sub-steps (`BrokenDownStep[]`) whose completion checkboxes automatically drive assignment progress percentages. |
| **Generic AI chatbots lack context** and require re-explaining enrolled courses and pending deadlines every session. | **Context-Aware Study Assistant** automatically injects your active courses and assignments into the system prompt alongside the last 10 chat messages. |
| **Disconnected timers** track minutes without connecting focus effort back to specific subjects or cumulative metrics. | **Course-Linked Pomodoro Timer** associates work blocks with enrolled courses, synthesizes an audio chime via the Web Audio API, logs `StudySession` records, and increments total study hours. |
| **Device lock-in** risks losing planner state when clearing cache or switching machines. | **Dual Persistence Layer** caches state locally in `localStorage` for instant load and merges updates to Cloud Firestore scoped to the signed-in Firebase UID. |

---

## How It Works

1. **Authenticate (`src/components/Login.tsx`, `src/hooks/useAuthState.ts`)**: Visitors arrive at `/login` and sign in via Firebase `signInWithPopup` using `GoogleAuthProvider`. Once `onAuthStateChanged` emits a `User`, `src/main.tsx` unlocks the protected `/` route.
2. **Hydrate or Onboard (`src/App.tsx`)**: On initial mount, Acadly reads `users/{user.uid}` from Cloud Firestore. Returning users immediately hydrate their courses, assignments, stats, study sessions, chat history, and profile. First-time users (no Firestore document yet) prefill their display name from Google Auth and complete a quick onboarding modal for name, major, and target GPA.
3. **Populate Courses & Deadlines**: Users either add courses and assignments manually via the Dashboard and Planner forms, or paste raw syllabus text into the **AI Syllabus Parser** tab to generate a course/assignment preview and merge it into state without duplicating existing course codes.
4. **Decompose Work into Milestones**: Expanding an assignment on the Dashboard or clicking **AI Plan Steps** in the Planner calls OpenRouter (`google/gemini-2.5-pro`) in JSON mode to generate dated sub-steps. Toggling individual milestones recalculates assignment completion from `0%` to `100%` and automatically flips completion status and stats at `100%`.
5. **Run Focus Blocks (`Study Timer`)**: Users pick a course (or General Unassigned Study), adjust the countdown length when paused, and run a 25-minute work block followed by a 5-minute break. Completing a work block triggers a Web Audio C-major arpeggio chime, appends a `StudySession`, increments `totalHoursStudied`, and switches to break mode.
6. **Chat with Course Context (`Study Assistant`)**: Every message sent in the Study Assistant tab packages the last 10 messages plus the user's current `courses` and `assignments` into the OpenRouter request, persisting the conversation to both `localStorage` and Firestore.

---

## Features

All features listed below are implemented in `src/`:

### Authentication, Onboarding & Personalization
- **Google OAuth Sign-In**: Dedicated animated login screen (`src/components/Login.tsx`) using Firebase `signInWithPopup` and `GoogleAuthProvider`, with GSAP perspective grid entrance, floating ambient orbs, card reveal, and shake feedback on sign-in errors.
- **Route Guarding**: `react-router-dom` routes (`/login` and `/`) redirect automatically based on `useAuthState` auth status.
- **First-Time Onboarding Modal**: Collects student name, major/course of study, and target GPA (`0` to `10`) when no existing Firestore document is found for the user.
- **System Settings Modal (`src/components/SettingsModal.tsx`)**: Live theme switcher (`Light Mode` / `Dark Mode`) and profile editor for name, major, and target GPA.

### Dashboard & Course Progress Tracking
- **Personalized Welcome Banner**: Displays student name, major/focus, current GPA vs. target GPA, and an active study mode indicator.
- **4-Card KPI Overview Grid**: Tracks Assignments Left (with proportional pending bar), Hours Studied, GPA Status, and Completed Tasks.
- **Active Timeline**: Displays incomplete assignments sorted chronologically by `dueDate`, color-coded by course accent bar, with difficulty badges (`easy`, `medium`, `hard`), progress percentage readouts, and expandable milestone checklists.
- **Course Management Sidebar**: Create courses with code, name, credits (`1` to `6`), and custom hex color; view per-course completion percentages and active task counts; delete courses (detaching `courseId` on linked assignments after confirmation).

### Study Planner & AI Milestone Breakdown
- **Dedicated Planner Tab**: Two-column grid of upcoming assignments alongside a Completed Tasks archive with one-click completion toggle and undo support.
- **Assignment Creation Form**: Captures title, course association, ISO due date, difficulty tier (`easy`, `medium`, `hard`), and rubric/description notes.
- **AI Plan Steps**: Generates structured `BrokenDownStep[]` milestones with target due dates via OpenRouter JSON output. Toggling individual steps dynamically updates `progress` (`0` to `100`) and syncs `stats.assignmentsCompleted`.

### AI Syllabus & Homework Parser
- **Raw Text Ingestion**: Accepts pasted syllabus sections, course schedules, or portal assignment lists.
- **Structured Extraction & Preview**: Requests JSON output containing `courses` (`name`, `code`, `color`) and `assignments` (`title`, `description`, `dueDate`, `courseCode`, `difficulty`), presenting a read-only review panel with **Discard** and **Integrate to Planner** actions before committing changes.
- **Deduplicated Integration**: Matches extracted course codes case-insensitively against existing courses so existing courses are reused rather than duplicated, then maps extracted assignments to the resolved `courseId`.

### Context-Aware AI Study Assistant
- **Synchronized Academic Context**: Injects current enrolled courses (`name` and `code`) and assignment titles into the system prompt on every query.
- **Sliding History Window**: Includes the last 10 chat messages (`chatMessages.slice(-10)`) for conversational continuity.
- **Persistent Thread & UI Feedback**: Saves chat history locally and in Firestore, auto-scrolls on new messages, displays animated typing indicators, renders `**bold**` inline emphasis, and surfaces inline connection errors if an API key is missing or a request fails.

### Pomodoro Study Timer & Web Audio Alerts
- **Dual-Mode Countdown**: Defaults to `25:00` focus blocks and `5:00` breaks, with inline editable minute inputs (`1` to `120`) while paused.
- **Course Attribution**: Associates timer blocks with any active course or unassigned general study.
- **Zero-Dependency Audio Alert (`playCompletionBeep`)**: Uses the browser `AudioContext` API to synthesize an ascending sine-wave chime (`C5`, `E5`, `G5`, `C6`) on timer completion or manual sound test.
- **Session & Hour Logging**: Completing a work block records a `StudySession` entry with timestamp and increments `pomodoroCount` and `stats.totalHoursStudied`.

### UI Motion, Styling & Theme Persistence
- **Pre-Render Theme Initialization**: `src/main.tsx` applies saved theme preferences from `localStorage` (`acadly_theme`, defaulting to `'dark'`) before React mounts.
- **Glassmorphic Design System (`src/index.css`)**: Custom `.glass-card`, `.glass-card-light`, neon glow utilities, shimmer keyframes, and `Space Grotesk` / `Inter` / `JetBrains Mono` typography.
- **Responsive Navigation**: Sticky scroll-reactive floating capsule navbar on desktop and horizontally scrollable pill bar on mobile viewports, paired with `motion/react` tab transitions.

---

## Architecture

Acadly operates as a serverless client-side SPA with zero custom backend processes. The React runtime handles UI state, routing, local caching, Firebase persistence, and direct HTTPS calls to OpenRouter.

```mermaid
flowchart TD
    User["Student Browser"] --> Router["React Router v7 (src/main.tsx)"]
    Router -->|"/login"| Login["Login View (GSAP + Google OAuth)"]
    Router -->|"/"| Guard{"useAuthState (Firebase Auth)"}
    Guard -->|"Unauthenticated"| Login
    Guard -->|"Authenticated"| App["Acadly Workspace (src/App.tsx)"]

    Login -->|"signInWithPopup"| FAuth["Firebase Authentication"]
    App -->|"auth.signOut"| FAuth

    App -->|"Cache local state"| LS["Browser LocalStorage"]
    App -->|"getDoc and setDoc users/uid"| FDB["Cloud Firestore"]
    FApp["src/firebase.ts"] -->|"isSupported check"| FA["Firebase Analytics"]

    App -->|"Dashboard and Planner"| Planner["Courses, Assignments and Milestones"]
    App -->|"Study Timer"| Timer["Pomodoro + Web Audio API"]
    App -->|"Chat, Parser and Milestones"| Dispatcher["executeAICall"]
    Dispatcher -->|"HTTPS POST OpenRouter"| OR["OpenRouter API"]
```

---

## Tech Stack

All dependency versions below are verified directly against `package.json`:

| Layer | Technology | Declared Version | Role in Codebase |
| :--- | :--- | :--- | :--- |
| **UI Framework** | React (`react`, `react-dom`) | `^19.0.1` | Component rendering, hooks, and application state (`src/App.tsx`, `src/main.tsx`) |
| **Language** | TypeScript (`typescript`) | `~5.8.2` | Strict static typing (`tsconfig.json`: `ES2022`, `react-jsx`, `noEmit`) |
| **Build Tool** | Vite (`vite`) | `^6.2.3` | Dev server and static production bundler (`vite.config.ts`) |
| **Vite React Plugin** | `@vitejs/plugin-react` | `^4.3.4` | Fast Refresh and JSX compilation |
| **Routing** | `react-router-dom` | `^7.2.0` | Client-side `/login` and `/` route guards |
| **Styling** | Tailwind CSS (`tailwindcss`, `@tailwindcss/vite`) | `^4.1.14` / `^4.0.0` | Utility-first styling, dark/light theme variant, glassmorphic utilities |
| **PostCSS Helper** | `autoprefixer` | `^10.4.21` | CSS vendor prefixing support |
| **Animations** | `motion` (Framer Motion) | `^12.23.24` | `AnimatePresence` tab transitions, onboarding overlay, expandable cards |
| **Animations** | `gsap` | `^3.15.0` | Login page 3D grid, floating ambient orbs, staggered reveal, error shake |
| **Icons** | `lucide-react` | `^0.546.0` | UI icons across navigation, KPI cards, planner, parser, timer, and settings |
| **Auth & Database** | `firebase` | `^11.3.1` | Google Auth (`firebase/auth`), Cloud Firestore (`firebase/firestore`), Analytics (`firebase/analytics`) |
| **AI Inference** | OpenRouter (`google/gemini-2.5-pro`) | External HTTP API | Direct `fetch` calls for chat, syllabus parsing, and assignment milestone planning |
| **Audio** | Browser Web Audio API | Browser Native | Synthesized C5-E5-G5-C6 timer completion chime |
| **Type Definitions** | `@types/node`, `@types/react`, `@types/react-dom` | `^22.14.0`, `^19.0.8`, `^19.0.3` | Node/Vite config and React 19 TypeScript definitions |
| **Hosting** | Vercel (`vercel.json`) | External Platform | Static Vite deployment (`dist/` output) |

---

## Repository Structure

```text
Acadly/
├── .env.example                 # Template env variable reference (see Environment Variables)
├── .gitignore                   # Ignores node_modules, build, dist, coverage, logs, and .env*
├── README.md                    # Project documentation
├── index.html                   # Root HTML document loading /favicon.svg and /src/main.tsx
├── metadata.json                # Application metadata manifest (name, description, capabilities)
├── package-lock.json            # Lockfile snapshot (see Limitations regarding manifest drift)
├── package.json                 # Authoritative dependencies, devDependencies, and npm scripts
├── public/
│   └── favicon.svg              # Custom vector brand mark used as app icon and hero logo
├── src/
│   ├── App.tsx                  # Main workspace: state, Firestore sync, AI dispatcher, all 5 tabs
│   ├── components/
│   │   ├── AcadlyLogo.tsx       # Reusable brand mark + wordmark header component
│   │   ├── Login.tsx            # GSAP-animated Google OAuth login screen
│   │   └── SettingsModal.tsx    # Modal for theme switching and user profile/GPA goal settings
│   ├── data.ts                  # Initial empty defaults (defaultCourses, defaultAssignments, defaultStats)
│   ├── firebase.ts              # Firebase app initialization (auth, googleProvider, db, analytics)
│   ├── hooks/
│   │   └── useAuthState.ts      # React hook wrapping Firebase onAuthStateChanged
│   ├── index.css                # Google Fonts, Tailwind v4 theme tokens, glassmorphic & neon styles
│   ├── main.tsx                 # React 19 root mount, pre-render theme setup, BrowserRouter routes
│   └── types.ts                 # TypeScript interfaces (Course, Assignment, ChatMessage, StudySession, etc.)
├── tsconfig.json                # TypeScript compiler options (ES2022, bundler resolution, @/* alias)
├── vercel.json                  # Vercel Vite build configuration (outputDirectory: "dist")
└── vite.config.ts               # Vite plugins (react, tailwindcss), @ alias, DISABLE_HMR support
```

---

## Interfaces, Routes & Data Schema

### Backend API Routes

Acadly has **no local server or custom `/api/*` HTTP endpoints** in this repository. All persistence and AI orchestration occur directly from the browser client.

### Client-Side Routes (`src/main.tsx`)

| Path | Access | Authenticated Behavior | Unauthenticated Behavior |
| :--- | :--- | :--- | :--- |
| `/login` | Public | Redirects to `/` | Renders `Login` (`src/components/Login.tsx`) |
| `/` | Protected | Renders `App` (`src/App.tsx`) | Redirects to `/login` |

### External AI Endpoint (`executeAICall` in `src/App.tsx`)

Acadly sends `POST https://openrouter.ai/api/v1/chat/completions` with `model: "google/gemini-2.5-pro"`, `temperature: 0.7`, `Authorization: Bearer <key>`, `HTTP-Referer: <window.location.origin>`, and `X-Title: "AcadlyX"`.

| Operation (`endpointType`) | Response Format | System Role & Expected Output Shape |
| :--- | :--- | :--- |
| `parse-syllabus` | `{ type: "json_object" }` | Extracts `{ courses: [{ name, code, color }], assignments: [{ title, description, dueDate, courseCode, difficulty }] }` where `dueDate` is `YYYY-MM-DD` and `difficulty` is `easy`, `medium`, or `hard`. |
| `plan-assignment` | `{ type: "json_object" }` | Breaks down an assignment title and due date relative to today into `{ steps: [{ title, dueDate, isCompleted: false }] }`. |
| `chat` | Plain text | Sends enrolled courses and assignment titles in the system prompt along with the last 10 chat messages (`user` / `assistant`) and returns `{ text }`. |

### Cloud Firestore & LocalStorage Schema

Each authenticated user maps to one Firestore document at **`users/{user.uid}`** (`src/App.tsx` and `src/types.ts`), mirrored in browser `localStorage`:

| Firestore Field | LocalStorage Key | TypeScript Type (`src/types.ts`) | Description |
| :--- | :--- | :--- | :--- |
| `courses` | `acadly_courses` | `Course[]` | `{ id, name, code, color, credits? }` |
| `assignments` | `acadly_assignments` | `Assignment[]` | `{ id, title, description, dueDate, courseId, isCompleted, difficulty, progress, brokenDownSteps?, aiPlanning? }` |
| `stats` | `acadly_stats` | `UserStats` | `{ totalHoursStudied, assignmentsCompleted, gpaGoal, currentGpa }` |
| `studySessions` | `acadly_sessions` | `StudySession[]` | `{ id, courseId, durationMinutes, timestamp, notes? }` |
| `userName` | `acadly_user_name` | `string` | Personalized student display name |
| `major` | `acadly_major` | `string` | Academic major or study focus |
| `chatMessages` | `acadly_chats` | `ChatMessage[]` | `{ id, role: 'user' \| 'model', text, timestamp }` |
| `aiConfig` | `acadly_ai_config` | `AIConfig` | `{ provider, apiKey, endpoint, model }` |
| *(local only)* | `acadly_theme` | `'dark' \| 'light'` | Interface theme preference |

---

## Data Flow

```mermaid
sequenceDiagram
    participant U as Student
    participant UI as React UI
    participant LS as LocalStorage
    participant FS as Firestore
    participant OR as OpenRouter

    U->>UI: Sign in via Google
    UI->>FS: getDoc(users/uid)
    alt Existing user doc
        FS-->>UI: Hydrate courses, assignments, stats, sessions, chats
    else New user
        UI-->>U: Show Onboarding Modal
        U->>UI: Submit name, major, target GPA
    end

    U->>UI: Edit course, task, or timer completion
    UI->>LS: Write acadly_* key immediately
    UI->>FS: setDoc(users/uid, field, merge)

    U->>UI: Trigger AI (Chat, Syllabus Parser, or Milestones)
    UI->>OR: POST /chat/completions (google/gemini-2.5-pro)
    OR-->>UI: JSON steps, parsed curriculum, or tutor reply
    UI->>LS: Persist updated assignments and chats
    UI->>FS: Sync merged updates to Firestore
```

1. **Initialization & Hydration**: `src/main.tsx` sets the initial `.dark` class from `acadly_theme`. When `useAuthState` yields an authenticated `User`, `App` loads initial values from `localStorage` and concurrently fetches `users/{user.uid}` via `getDoc`. Once the Firestore fetch finishes (`dataLoaded = true`), Firestore fields override local defaults.
2. **Write-Through Persistence (`syncToFirestore`)**: State hooks for courses, assignments, stats, study sessions, user name, major, chat messages, and `aiConfig` invoke `syncToFirestore`. Every mutation updates `localStorage` immediately and, when `dataLoaded` is `true`, persists the changed top-level field to Firestore using `setDoc(..., { merge: true })`.
3. **Timer Completion Pipeline**: On countdown completion in `'work'` mode, `App` triggers `playCompletionBeep()`, prepends a `StudySession` (`durationMinutes: 25`), increments `stats.totalHoursStudied` by `Number((prev + 25 / 60).toFixed(1))`, increments `pomodoroCount`, and transitions to a 5-minute break state. State effects automatically write the new session and stats to `localStorage` and Firestore.

---

## Getting Started

### Prerequisites

- **Node.js** and **npm** (repository uses Vite 6 and `@types/node` `^22.14.0`)
- **OpenRouter API Key** with access to `google/gemini-2.5-pro`
- **Firebase Project** with **Google Authentication** and **Cloud Firestore** enabled

### Local Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/aarizmehdi/Acadly.git
   cd Acadly
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   Create a `.env.local` file in the project root (automatically ignored by `.gitignore`) and set your OpenRouter API key:
   ```env
   VITE_OPENROUTER_API_KEY="your_openrouter_api_key"
   ```

4. **Configure Firebase (`src/firebase.ts`)**
   Replace the `firebaseConfig` object in `src/firebase.ts` with your own Firebase project's web app credentials (`apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId`, `appId`, `measurementId`), and ensure Google sign-in is enabled in your Firebase Console.

5. **Run the development server**
   ```bash
   npm run dev
   ```
   This executes `vite` (serving on Vite's default local port unless overridden with CLI flags).

6. **Typecheck and production build**
   ```bash
   npm run lint
   npm run build
   ```
   - `npm run lint` runs `tsc --noEmit` across the TypeScript codebase.
   - `npm run build` runs `vite build`, outputting static production assets into `dist/`.

---

## Environment Variables

Per project security practices, only variable **names** are listed below:

| Variable Name | Used By | Required | Purpose |
| :--- | :--- | :--- | :--- |
| `VITE_OPENROUTER_API_KEY` | `src/App.tsx` (`import.meta.env.VITE_OPENROUTER_API_KEY`) | Yes (for AI features) | Bearer token passed to OpenRouter `/api/v1/chat/completions` for chat, syllabus parsing, and assignment breakdowns. |
| `DISABLE_HMR` | `vite.config.ts` (`process.env.DISABLE_HMR`) | Optional | Set to `true` to disable Vite HMR and file watching during automated edits. |
| `GEMINI_API_KEY` | `.env.example` (template artifact) | No | Documented in `.env.example` from an upstream template; not read by `src/` runtime code. |
| `APP_URL` | `.env.example` (template artifact) | No | Documented in `.env.example` from an upstream template; not read by `src/` runtime code. |

---

## Deployment

Acadly includes a preconfigured `vercel.json` for static deployment on **Vercel**:

```json
{
  "framework": "vite",
  "buildCommand": "vite build",
  "outputDirectory": "dist"
}
```

### Deploying to Vercel

1. Import the repository into Vercel.
2. Confirm the Framework Preset resolves to **Vite** (`vite build`, output directory `dist`).
3. Add `VITE_OPENROUTER_API_KEY` in **Project Settings > Environment Variables**.
4. Ensure your Vercel production domain (such as `acadlyx.vercel.app`) is added to **Firebase Console > Authentication > Settings > Authorized domains** so Google OAuth popups succeed.
5. Deploy.

---

## Security & Privacy

- **Route & Auth Protection**: All application views under `/` require a verified Firebase Auth session resolved via `onAuthStateChanged` (`src/hooks/useAuthState.ts`). Unauthenticated visitors are redirected to `/login`.
- **Per-User Data Isolation**: Firestore reads and writes target `users/{user.uid}`, keeping each authenticated user's state under their Firebase UID document.
- **Client-Side Key Handling**: Because Acadly runs as a 100% static Vite SPA, any `VITE_OPENROUTER_API_KEY` configured at build time is embedded in client-side bundle code and sent directly from the user's browser to `https://openrouter.ai/api/v1/chat/completions`. For multi-user public deployments where key confidentiality or strict rate limiting is required, move OpenRouter calls behind a serverless proxy before distributing a shared key.
- **Browser Storage**: User courses, assignments, stats, study sessions, theme preference, and chat transcripts are cached in browser `localStorage` under `acadly_*` keys alongside Cloud Firestore sync. Signing out triggers `auth.signOut()` without wiping local `localStorage` entries.
- **Firebase Analytics**: Conditionally initialized in `src/firebase.ts` only when `isSupported()` resolves `true`.
- **Git Secret Hygiene**: `.gitignore` excludes `.env*` files while keeping `.env.example` tracked.

---

## Limitations

Specific technical boundaries observed directly in the current codebase:

- **Client-Side OpenRouter Key Exposure**: `executeAICall` (`src/App.tsx`) runs directly in the browser using `VITE_OPENROUTER_API_KEY`; there is no backend `/api` proxy in the repository to conceal API credentials from browser inspection.
- **Unwired `AIConfig` UI Controls**: `src/types.ts` defines `AIConfig` (`provider`, `apiKey`, `endpoint`, `model`) and `SettingsModalProps` accepts `aiConfig`/`setAiConfig`, but `SettingsModal.tsx` currently renders only Theme and Personalization controls. `executeAICall` always calls OpenRouter with `google/gemini-2.5-pro`, while the Tutor header still displays a static `"Acadly Cloud (3.5-flash)"` label when `provider === 'built-in'`.
- **Hardcoded Timer Credit Duration**: Editing `timerMinutes` before starting the Study Timer changes the countdown length, but completing a `'work'` cycle always logs `durationMinutes: 25` and adds `25 / 60` hours to `stats.totalHoursStudied` (`src/App.tsx`).
- **Hardcoded Firebase Config & External Rules**: `src/firebase.ts` stores the Firebase web config object inline rather than reading environment variables, and no `firestore.rules` file is committed in the repository to inspect database access rules locally.
- **No In-Place Editing or Current GPA Input**: Existing courses and assignments can be created, toggled complete, broken into milestones, or deleted, but cannot be edited inline. `stats.currentGpa` defaults to `0.0` with no dedicated input field in onboarding or settings.
- **Theme Class Synchronization**: `src/main.tsx` toggles `.dark` on `document.documentElement` during startup, whereas `src/App.tsx` toggles `.light` on theme changes; while most components switch styling via the `isDark` state variable, `dark:` utility classes follow the initial `<html>` class state.
- **Minimal Chat Formatting & Strict JSON Parsing**: Chat messages parse only `**bold**` syntax (via `dangerouslySetInnerHTML`) rather than full Markdown or LaTeX math, and `executeAICall` passes AI responses straight to `JSON.parse()` without stripping fenced markdown blocks if returned.
- **Deep-Link Reload on Static Hosting**: `vercel.json` does not define a rewrite rule redirecting `/login` back to `/index.html` on direct hard refreshes.
- **Lockfile & Template Drift / No Test Suite**: `package-lock.json` contains legacy package entries (`express`, `openai`, `@google/genai`, `dotenv`, `tsx`) and version ranges differing from `package.json`; `.env.example` references `GEMINI_API_KEY` and `APP_URL` rather than `VITE_OPENROUTER_API_KEY`; and no automated unit or end-to-end test runner is configured in `package.json`.

---

## Roadmap

The following directions are **(Planned)** based on existing type definitions, configuration flags, and architectural boundaries present in the codebase:

- **(Planned)** **Server-Side AI Proxy**: Move `executeAICall` off the browser to a serverless API route (aligned with `MAJOR_CAPABILITY_SERVER_SIDE_GEMINI_API` in `metadata.json`) so API keys remain strictly server-side with rate limiting and sanitized error handling.
- **(Planned)** **Custom AI Provider Settings UI**: Surface inputs for `provider`, `apiKey`, `endpoint`, and `model` inside `src/components/SettingsModal.tsx` to activate the existing `AIConfig` state and Firestore field.
- **(Planned)** **Dynamic Study Session Duration Logging**: Record actual elapsed focus minutes in `StudySession.durationMinutes` and `UserStats.totalHoursStudied` when users customize timer block durations.
- **(Planned)** **Full Markdown & LaTeX Tutor Rendering**: Replace the regex bold parser with sanitized Markdown and mathematical rendering inside the Study Assistant chat.
- **(Planned)** **In-Place Course/Assignment Editing & Current GPA Controls**: Add edit modals for courses/assignments and editable or calculated `currentGpa` tracking.
- **(Planned)** **SPA Routing Rewrite & Infrastructure Hygiene**: Add Vercel SPA fallback rewrites in `vercel.json`, commit `firestore.rules`, align `.env.example` and `package-lock.json` with `package.json`, and add automated unit and end-to-end test coverage.

---

## Contributing, License & Author

### Contributing

1. Fork the repository and create a feature branch.
2. Install dependencies with `npm install` and verify changes locally via `npm run dev`.
3. Confirm TypeScript checks and production bundling pass with zero errors:
   ```bash
   npm run lint
   npm run build
   ```
4. Open a pull request describing the change, affected files, and verification steps.

### License

`package.json` designates this package as `"private": true`, and no `LICENSE` file is currently included in the repository.

### Author

Built by **Aariz Mehdi** ([aarizm.dev](https://aarizm.dev)) &bull; Live Product: [acadlyx.vercel.app](https://acadlyx.vercel.app)
