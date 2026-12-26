<p align="center">
  <a href="https://travelkit.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/logo-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/logo-light.svg" />
      <img src="./assets/logo-light.svg" alt="TravelKit.dev" width="260" />
    </picture>
  </a>
</p>

<h3 align="center">Everything you need to build agentic travel.</h3>

<p align="center">
  Open-source travel integration hub &amp; contract-shaped mock sandboxes for AI agents — maintained by <a href="https://travelkit.dev"><strong>TravelKit.dev</strong></a> (<strong>not a booking broker or OTA</strong>).
</p>

<p align="center">
  <a href="https://travelkit.dev/tools/mcp-playground"><strong>Live MCP Playground</strong></a> ·
  <a href="https://travelkit.dev/mock"><strong>13 Mock Sandboxes</strong></a> ·
  <a href="https://glama.ai/mcp/servers/travelkitdev/mcp">Glama MCP</a> ·
  <a href="https://travelkit.dev/docs">Docs</a> ·
  <a href="https://travelkit.dev/catalog/v1/index.json">Catalog JSON</a> ·
  <a href="https://travelkit.dev/llms.txt">llms.txt</a>
</p>

---

## Repositories

| Repository | License | What’s Inside |
| --- | --- | --- |
| [`travelkitdev/mcp`](https://github.com/travelkitdev/mcp) | MIT / CC BY 4.0 | 6 open-source, read-only travel MCP servers (`catalog`, `airports`, `codes`, `passenger-rights`, `itinerary`, `skills`), a dedicated `/sandbox` synthetic booking MCP (20 stateful tools across all 13 mock APIs), and the `mcp.travelkit.dev` Streamable HTTP worker. |
| [`travelkitdev/mock`](https://github.com/travelkitdev/mock) | MIT / CC BY 4.0 | 13 independent, stateful travel API sandboxes (Expedia Rapid, Duffel, Hotelbeds, Booking.com, GetYourGuide, Apaleo, Airwallex, Rail Europe, Avis Budget, Amadeus Self-Service, OCTO, RateHawk, Airalo), webhook simulator, CLI, and `mock.travelkit.dev`. |
| [`travelkitdev/skills`](https://github.com/travelkitdev/skills) | MIT | 50 open-source travel agent skills and 8 curated skill packs following the [Agent Skills](https://agentskills.io) standard. |
| [`travelkitdev/examples`](https://github.com/travelkitdev/examples) | MIT / CC BY 4.0 | 14 normalized Travel JSON Schemas (`v1`), 24 CC BY 4.0 reference travel datasets, 6 AI domain context packs, 9 provider API integration starters (10 scripts), and 5 read-only agent templates. |
| [`travelkitdev/community`](https://github.com/travelkitdev/community) | CC BY 4.0 / MIT | Issue forms and guidelines for catalog submissions, listing corrections, and skill proposals. |

---

## Quick Start

### Install travel agent skills

```bash
npx skills add travelkitdev/skills
```

### Connect to a hosted MCP server (no API key required)

- **`https://mcp.travelkit.dev/mcp`** — **Unified read-only endpoint** (all 18 tools + all 50 `SKILL.md` resources & prompts in one Streamable HTTP connection)
- **`https://mcp.travelkit.dev/sandbox`** — **Stateful synthetic booking sandbox** (20 booking & failure-simulation tools across all 13 `mock.travelkit.dev` providers, `readOnly: false`, synthetic data only)

Or connect to an individual modular endpoint:

- `https://mcp.travelkit.dev/catalog` — TravelKit catalog search & lookup
- `https://mcp.travelkit.dev/airports` — Airport lookup, Haversine distance & nearby search
- `https://mcp.travelkit.dev/codes` — ACRISS/SIPP, IATA meal/SSR, cabin & hotel chain decoders
- `https://mcp.travelkit.dev/passenger-rights` — EU261, UK261 & SHY-YOLCU calculators + 4-regime comparison (incl. US DOT)
- `https://mcp.travelkit.dev/itinerary` — Multi-segment itinerary validator & `.ics` exporter
- `https://mcp.travelkit.dev/skills` — All 50 first-party TravelKit `SKILL.md` instructions & 8 packs (tools, resources & prompts)

### Run travel API sandboxes locally

```bash
npx @travelkit/mock-cli --port 4010
# -> Listening on http://127.0.0.1:4010 (13 providers: expedia-rapid, duffel, hotelbeds, booking-com, getyourguide, apaleo, airwallex, rail-europe, avis-budget, amadeus-self-service, octo, ratehawk, airalo)
```

---

## Contributing & Community

- **Suggest an MCP server, API, or provider:** [Open New Resource Form](https://github.com/travelkitdev/community/issues/new?template=new-resource.yml)
- **Report a catalog correction or fill an `Unknown` field:** [Open Correction Form](https://github.com/travelkitdev/community/issues/new?template=correction.yml)
- **Propose a new first-party skill:** [Open Skill Proposal Form](https://github.com/travelkitdev/community/issues/new?template=skill-proposal.yml)
- **Contribute code, skills, schemas, or mock adapters:** Open a pull request in the relevant repository above. See [`CONTRIBUTING.md`](https://github.com/travelkitdev/.github/blob/main/CONTRIBUTING.md) and [travelkit.dev/methodology](https://travelkit.dev/methodology).

---

## Independence & Trademarks

TravelKit is an independent developer resource. Mock sandboxes and catalog listings are not affiliated with, sponsored by, or endorsed by any listed travel provider unless explicitly labelled. Provider names and trademarks belong to their respective owners and are used solely for identification.

## Security & Contact

- **Security vulnerabilities or takedown requests:** Report privately to `security@travelkit.dev` or via GitHub Private Vulnerability Reporting (see [`SECURITY.md`](https://github.com/travelkitdev/.github/blob/main/SECURITY.md)).
- **General inquiries:** `hello@travelkit.dev` · [travelkit.dev/contact](https://travelkit.dev/contact)
