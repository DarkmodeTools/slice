# Definition of done — v0.1

- Apple Silicon macOS menu bar utility; no required Dock window.
- Discover Tart and list local VMs including externally launched VMs, with current status.
- Start and stop using tart-driver; report errors and transitional states.
- Configure supported headless, network and display options; persist per-VM profiles.
- Show and copy IP addresses.
- Quitting Slice must not unexpectedly stop VMs; verify on real macOS.
- Responsive UI, no shell interpolation, telemetry, accounts, daemon or server.
- Test core logic and manually verify VM lifecycle on macOS.
- Document installation, requirements and limitations; package a downloadable macOS app under 0BSD.

Non-goals: orchestration, MCP, remote hosts, plugins, cloning and snapshots for v0.1.

All changes must also satisfy the engineering definition of done in [AGENTS.md](../AGENTS.md).
