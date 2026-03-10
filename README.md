# CollabIt — Project Collaboration & Management Platform

> A modern, full-featured project management web application that helps teams collaborate efficiently with real-time messaging, task tracking, file sharing, and more.

**Live Demo:** [collabit-nu.vercel.app](https://collabit-nu.vercel.app)

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
- [Running the Project](#running-the-project)
- [Running Tests](#running-tests)
- [Deployment](#deployment)
  - [Vercel (Recommended)](#vercel-recommended)
  - [Docker](#docker)
- [Project Structure](#project-structure)
- [Contributing](#contributing)

---

## Features

- **Project Management** — Create and manage projects, track members, send invitations, and browse project files with a built-in file explorer.
- **Task Management** — Create tasks with detailed forms, track completion status, add attachments, and filter/organize by priority or date.
- **Real-Time Messaging** — Direct messaging and team-wide chat powered by WebSocket (Socket.IO), with unread-message tracking and live updates.
- **Team Collaboration** — Invite collaborators via email or link, manage project members, and view teammate profiles with activity badges.
- **Calendar & Scheduling** — Visualise tasks and events on a calendar view with date-based filtering.
- **File Management** — Drag-and-drop file uploads at both project and task level via UploadThing integration.
- **User Accounts & Authentication** — Secure authentication with NextAuth, supporting credentials login plus GitHub and Google OAuth.
- **Dashboard** — Personalised overview of projects, tasks, recent messages, and quick-access shortcuts.
- **Subscription & Billing** — Stripe integration for subscription plans (toggleable for development/staging).
- **Theme Support** — Full dark/light mode with CSS-variable-based theming and smooth animations.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | [Next.js 15](https://nextjs.org/) (App Router, Turbopack) |
| Language | [TypeScript 5](https://www.typescriptlang.org/) |
| Styling | [Tailwind CSS 4](https://tailwindcss.com/), [Shadcn/ui](https://ui.shadcn.com/), [Radix UI](https://www.radix-ui.com/) |
| Animation | [Framer Motion](https://www.framer.com/motion/) |
| Icons | [Lucide React](https://lucide.dev/) |
| Forms | [React Hook Form](https://react-hook-form.com/) + [Zod](https://zod.dev/) |
| Auth | [NextAuth.js](https://next-auth.js.org/) |
| Real-Time | [Socket.IO Client](https://socket.io/) |
| File Uploads | [UploadThing](https://uploadthing.com/) |
| Payments | [Stripe](https://stripe.com/) |
| Testing | [Jest](https://jestjs.io/) + [React Testing Library](https://testing-library.com/) |
| Deployment | [Vercel](https://vercel.com/) / [Docker](https://www.docker.com/) |

**Backend API:** Hosted on [Render](https://render.com/) — `https://project-management-api-e6xs.onrender.com`

---

## Getting Started

### Prerequisites

- **Node.js** ≥ 18.x
- **npm** ≥ 9.x (or your preferred package manager)
- A running instance of the CollabIt backend API (or use the hosted Render instance)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/ManishPrakkash/CollabIt.git
cd CollabIt

# 2. Install dependencies
npm install
```

### Environment Variables

Create a `.env.local` file in the project root and add the following variables:

```env
# Backend API
NEXT_PUBLIC_API_URL=https://project-management-api-e6xs.onrender.com
NEXT_PUBLIC_WS_URL=https://project-management-api-e6xs.onrender.com

# NextAuth
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=<generate-a-secure-random-string>
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Feature flags (recommended for local development)
NEXT_PUBLIC_DISABLE_EMAIL_VERIFICATION=true
NEXT_PUBLIC_DISABLE_SUBSCRIPTION=true

# OAuth providers (optional — for social login)
GITHUB_CLIENT_ID=<your-github-client-id>
GITHUB_CLIENT_SECRET=<your-github-client-secret>
GOOGLE_CLIENT_ID=<your-google-client-id>
GOOGLE_CLIENT_SECRET=<your-google-client-secret>

# File uploads (UploadThing)
UPLOADTHING_SECRET=<your-uploadthing-secret>
UPLOADTHING_APP_ID=<your-uploadthing-app-id>

# Payments (Stripe — only needed if DISABLE_SUBSCRIPTION is false)
STRIPE_SECRET_KEY=<your-stripe-secret-key>
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=<your-stripe-publishable-key>
```

Generate a secure `NEXTAUTH_SECRET`:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

> See [`DEPLOYMENT_CONFIG.md`](./DEPLOYMENT_CONFIG.md) and [`DEPLOYMENT.md`](./DEPLOYMENT.md) for complete environment variable references and deployment-specific configuration.

---

## Running the Project

```bash
# Development server (hot-reloading with Turbopack)
npm run dev
# → http://localhost:3000

# Production build
npm run build

# Start production server
npm start

# Lint the codebase
npm run lint
```

---

## Running Tests

```bash
# Run all tests
npm test

# Run tests in watch mode (re-runs on file changes)
npm run test:watch

# Generate a coverage report
npm run test:coverage
```

Tests use **Jest** with a **jsdom** environment. The setup file (`jest.setup.js`) pre-configures mocks for Next.js routing, NextAuth, Socket.IO, Framer Motion, UploadThing, and Stripe so that components can be tested in isolation.

Coverage reports are written to the `coverage/` directory in text, LCOV, and HTML formats.

---

## Deployment

### Vercel (Recommended)

1. Push your code to a GitHub repository.
2. Import the repository in the [Vercel dashboard](https://vercel.com/new).
3. Add all required environment variables in **Project → Settings → Environment Variables** (use production values, e.g., set `NEXTAUTH_URL` to your Vercel domain).
4. Deploy — Vercel will run `npm run build` automatically.

> The `vercel.json` in the repository pre-configures the build command, output directory, region (`iad1`), and long-lived cache headers for static assets.

### Docker

```bash
# Build the image
docker build -t collabit-frontend .

# Run the container
docker run -p 3000:3000 \
  -e NEXT_PUBLIC_API_URL=https://project-management-api-e6xs.onrender.com \
  -e NEXTAUTH_URL=http://localhost:3000 \
  -e NEXTAUTH_SECRET=<your-secret> \
  collabit-frontend
```

> See [`BACKEND_CONNECTION.md`](./BACKEND_CONNECTION.md) for WebSocket and CORS configuration when connecting to a custom backend.

---

## Project Structure

```
CollabIt/
├── app/                  # Next.js App Router pages & API routes
│   ├── (workspace)/      # Protected workspace/dashboard routes
│   ├── api/              # Backend proxy & API handlers
│   └── auth/             # Authentication pages (sign-in, sign-up, …)
├── components/           # React components
│   ├── ui/               # Shadcn/ui base components
│   ├── dashboard/        # Dashboard views
│   ├── projects/         # Project management UI
│   ├── tasks/            # Task management UI
│   ├── messages/         # Chat & messaging UI
│   ├── calendar/         # Calendar view
│   └── …
├── hooks/                # Custom React hooks
├── lib/                  # Shared utilities (API client, auth helpers, …)
├── public/               # Static assets
├── middleware.ts         # Auth-based route protection
├── Dockerfile            # Docker image definition
├── vercel.json           # Vercel deployment config
├── DEPLOYMENT.md         # Full deployment guide
├── DEPLOYMENT_CONFIG.md  # Quick environment variable reference
└── BACKEND_CONNECTION.md # Backend integration guide
```

---

## Contributing

Contributions are welcome! Please open an issue or submit a pull request.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "feat: add your feature"`
4. Push to your fork: `git push origin feature/your-feature-name`
5. Open a Pull Request against `main`.

Please make sure `npm run lint` and `npm test` pass before submitting your PR.
