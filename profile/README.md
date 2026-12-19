# Loopie Labs

Building **[FlightAssistant](https://flightassistant.app)** — the deterministic Flight Intelligence platform for PX4 (`1.8–1.17`) and ROS 2 flight-test teams and fleets.

## Open-Source Repositories

- **[`flightassistant-clients`](https://github.com/Loopie-labs/flightassistant-clients)** (`Apache-2.0`) — `@flightassistant/cli`, `@flightassistant/mcp` stdio server, `@flightassistant/client` SDK, OpenAPI v1 contract, and Claude Code skills.
- **[`flightassistant-action`](https://github.com/Loopie-labs/flightassistant-action)** (`Apache-2.0`, `@v2` / `@v1`) — GitHub Action for automated PX4 `.ulg` + ROS 2 `.mcap` CI regression gates and PR summaries.
- **[`homebrew-tap`](https://github.com/Loopie-labs/homebrew-tap)** — Homebrew formula for the FlightAssistant CLI (`brew install loopie-labs/tap/fa`).

## Quick Start

```bash
# Terminal CLI (npm or Homebrew)
npm install -g @flightassistant/cli
brew install loopie-labs/tap/fa

# Local stdio MCP server for Claude, Cursor, Windsurf, VS Code & Codex
npx -y @flightassistant/mcp setup
```

- **Website:** [https://flightassistant.app](https://flightassistant.app)
- **Diagnostics & Fleet Health:** [flightassistant.app/diagnostics](https://flightassistant.app/diagnostics) · [flightassistant.app/fleet](https://flightassistant.app/fleet)
- **Self-Hosted / VPC:** [flightassistant.app/self-hosted](https://flightassistant.app/self-hosted)
