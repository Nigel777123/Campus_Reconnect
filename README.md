# Campus Reconnect — Campus Lost & Found Platform

A full-stack web application that helps university students report, search, verify, and recover lost or found items on campus. Built with **React 19**, **TypeScript**, **Tailwind CSS v4**, **Express**, and **SQLite (`better-sqlite3`)**.

## Features

- **Campus Email Authentication:** Student registration and login secured with `scrypt` password hashing, HS256 JWT authentication, and configurable campus email domain enforcement (`CAMPUS_EMAIL_DOMAIN`).
- **Lost & Found Listings with Photo Upload:** Post lost or found items with images, category, campus location, date, and contact details.
- **Search & Multi-Criteria Filtering:** Filter items by status (`lost` / `found`), category, keyword search, and resolution state.
- **Verification-Question Claims:** Item finders can attach custom verification questions so claimants must prove ownership before a claim is approved.
- **In-App Claim Messaging:** Private claim-scoped messaging between finder and claimant to coordinate safe handoffs.
- **User Dashboard & Notifications:** Track posted items, submitted claims, and real-time claim/message notifications.
- **Admin Moderation Portal:** Role-protected `/admin` dashboard to review platform stats, manage users/roles, and moderate item listings.

## Tech Stack

- **Frontend:** React 19, TypeScript, React Router, Tailwind CSS v4, Motion, Lucide React, Vite
- **Backend:** Node.js, Express, `tsx` (integrated Vite dev middleware + static production serving)
- **Database:** SQLite via `better-sqlite3` (auto-initialized on startup as `lost_and_found.db`)

## Project Structure

```text
├── server.ts                 # Express API server, SQLite schema, auth, and Vite integration
├── src/
│   ├── api.ts                # Typed REST API client
│   ├── contexts/             # AuthContext
│   ├── components/           # Layout, ItemCard, ItemFilters, ImageUpload, ClaimModal, Notification, ProtectedRoute
│   └── pages/                # Home, PostItem, ItemDetail, Dashboard, Admin, Login, Register, NotFound
├── .env.example              # Environment variable template
└── package.json
```

## Quick Start

### Prerequisites

- Node.js 20+ and npm

### 1. Clone & Install

```bash
git clone https://github.com/Nigel777123/Campus_Reconnect.git
cd Campus_Reconnect
npm install
```

### 2. Configure Environment Variables

```bash
cp .env.example .env
```

Update `.env` with your values:

| Variable | Description | Default |
| :--- | :--- | :--- |
| `JWT_SECRET` | Secret key for signing HS256 auth tokens | `campus_reconnect_secret_2024` |
| `CAMPUS_EMAIL_DOMAIN` | Campus email domain allowed for registration | `university.edu` |

### 3. Run Locally

```bash
npm run dev
```

The app and API will start at [http://localhost:3000](http://localhost:3000). The SQLite database (`lost_and_found.db`) is created and initialized automatically on first run.

## Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Express + Vite development server on port `3000` |
| `npm run build` | Build the production frontend bundle (`dist/`) |
| `npm run lint` | Run TypeScript type-checking (`tsc --noEmit`) |
| `npm run preview` | Preview the production frontend bundle |
| `npm run clean` | Remove the `dist/` directory |

## API Overview

| Group | Endpoints |
| :--- | :--- |
| **Auth** | `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/me` |
| **Items** | `GET /api/items`, `POST /api/items`, `GET /api/items/:id`, `PATCH /api/items/:id`, `DELETE /api/items/:id` |
| **Claims** | `GET /api/items/:id/claims`, `POST /api/items/:id/claims`, `PATCH /api/claims/:id` |
| **Messages** | `GET /api/messages/:claimId`, `POST /api/messages/:claimId` |
| **Dashboard & Notifications** | `GET /api/dashboard`, `GET /api/notifications`, `PATCH /api/notifications/read-all` |
| **Admin** | `GET /api/admin/items`, `GET /api/admin/users`, `PATCH /api/admin/users/:id/role`, `DELETE /api/admin/items/:id`, `GET /api/admin/stats` |
