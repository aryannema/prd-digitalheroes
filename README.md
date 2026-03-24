# Golf Charity Subscription Platform

A subscription-based web application combining golf performance tracking, monthly prize draws, and charitable giving.

## Tech Stack

- **Frontend** — React + Tailwind CSS (Vite)
- **Backend** — Node.js + Express
- **Database** — MongoDB Atlas
- **Auth** — JWT
- **Payments** — Stripe
- **Deployment** — Vercel (frontend) + Render (backend)

## Features

- Subscription plans (monthly & yearly) via Stripe
- Stableford score tracking — rolling 5-score system
- Monthly draw engine with 3, 4, and 5-number match tiers
- Charity selection and contribution management
- Winner verification and payout tracking
- Admin dashboard — users, draws, charities, winners, analytics

## Getting Started

### Prerequisites

- Node.js v18+
- pnpm
- MongoDB Atlas account
- Stripe account (test mode)

### Backend Setup

```bash
cd server
pnpm install
cp .env.example .env
# Fill in your values in .env
pnpm dev
```

### Frontend Setup

```bash
cd client
pnpm install
pnpm dev
```

Frontend runs on `http://localhost:5173`
Backend runs on `http://localhost:5000`

## Environment Variables

See `server/.env.example` for required backend variables.

## Project Structure

```
├── client/               # React frontend
│   └── src/
│       ├── pages/        # Route-level components
│       ├── components/   # Reusable UI components
│       ├── context/      # Auth and global state
│       └── api/          # Axios API calls
├── server/               # Express backend
│   ├── models/           # Mongoose schemas
│   ├── routes/           # API route definitions
│   ├── controllers/      # Route logic
│   ├── middleware/        # Auth, admin, subscription guards
│   └── utils/            # Draw engine, prize calculator
```
