# ApexDepthBook — Depth-of-Book Simulation Console

ApexDepthBook is a TypeScript and React project for exploring an order-book display backed by a local matching-engine simulation. It uses Node.js worker threads, `SharedArrayBuffer` and `Atomics` to share depth and execution state between workers.

## Components

- `backend/engine.ts` — worker-thread matching logic and depth-ledger updates.
- `backend/simulator.ts` — generates synthetic liquidity and order activity.
- `backend/shared.ts` — shared-memory layout and atomic operations.
- `backend/types.ts` — order and execution types.
- `frontend/` — React interface and canvas-based depth display.
- `docs/assets/dashboard_mockup.png` — visual design reference.

## Run locally

Install dependencies and start the backend and frontend in development mode:

```bash
npm install
npm run dev
```

The simulator creates synthetic orders around a generated reference price. It is not connected to a live exchange or broker.

## Performance notes

The code exposes timing and throughput telemetry for the local simulation. The previous README quoted sub-microsecond matching and typical network round-trip figures, but the repository does not include a reproducible benchmark report with hardware, workload, warm-up and measurement details. Those figures should not be treated as guaranteed performance.

## Next steps

Add deterministic simulator seeds, unit tests for matching and shared-memory consistency, and a benchmark script that reports latency percentiles under a documented workload. Keep simulated and live-feed measurements separate.

This project is a local software simulation, not a production execution venue.
