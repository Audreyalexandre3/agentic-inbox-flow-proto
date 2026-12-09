# Agentic Inbox · Item flow

Throwaway prototype of the Agentic Inbox overview (fake data, brand "Halden & Co").

The overview is a Sankey diagram of the week's items: network and channel → handled by (your agents or escalated to you) → agent → outcome. Hover or click a block to follow its items, filter by network and type, and use the agents table below to open an agent.

**Proto** controls (above the diagram) combine three settings:
- **Stage**: typical week, no automation, escalation spike, first step
- **Profiles**: 1 (Instagram), 2 (Instagram, Facebook), 4 (all networks)
- **Volume**: low, normal, high on Instagram only, high on every profile

Each combination has its own link, for example `?stage=first&profiles=one&volume=hot`. Old `?flow=` links still work.

Single `index.html`, Agorapulse design system loaded from jsDelivr, no build step.
