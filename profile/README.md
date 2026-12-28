# Loopie Labs

Building **[FlightAssistant](https://flightassistant.app)** — the deterministic Flight Intelligence platform for PX4 (`1.8–1.17`) and ROS 2 flight-test teams and fleets.

## Open-Source Repositories

- **[`flight-sync`](https://github.com/Loopie-labs/flight-sync)** (`Apache-2.0`, `v0.1.0`) — Lightweight, offline-first companion-computer daemon (`fa-sync`) for Jetson, VOXL, and Raspberry Pi that pairs PX4 `.ulg` + ROS 2 `.mcap`/`.jsonl` logs and uploads them idempotently.
- **[`flightassistant-clients`](https://github.com/Loopie-labs/flightassistant-clients)** (`Apache-2.0`) — `@flightassistant/cli`, `@flightassistant/mcp` stdio server, `@flightassistant/client` SDK, OpenAPI v1 contract, and Claude Code skills.
- **[`flightassistant-action`](https://github.com/Loopie-labs/flightassistant-action)** (`Apache-2.0`, `@v2` / `@v1`) — GitHub Actions for automated PX4 `.ulg` + ROS 2 `.mcap` CI regression gates, `require-checks`, SARIF Code Scanning, fix verification (`verify@v2`), fleet drift monitoring (`fleet@v2`), and PR summaries.
- **[`flightassistant-action-demo`](https://github.com/Loopie-labs/flightassistant-action-demo)** (`Apache-2.0`) — Demo repository showcasing PR flight gates, SITL dual-log analysis, tagged baselines, waivers, `require-checks`, and `verify-fix`.
- **[`homebrew-tap`](https://github.com/Loopie-labs/homebrew-tap)** (`Apache-2.0`) — Homebrew formula for the FlightAssistant CLI (`brew install loopie-labs/tap/fa`).

## Quick Start

```bash
# Companion-computer auto-uploader (Jetson, VOXL, Raspberry Pi)
pipx install git+https://github.com/Loopie-labs/flight-sync.git@v0.1.0

# Terminal CLI (npm or Homebrew)
npm install -g @flightassistant/cli
brew install loopie-labs/tap/fa

# Local stdio MCP server for Claude, Cursor, Windsurf, VS Code & Codex
npx -y @flightassistant/mcp setup
```

- **Website:** [https://flightassistant.app](https://flightassistant.app)
- **Diagnostics & Fleet Health:** [flightassistant.app/diagnostics](https://flightassistant.app/diagnostics) · [flightassistant.app/fleet](https://flightassistant.app/fleet)
- **Self-Hosted / VPC:** [flightassistant.app/self-hosted](https://flightassistant.app/self-hosted)
