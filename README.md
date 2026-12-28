# 1991 Toyota 4Runner / Hilux Surf (LN130) 2L-T Interactive Repair Manual

A static, client-side interactive workshop manual, diagnostic suite, and machine-shop reference for the **1991 Toyota 4Runner / Hilux Surf (LN130)** equipped with the **2.4L 2L-T mechanical turbo-diesel engine**, based on Toyota FSM **RM520E / RM582E** specifications.

## Live Site

**[https://hcohm.github.io/toyota-4runner-2lt-manual/](https://hcohm.github.io/toyota-4runner-2lt-manual/)**

> **Note:** The previous custom DNS domain has been revoked. The manual is now served directly from GitHub Pages at the URL above.

## What's Included (7 Master Hubs)

1. **Overview & Master FSM Manual** — Vehicle specifications and VIN decoder, 5-chapter Master FSM overhaul manual, searchable fastener torque database, and fluids & capacities reference.
2. **Engine & Valvetrain Hub** — Interactive 18-bolt cylinder head torque sequencer (`78 Nm + 90° + 90°`), 8-valve lash shim calculator (with persistent state and report export), timing belt & gear alignment visualizer, and cooling / head anti-crack prevention guide.
3. **Mechanical Fuel & Suction Circuit** — Flow schematic, photographic reference, air ingress / cavitation diagnostic lab, and service/bleeding guides for the 100% mechanical suction fuel system (no in-tank lift pump).
4. **Electrical & Circuit Sandbox** — Photo connector & part locator, live ignition/relay circuit sandbox with fault injection, Super Glow II multimeter lab, and vacuum lines & wiring tracer.
5. **4WD Drivetrain, Transfer & Axles** — Gearing & tire physics calculator (4-Low crawl ratios), 4WD transfer case & 8-zerk greasing guide, and drivetrain FSM tolerances.
6. **Diagnostics & Workshop Procedures** — Interactive 7-tree diagnostic decision wizard and 18 step-by-step factory workshop procedures & checklists.
7. **Trail Rescue & Service Logbook** — Field emergency bypass protocols and a local service/maintenance logbook.

## Workshop Features

- **Global Quick Search (`Cmd/Ctrl + K`)** across specifications, tools, and procedures.
- **High-Contrast Garage Mode** toggle for improved visibility in the workshop.
- **Offline-Friendly Static App** — runs entirely in the browser with no backend required once loaded.

## Local Development

Built with React 19, TypeScript, Vite, Tailwind CSS, and Lucide icons.

```bash
npm ci
npm run dev      # Start local development server
npm run build    # Type-check (tsc -b) and build production bundle to dist/
npm run preview  # Preview the production build locally
npm run lint     # Run oxlint
```

## Deployment

Pushes to `main` automatically build and deploy the site to GitHub Pages at [https://hcohm.github.io/toyota-4runner-2lt-manual/](https://hcohm.github.io/toyota-4runner-2lt-manual/) via [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml).
