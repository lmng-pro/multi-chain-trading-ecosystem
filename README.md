# Coin Rich - Crypto Trading Ecosystem

This component is part of the MVP we are developing for our next-generation multi-chain Web3 ecosystem.
An AI-powered cryptocurrency trading dashboard for real-time market analysis, portfolio management, and trading insights. Built as a modern single-page application with authenticated user sessions, live market data, and persistent portfolio storage.

---

## Repository Notice

Please note: This repository does not contain the project source code in its main branch. All projects and their corresponding files are published and available in the [Releases](https://github.com/lmng-chain/multi-chain-ecosystem-mvp/releases) section.

Please visit the Releases page to browse and download the available projects.

---


## Overview

Coin Rich is a cryptocurrency trading dashboard for watching markets, tracking holdings, and reviewing trading context in one place.

After signing in, you land on a dashboard with market statistics, sentiment, a Fear & Greed reading, and a live price chart. The market page lists top coins, global cap and volume, and trending names. The portfolio page lets you add, update, and remove holdings, then shows value, cost basis, profit and loss, and allocation.

There is also a screener for venture-capital-style wallets and sample firm holdings, a chat panel for market and portfolio questions, and an NFT page that previews a coming gallery. A public landing page introduces the product before login.

---

## Main Tech Stack

The application is built with **React 18** and **TypeScript**, with **Next.js** used as the primary framework. A legacy Vite configuration is also included in the project.

The user interface is built using shadcn/ui components and styled with **Tailwind CSS**.

The backend is developed with **Node.js**, while **PostgreSQL** is used for data storage and **Supabase** provides database and backend services.

---

## Key Features

### Dashboard (`/dashboard`)
- Live market statistics and top coin listings
- **Fear & Greed Index** widget (Alternative.me API with fallback data)
- **Sentiment Analysis** panel with confidence scoring
- **Market Pulse** indicators (volume, volatility, liquidity, network activity)
- Embedded **TradingView** chart (BTC/USDT by default)
- Portfolio summary card with quick-glance holdings

### Market (`/market`)
- Global crypto market cap, volume, and dominance metrics via CoinGecko
- Top 100 coins by market cap with sparkline charts
- Trending coins section
- Auto-refreshes every 30–60 seconds

### Portfolio (`/portfolio`)
- Add, view, and delete crypto holdings
- Coin search with CoinGecko integration and custom coin support
- Real-time price lookups with 5-minute client-side caching
- Aggregated holdings with profit/loss calculations
- Portfolio analytics charts (allocation, performance)
- Data persisted to Supabase per authenticated user

### Screener (`/screener`)
- Browse mock venture-capital firm holdings (Multicoin, a16z, Paradigm, etc.)
- On-chain wallet view for Alameda Research wallet on Ethereum mainnet
- Sidebar navigation between VC profiles and holdings tables

### AI Chat (`/chat`)
- Conversational trading assistant interface
- Simulated AI responses for market and portfolio questions
- Message history with user/AI distinction

### NFT (`/nft`)
- Coming-soon showcase page with preview gallery

### Landing (`/`)
- Public marketing page with feature highlights
- Call-to-action to sign up or sign in

### Auth (`/auth`)
- Clerk-powered sign-in and sign-up flows
- Custom dark-themed appearance matching the app design

---

## Installation

### Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v16 or higher) - [Download](https://nodejs.org/en/download)
- **Git** - [Download](https://git-scm.com/)

### Clone and Install Dependencies

```sh
git clone <GIT_URL>
cd <REPO_NAME>
npm install
```
### Running the Project

```sh
npm run dev
```

This starts: http://localhost:3000

---

*Built with modern best practices and designed for scalability.*
