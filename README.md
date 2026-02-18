# 📈Stock Market Tracker

An AI-powered stock market application built with **Next.js 15**, **Better Auth**, **Inngest**, and **Shadcn UI**. Track real-time prices, set personalized alerts, explore company insights, manage watchlists, and automate event-driven workflows for notifications and analytics.

---

## 📋 Table of Contents

1. [Introduction](#-introduction)
2. [Tech Stack](#️-tech-stack)
3. [Features](#-features)
4. [Project Structure](#-project-structure)
5. [Quick Start](#-quick-start)
6. [Environment Variables](#-environment-variables)
7. [Running the Project](#-running-the-project)
8. [Contributing](#-contributing)

---

## ✨ Introduction

Signalist is a modern full-stack stock tracking platform designed for developers and investors alike. It features real-time stock data via the **Finnhub API**, AI-powered market summaries via **Gemini**, automated background workflows via **Inngest**, and secure authentication via **Better Auth**. Whether you want to monitor a watchlist, receive earnings alerts, or get daily AI-generated digests, Signalist has it all.

---

## ⚙️ Tech Stack

| Technology | Purpose |
|---|---|
| **Next.js 15** | Full-stack React framework with App Router, SSR, and API routes |
| **TypeScript** | Statically typed JavaScript for safer, scalable code |
| **Better Auth** | Auth library with email/password, social login, and MFA support |
| **MongoDB** | NoSQL database for storing users, watchlists, and alerts |
| **Inngest** | Event-driven workflows and background job automation |
| **Finnhub** | Real-time stock, forex, and financial market data API |
| **Gemini AI** | AI-powered market summaries and sentiment analysis |
| **Nodemailer** | Email notifications and transactional alerts via SMTP |
| **Shadcn UI** | Accessible and customizable React component library |
| **Tailwind CSS** | Utility-first CSS framework for rapid UI development |
| **CodeRabbit** | AI-powered code review integration for GitHub PRs |

---

## 🔋 Features

- **Stock Dashboard** — Track real-time prices with interactive line and candlestick charts; filter by industry, performance, and market cap
- **Powerful Search** — Intelligent search to quickly find and navigate stocks across the platform
- **Watchlist & Alerts** — Build a personalized watchlist, set price/volume alert thresholds, and get instant email notifications
- **Company Insights** — Explore PE ratios, EPS, revenue, recent news, analyst ratings, filings, and sentiment scores
- **Real-Time Workflows** — Inngest-powered event-driven automation for price updates, alert scheduling, and reporting
- **AI Summaries & Digests** — Gemini-generated daily market digests, earnings notifications, and personalized insights
- **Customizable Notifications** — Fine-tune alerts based on watchlists and user preferences
- **Admin Dashboard** — Manage stocks, publish news, and monitor user activity
- **Analytics & Insights** — Track stock trends, user behavior, and engagement metrics

---

## 📁 Project Structure

```
signalist_stock-tracker-app/
├── app/                 # Next.js App Router pages and API routes
├── components/          # Reusable UI components (Shadcn + custom)
├── database/            # MongoDB models and database connection
├── hooks/               # Custom React hooks
├── lib/                 # Utility functions and helper modules
├── middleware/          # Next.js middleware (auth guards, etc.)
├── public/              # Static assets and images
├── scripts/             # Setup and utility scripts
├── types/               # TypeScript type definitions
├── .env                 # Environment variables (not committed)
├── next.config.ts       # Next.js configuration
├── tailwind.config.ts   # Tailwind CSS configuration
└── tsconfig.json        # TypeScript configuration
```

---

## 🚀 Quick Start

### Prerequisites

Make sure you have the following installed:

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/en) (v18 or higher)
- [npm](https://www.npmjs.com/)

### 1. Clone the Repository

```bash
git clone https://github.com/hemilparmar19/stock-application.git
cd signalist_stock-tracker-app
```

### 2. Install Dependencies

```bash
npm install
```

---

## 🔐 Environment Variables

Create a `.env` file in the root of the project and add the following:

```env
NODE_ENV='development'
NEXT_PUBLIC_BASE_URL=http://localhost:3000

# Finnhub (https://finnhub.io)
NEXT_PUBLIC_FINNHUB_API_KEY=
FINNHUB_BASE_URL=https://finnhub.io/api/v1

# MongoDB (https://mongodb.com/atlas)
MONGODB_URI=

# Better Auth
BETTER_AUTH_SECRET=
BETTER_AUTH_URL=http://localhost:3000

# Gemini AI (https://aistudio.google.com)
GEMINI_API_KEY=

# Nodemailer
NODEMAILER_EMAIL=
NODEMAILER_PASSWORD=
```

> **Where to get your keys:**
> - **Finnhub** → [finnhub.io](https://finnhub.io) — Free tier available
> - **MongoDB** → [mongodb.com/atlas](https://www.mongodb.com/products/platform/atlas-database) — Free cluster available
> - **Gemini AI** → [aistudio.google.com](https://aistudio.google.com) — Free API key
> - **Inngest** → [inngest.com](https://inngest.com) — Free dev tier available
> - **Nodemailer** → Use any Gmail account with an App Password

---

## 🏃 Running the Project

Start both the Next.js dev server and the Inngest background worker in separate terminals:

```bash
# Terminal 1 — Start the Next.js app
npm run dev

# Terminal 2 — Start the Inngest dev server
npx inngest-cli@latest dev
```

Open [http://localhost:3000](http://localhost:3000) to view the app.  
The Inngest dev dashboard will be available at [http://localhost:8288](http://localhost:8288).

---

## 🤝 Contributing

Contributions are welcome! To get started:

1. Fork the repository
2. Create a new branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request

---

