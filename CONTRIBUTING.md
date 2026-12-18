# Contributing to TravelKit

Thank you for helping improve **[TravelKit.dev](https://travelkit.dev)** and its open-source travel engineering ecosystem.

## Where to Contribute

### Catalog Submissions & Corrections

No Git workflow is required for catalog updates — submit them through [`travelkitdev/community`](https://github.com/travelkitdev/community):

- [Suggest a new MCP server, API, or provider](https://github.com/travelkitdev/community/issues/new?template=new-resource.yml)
- [Report a correction or fill an `Unknown` field](https://github.com/travelkitdev/community/issues/new?template=correction.yml)
- [Propose a first-party skill](https://github.com/travelkitdev/community/issues/new?template=skill-proposal.yml)

### Code, Skills, Mock Sandboxes, Schemas & Datasets

Open an issue or pull request directly in the relevant public repository:

- [`travelkitdev/mcp`](https://github.com/travelkitdev/mcp) — First-party travel MCP servers (MIT / CC BY 4.0)
- [`travelkitdev/mock`](https://github.com/travelkitdev/mock) — Independent contract-shaped stateful travel API sandboxes & CLI (MIT / CC BY 4.0)
- [`travelkitdev/skills`](https://github.com/travelkitdev/skills) — Travel agent skills & curated skill packs (MIT)
- [`travelkitdev/examples`](https://github.com/travelkitdev/examples) — Agent templates, JSON Schemas (`v1`), datasets & context packs (MIT / CC BY 4.0)

## Ground Rules

- **Primary sources only.** Factual claims about travel providers, APIs, MCP servers, regulations, or standards must be backed by official documentation, repositories, or primary legal/regulatory references.
- **Never guess.** Leave unknown fields blank (`null`) rather than inventing values.
- **Public documentation only.** Do not submit credentials, NDA-protected specs, or non-public partner documentation.
- **Disclose affiliation.** If you work for or represent a listed provider, note it transparently in your issue or pull request.
- **Keep PRs focused.** Run the repository's build, lint, typecheck, and test scripts locally before opening a pull request.

## Licensing of Contributions

By contributing, you agree that your contribution is licensed under the target repository's license:

- **MIT** for code, first-party skills, MCP servers, mock sandboxes, JSON Schemas, integration starters, and agent templates.
- **CC BY 4.0** for catalog submissions, editorial content, reference datasets, AI domain context packs, and embedded data snapshots (`travelkitdev/community`, `travelkitdev/examples`, `travelkitdev/mcp`, `travelkitdev/mock`).

Third-party resources listed on TravelKit remain under their own licenses.
