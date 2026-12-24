# AirSense

AirSense is a real-time environmental monitoring dashboard. It displays temperature, humidity, and gas readings, together with an air-quality status, as new samples arrive.

This repository contains the web dashboard only. The UI is in Italian.

## Features

- **Live metric cards** for temperature (°C), humidity (%), and gas (shown as CO2eq). Humidity and gas cards include a progress bar; the gas bar is scaled from 0 to 1023.
- **Air-quality status** with three levels: `BUONO`, `ATTENZIONE`, and `CRITICO`. Entering `CRITICO` plays a short browser beep when audio is available.
- **History chart** of temperature and gas over the in-session readings, using a dual-axis Recharts chart.
- **Recent readings table** with the last 10 samples: time, temperature, gas, and status.
- **Connection indicator** in the header (`Connesso` / `Disconnesso`) based on the Pusher connection state.
- **Session footer** with the last update time and the number of readings received in the current session.
- **Real-time updates** from Pusher on channel `airsense`, event `new_data`. Each payload is expected to include `temp`, `hum`, `gas`, `stato`, and `ts`.
- **In-memory history** of the last 100 readings for the current browser session.
- **Fallback readings** when Pusher is not configured, or when no live event has arrived for 15 seconds. The dashboard then generates simulated samples immediately and every 5 seconds so the UI keeps updating.

## Stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16.2.6 (App Router) |
| UI | React 19.2.4, React DOM 19.2.4 |
| Language | TypeScript 6.0.3 |
| Styling | Tailwind CSS 4.3.0 |
| Charts | Recharts 3.8.1 |
| Real-time client | pusher-js 8.4.0 |
| Icons | lucide-react 1.16.0 |
| Fonts | Geist and Geist Mono via `next/font` |

`package.json` also declares `clsx` and `tailwind-merge`. React Compiler is enabled in `next.config.mjs`.

## Project structure

```text
.
├── public/                 # Static assets from the Next.js starter
├── src/
│   ├── app/
│   │   ├── favicon.ico
│   │   ├── globals.css     # Tailwind CSS and theme tokens
│   │   ├── layout.tsx      # Root layout, metadata, fonts
│   │   └── page.tsx        # Dashboard page
│   ├── components/
│   │   ├── AirChart.tsx    # Temperature and gas history chart
│   │   ├── DataTable.tsx   # Last 10 readings
│   │   ├── Footer.tsx      # Last update and session count
│   │   ├── GaugeCard.tsx   # Temperature, humidity, and gas cards
│   │   ├── Header.tsx      # Title and connection status
│   │   └── StatusBadge.tsx # BUONO / ATTENZIONE / CRITICO
│   └── hooks/
│       └── useAirSense.ts  # Pusher subscription, history, fallback data
├── eslint.config.mjs
├── next.config.mjs
├── package.json
├── postcss.config.js
└── tsconfig.json
```

Path alias `@/*` maps to `src/*`.

## Getting started

### Requirements

- Node.js 20.9 or newer (required by Next.js 16)
- npm

### Install

```bash
git clone https://github.com/m8lamario/AirSense.git
cd AirSense
npm install
```

### Environment variables

Create a `.env.local` file in the project root. Only the variable **names** are listed here:

```bash
NEXT_PUBLIC_PUSHER_KEY=
NEXT_PUBLIC_PUSHER_CLUSTER=
```

Both values are required for a live Pusher connection. If either is missing, the dashboard logs a configuration error and continues with fallback readings.

There is no committed example env file in this repository. Do not commit `.env*` files.

### Run locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Create a production build |
| `npm start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Data flow

1. A publisher sends readings to Pusher channel `airsense` with event `new_data`.
2. `useAirSense` stores the latest sample, appends it to the session history, and increments the session counter.
3. The dashboard renders the cards, status badge, chart, table, and footer from that in-memory state.

Incoming `stato` values are displayed as received. Fallback samples assign status from the generated gas value.
