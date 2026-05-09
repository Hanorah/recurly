
Subscription management for React Native (Expo). Track recurring expenses, see upcoming renewals, and manage subscriptions in one place.

## Stack

- **React Native** & **Expo** — app shell, routing, builds  
- **TypeScript**  
- **NativeWind** — Tailwind-style styling  
- **Clerk** — authentication  
- **PostHog** — product analytics (optional)

## Prerequisites

- [Node.js](https://nodejs.org/) (LTS recommended)  
- [npm](https://www.npmjs.com/)

## Setup

```bash
npm install
```

Create a `.env` file in the project root (see `.env.example`):

```env
EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY=
POSTHOG_PROJECT_TOKEN=
POSTHOG_HOST=https://us.i.posthog.com
```

Get keys from your [Clerk](https://dashboard.clerk.com) and [PostHog](https://posthog.com) projects.

## Run

```bash
npm start
```

Then press **`a`** (Android), **`i`** (iOS simulator on macOS), or scan the QR code with **Expo Go** on your phone.

Useful shortcuts in the terminal: **`r`** reload, **`m`** dev menu.

## Lint

```bash
npm run lint
```
