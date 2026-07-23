# Wallet Watchlist UI

A React + TypeScript dashboard for tracking wallet addresses, balances, and activity with a polished dark/light theme experience.

## Overview

This app lets you:

- view a wallet watchlist from the home/dashboard page
- add, edit, and delete wallets
- inspect wallet details including balances and activity
- filter wallets by search term and chain
- toggle between light and dark mode

## Tech Stack

- React 19
- TypeScript
- Vite
- React Router
- Tailwind CSS
- Vitest + Testing Library

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Start the development server

```bash
npm run dev
```

Then open the local Vite URL shown in the terminal.

### 3. Build for production

```bash
npm run build
```

### 4. Run tests

```bash
npm run test
```

## Available Scripts

- `npm run dev` – start the local development server
- `npm run build` – create a production build
- `npm run preview` – preview the production build locally
- `npm run test` – run the Vitest test suite
- `npm run lint` – run ESLint

## Project Structure

```text
src/
  api/           # mock API layer for wallets, balances, and activity
  components/    # shared UI components such as forms and page shell
  hooks/         # custom hooks for wallet data and theme state
  pages/         # dashboard and wallet detail routes
  types/         # TypeScript interfaces
  utils/         # filtering and validation helpers
```

## Notes

- The app uses a mock API layer, so no backend is required for local development.
- Dark mode is implemented with Tailwind’s class-based dark variant and persists in local storage.
- The home page is intentionally separated from the detail view to keep navigation simple.
