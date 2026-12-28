<div align="center">
  <img src="client/public/orbi.png" width="96" alt="Orbi logo" />

  # Orbi

  *Full-stack multimodal AI conversational assistant powered by Google Gemini*

  [![CI](https://img.shields.io/github/actions/workflow/status/danialzaree/orbi/ci.yml?style=flat-square&label=CI)](https://github.com/danialzaree/orbi/actions/workflows/ci.yml)
  [![React Doctor](https://img.shields.io/github/actions/workflow/status/danialzaree/orbi/react-doctor.yml?style=flat-square&label=React%20Doctor)](https://github.com/danialzaree/orbi/actions/workflows/react-doctor.yml)
  [![Node.js](https://img.shields.io/badge/Node.js-%3E%3D20.19-3c873a?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org)
  [![React](https://img.shields.io/badge/React-19-149eca?style=flat-square&logo=react&logoColor=white)](https://react.dev)
  [![Live App](https://img.shields.io/badge/Live-chat.orbiai.ir-1447e6?style=flat-square)](https://chat.orbiai.ir)

  [Demo](#demo) • [Features](#features) • [Architecture](#architecture) • [Getting Started](#getting-started) • [API Reference](#api-reference) • [Deployment](#deployment)
</div>

Orbi is a full-stack conversational AI web application built with React 19, Express 5, and MongoDB. It pairs Google Gemini's multimodal capabilities with rich Markdown, syntax-highlighted code, LaTeX math rendering, persistent chat sessions, and hardened authentication.

## Demo

https://github.com/user-attachments/assets/3ba4087f-4c9d-497d-96dd-23cfacf1a161

## Features

- **Multimodal AI with Automatic Fallback** — Send text alongside images, videos, and documents (up to 10 attachments, 10 MB per file). Requests automatically fall back across `gemini-2.5-flash` → `gemini-2.0-flash` → `gemini-1.5-flash` with a 45-second timeout guard.
- **Rich Markdown, Code & Math** — Renders GitHub Flavored Markdown, Shiki syntax highlighting with one-click copy, and KaTeX formulas (`remark-math` + `rehype-katex`), styled with Satoshi and Vazirmatn fonts for clean English and Persian typography.
- **Persistent Chat History** — MongoDB-backed conversations with full support for creating, loading, renaming, deleting, and rolling back the last message.
- **Hardened Authentication** — Supports Google OAuth 2.0 (`@react-oauth/google`) and Email + Password registration with 4-digit OTP verification via Resend, 5-attempt brute-force lockout, 60-second resend cooldown, bcrypt hashing, and 15-day JWT sessions.
- **Security by Default** — Custom security headers (HSTS, `X-Content-Type-Options: nosniff`, `SAMEORIGIN`, OAuth-safe `COOP`), dual-tier rate limiting (100 req / 10 min for API; 20 req / 15 min for auth), ReDoS-safe Base64 Data URI parsing, NoSQL injection defenses, and production error masking.
- **Automated Quality Checks** — Vitest frontend tests, Node.js native `node:test` backend tests, ESLint 9 flat configs, Prettier, Dependabot, and GitHub Actions CI.

## Architecture

```mermaid
flowchart LR
    Client["React 19 + Vite SPA\n(Tailwind CSS v4, Shiki, KaTeX)"]
    API["Express 5 REST API\n(JWT, Rate Limit, Security Headers)"]
    Gemini["Google Gemini API\n(2.5 → 2.0 → 1.5 Flash)"]
    Mongo["MongoDB\n(Users & Chat History)"]
    Auth["Google OAuth & Resend\n(SSO & Email OTP)"]

    Client -- "HTTPS / JSON" --> API
    API --> Gemini
    API --> Mongo
    API --> Auth
```

### Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, Vite 7, Tailwind CSS v4, Wouter, Axios, Lucide React, Shiki, KaTeX |
| **Backend** | Node.js (`>=20.19`), Express 5, Mongoose 9, Google Generative AI SDK, Resend, JWT, BcryptJS |
| **Database** | MongoDB (Atlas or local instance) |
| **Testing & CI** | Vitest, Node.js Test Runner (`node:test`), ESLint 9, Prettier, GitHub Actions, React Doctor |

<details>
<summary><strong>Project Structure</strong></summary>

```text
orbi/
├── .github/
│   ├── dependabot.yml              # Automated dependency updates
│   └── workflows/
│       ├── ci.yml                  # Lint, test, audit, and build pipeline
│       └── react-doctor.yml        # React code health checks
├── client/                         # React 19 + Vite SPA
│   ├── public/                     # Static icons, logos, and self-hosted fonts
│   ├── src/
│   │   ├── assets/                 # Brand media and illustrations
│   │   ├── components/             # Chat, Sidebar, Auth, OTP, Modals, Settings
│   │   ├── context/                # AuthContext and global session state
│   │   ├── lib/                    # Shared client utilities and unit tests
│   │   ├── services/               # Configured Axios API client
│   │   ├── App.jsx                 # Application layout and Wouter routes
│   │   └── main.jsx                # Root entry point
│   ├── .env.example                # Client environment template
│   ├── vercel.json                 # Vercel SPA rewrite rules
│   └── vite.config.js              # Vite proxy, chunk splitting, and Vitest config
├── server/                         # Express 5 REST API
│   ├── controllers/                # Auth and chat request handlers
│   ├── middleware/                 # Auth guard, rate limiters, security headers
│   ├── models/                     # Mongoose schemas (User, Chat)
│   ├── routes/                     # /api/auth and /api/chat routers
│   ├── utils/                      # Validators, Data URI helpers, and unit tests
│   ├── .env.example                # Server environment template
│   └── server.js                   # Express app bootstrap and MongoDB connection
└── package.json                    # Root orchestration scripts
```

</details>

## Getting Started

### Prerequisites

- **Node.js** `>=20.19.0` (tested on Node 20 LTS and 22 LTS)
- **MongoDB** (local instance or [MongoDB Atlas](https://www.mongodb.com/atlas))
- **Google AI Studio API Key** ([get one here](https://aistudio.google.com/apikey))
- **Google Cloud OAuth 2.0 Credentials** (for Google Sign-In)
- **Resend API Key** *(optional for local dev — OTP codes are logged to the server console when unset)*

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/danialzaree/orbi.git
   cd orbi
   ```

2. Install dependencies for the root workspace, client, and server:

   ```bash
   npm install
   npm install --prefix client
   npm install --prefix server
   ```

### Configuration

Copy the example environment files for both the server and client:

```bash
cp server/.env.example server/.env
cp client/.env.example client/.env
```

#### Server (`server/.env`)

| Variable | Required | Description | Example |
| --- | :---: | --- | --- |
| `PORT` | No | Server listening port | `5000` |
| `CLIENT_URL` | No | Allowed frontend origin for CORS | `https://chat.orbiai.ir` |
| `MONGO_URI` | Yes | MongoDB connection string | `mongodb://localhost:27017/orbi` |
| `GEMINI_API_KEY` | Yes | Google Gemini API key | `AIzaSy...` |
| `JWT_SECRET` | Yes | Secret for signing JWTs (min 32 chars) | `your_secure_random_string` |
| `GOOGLE_CLIENT_ID` | For OAuth | Google OAuth 2.0 Web Client ID | `123456...apps.googleusercontent.com` |
| `GOOGLE_CLIENT_SECRET` | For OAuth | Google OAuth 2.0 Client Secret | `GOCSPX-...` |
| `RESEND_API_KEY` | For Email | Resend API key for OTP emails | `re_...` |
| `EMAIL_FROM` | No | Sender name and address for OTP emails | `"Orbi <support@orbiai.ir>"` |

#### Client (`client/.env`)

| Variable | Description | Default |
| --- | --- | --- |
| `VITE_API_BASE_URL` | Backend API base URL | Empty in dev (uses Vite proxy); defaults to `https://orbiai.ir/api` in production |
| `VITE_GOOGLE_CLIENT_ID` | Google OAuth 2.0 Web Client ID | — |

> [!TIP]
> Leave `VITE_API_BASE_URL` empty during local development so Vite proxies `/api` requests directly to `http://localhost:5000`.

> [!WARNING]
> Never place server secrets (`MONGO_URI`, `JWT_SECRET`, `GEMINI_API_KEY`, etc.) in `client/.env`. Every `VITE_`-prefixed variable is bundled into public client assets.

### Running Locally

Start both the Express API (`http://localhost:5000`) and the Vite dev server (`http://localhost:5173`) concurrently:

```bash
npm run dev
```

Or start each service in its own terminal:

```bash
npm run start-server
npm run start-client
```

### Workspace Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Run backend and frontend concurrently in development mode |
| `npm test` | Run backend (`node:test`) and frontend (`vitest`) test suites |
| `npm run lint` | Run ESLint across server and client |
| `npm run format` | Format the workspace with Prettier |
| `npm run build` | Build the production frontend bundle into `client/dist/` |

## API Reference

All `/api/chat` endpoints and `/api/auth/me` require an `Authorization: Bearer <token>` header.

| Method | Endpoint | Auth | Description |
| --- | --- | :---: | --- |
| `GET` | `/api/health` | — | Health check returning server status and timestamp |
| `POST` | `/api/auth/google` | — | Sign in or register via Google OAuth authorization code |
| `POST` | `/api/auth/login` | — | Sign in with email and password |
| `POST` | `/api/auth/register-otp` | — | Request a 4-digit email verification OTP |
| `POST` | `/api/auth/register-verify` | — | Verify OTP and complete local registration |
| `GET` | `/api/auth/me` | Required | Retrieve the authenticated user's profile |
| `GET` | `/api/chat` | Required | List all chats for the current user |
| `POST` | `/api/chat` | Required | Send a text or multimodal message and receive a Gemini response |
| `GET` | `/api/chat/:id` | Required | Fetch full message history for a chat |
| `PATCH` | `/api/chat/:id/rename` | Required | Rename an existing chat |
| `DELETE` | `/api/chat/:id` | Required | Delete a chat |
| `DELETE` | `/api/chat/:id/last` | Required | Remove the last message from a chat |

## Deployment

### Frontend (Vercel)

The `client` workspace includes `client/vercel.json` for SPA routing rewrites.

1. Import the repository in Vercel and set **Root Directory** to `client`.
2. Configure `VITE_API_BASE_URL` and `VITE_GOOGLE_CLIENT_ID`.
3. Use `npm run build` as the build command and `dist` as the output directory.

### Backend (Node.js / VPS / Cloud)

> [!IMPORTANT]
> In production (`NODE_ENV=production`), the server exits on startup if `MONGO_URI`, `JWT_SECRET`, or `GEMINI_API_KEY` is missing.

1. Set `NODE_ENV=production` and configure all required environment variables from `server/.env.example`.
2. Start the server:

   ```bash
   npm start --prefix server
   ```
