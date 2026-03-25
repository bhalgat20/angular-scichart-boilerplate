# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Angular 20 boilerplate integrating SciChart.js (WebAssembly-based charting library) with standalone components.

## Commands

All commands run from the `angular/` directory:

```bash
npm start          # Dev server
npm run build      # Production build
npm test           # Run tests (Karma + Jasmine)
npm run watch      # Build in watch mode
npm run copyWasm   # Copy SciChart WASM files to output
```

## Architecture

**Bootstrap flow:** `main.ts` → `bootstrapApplication(App, appConfig)` — uses Angular 20 standalone API (no NgModules).

**Key components:**
- `app/app.ts` — Root component using Angular signals for state
- `app/my-chart/my-chart.ts` — Chart component managing SciChart lifecycle (init on `ngOnInit`, dispose on `ngOnDestroy`)
- `app/my-chart/initSciChart.ts` — Async function that creates and configures the SciChartSurface (axes, series, modifiers, theme)

**SciChart WASM:** The `angular.json` assets config copies WASM files from `node_modules/scichart/_wasm` to the output directory. These files must be served at runtime for SciChart to work.

**Critical pattern — memory management:** Every `SciChartSurface` must be explicitly disposed via `sciChartSurface.delete()` to prevent memory leaks. The `MyChart` component stores the surface reference and calls delete in `ngOnDestroy`.

## TypeScript

Strict mode is enabled (`strict: true`, `strictTemplates`, `noPropertyAccessFromIndexSignature`). Use Angular signals (`signal()`, `computed()`) for reactive state rather than direct property mutation.
