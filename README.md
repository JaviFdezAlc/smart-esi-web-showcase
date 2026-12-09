<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/hero-dark.svg"><img src="docs/hero-light.svg" alt="Smart ESI Web — live conditions of the school"></picture>

</div>

Smart ESI Web is the public website of the Escuela Superior de Informática's sensor network. It shows the temperature, humidity and CO2 of its classrooms and labs, how full its buildings are and the state of its car park, with the history behind each number. It runs in production on the school's website: [esi.uclm.es/smartesiweb](https://www.esi.uclm.es/smartesiweb/).

I designed, built and deployed it end to end: the frontend, the backend and the deployment.

> **This repository is a showcase.** The code belongs to the university and is private, so this page describes the project and my work on it. If you would like to talk about it, get in touch through my [portfolio](https://javifdezalc.dev).

## What it shows

- **Rooms.** Current temperature, humidity, CO2 and air quality for 19 spaces, as cards or on an interactive floor-by-floor map, with history from four hours up to a month charted.
- **Occupancy.** How many people are in each monitored building, as a share of its capacity, with the day's entries and exits and the trend.
- **Car park.** Six bays, the share occupied, whether it is open, full or closed, and a forecast for the current hour.

It never controls anything: it cannot switch devices on or off, manage users or write to the school's data. It only shows.

<p align="center">
<img src="docs/screens/map.webp" alt="The interactive floor map" width="32%">
<img src="docs/screens/occupancy.webp" alt="Building occupancy" width="32%">
<img src="docs/screens/parking.webp" alt="Car-park status" width="32%">
</p>

## How it is built

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/data-flow-dark.svg"><img src="docs/data-flow-light.svg" alt="Data flow"></picture>

| Part | Technology |
| --- | --- |
| Frontend | React, TypeScript, Tailwind CSS, TanStack Query, Recharts, tested with Vitest |
| Backend | Python, async FastAPI, SQLAlchemy |
| Data | The history database of Home Assistant, in MariaDB |
| Delivery | GitHub Actions, a self-hosted runner inside the university network, Linux |

## Decisions worth explaining

### It reads, and never writes
The API only reads the Home Assistant history database: it never writes to it and never controls a device, so nothing a visitor does can reach the school's data.

### A sensor map written down
Rather than discovering sensors by querying the database, one file declares which entity belongs to which room, building or bay. It is plain and predictable, and adding a space is a single, reviewable edit.

### Reading the right table
Not every entity has statistics configured, so current values and history come from the raw state records, aggregated by interval in the SQL itself. A short in-memory cache of the room list keeps a busy dashboard from leaning on the database.

### Numbers derived with care
Building occupancy comes from entry and exit counters, and the car-park forecast for the current hour is the average of the last seven days.

### An API built to be exposed
An allowlisted CORS policy, trusted hosts, and a readiness endpoint that only answers from the internal network.

### Delivery that checks itself
Every push to `main` runs the tests, the typecheck and the build; a runner inside the university network then publishes the site, restarts the service and verifies the public API.

## Links

- [Smart ESI Web](https://www.esi.uclm.es/smartesiweb/)
- [Case study on my portfolio](https://javifdezalc.dev/projects/smart-esi)
- [More of my work](https://github.com/JaviFdezAlc)

&copy; 2026 Javier Fernández Alcázar. All rights reserved.
