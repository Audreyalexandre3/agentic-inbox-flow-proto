# Agentic Inbox · Item flow

Throwaway prototype of the Agentic Inbox overview (fake data, brand "Halden & Co").

The overview is a Sankey diagram of the week's items: network and channel → handled by (your agents or escalated to you) → agent → outcome. Hover or click a block to follow its items, filter by network and type, and use the agents table below to open an agent.

**Proto state** (top right of the diagram) switches between situations: typical week, no automation, high volume, escalation spike, just onboarded, nothing yet. Each state has its own link: `?flow=noauto`, `?flow=high`, `?flow=spike`, `?flow=onboarding`, `?flow=empty`.

Single `index.html`, Agorapulse design system loaded from jsDelivr, no build step.
