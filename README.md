# agent-planforge

Planning bootstrap for AI agents: turns rough project requirements into a first architecture, initial ADR candidates, and an implementation backlog.

[![CI](https://github.com/LanNguyenSi/agent-planforge/actions/workflows/ci.yml/badge.svg)](https://github.com/LanNguyenSi/agent-planforge/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## Overview

A new project usually starts as a few lines of rough requirements, and the first architecture, decisions and backlog get improvised from them. `agent-planforge` is for people and coding agents who need that first step to be repeatable and reviewable: the rules live in a config file you can read and override, and the result is plain files you can diff, edit and commit. It applies a ruleset instead of calling a language model, so the result is a starting point to refine, not a perfect plan.

You give it a project name, a summary, target users, core features and constraints. You get back a project charter, an architecture overview with scored options, ADR candidates, a task backlog and a delivery plan, plus a `.ai/` folder that coding agents read as context and an export that [scaffoldkit](https://github.com/LanNguyenSi/scaffoldkit) can turn into a repository skeleton. [project-forge](https://github.com/LanNguyenSi/project-forge) uses `agent-planforge` as its planning backbone through the HTTP API.

For example, the small `examples/minimal-input.json` (a project called "Ops Console" with one feature, "dashboard") produces this tree:

```
out/
├── AGENTS.md  CLAUDE.md  PROJECT.md  planforge-index.json
├── .ai/                 AGENTS.md  ARCHITECTURE.md  DECISIONS.md  TASKS.md
├── .planforge/docs/     project-charter.md  architecture-overview.md  delivery-plan.md  ...
├── adrs/                001-initial-architecture-shape.md  002-primary-data-store.md
├── tasks/               001-...  to  004-add-integration-and-error-handling-coverage.md
├── planning/            plan-output.json  structured-input.json  ...
└── exports/             scaffoldkit-input.json
```

Under the hood, a CLI (JSON, markdown or plain text in) and an HTTP service drive the same core: an external planner ruleset, JSON schema validation, and four planning profiles (startup, product, enterprise, platform). See [docs/architecture.md](docs/architecture.md).

## Key Features

- external planner ruleset (`config/planner-config.json`) with override merge semantics
- JSON schema validation for planning input, config, and generated output
- profile-aware planning modes: startup, product, enterprise, platform (see [docs/architecture.md](docs/architecture.md#phase-path-and-profile) for how profile, phase and path are chosen)
- gap detection and a file-based clarification pass for underspecified input (questions written to `specs/clarifications.md`, answered in the file, then rerun, or defaulted with `--auto-clarify`)
- rerun and resume support with diff reporting
- `.ai/` context export plus a `scaffoldkit`-compatible export
- a thin HTTP service alongside the CLI (see [Usage](#usage))
- consistency analysis across generated artifacts (`scripts/analyze-artifacts.js`)

## Quick Start

Requirements: Node.js 18+

```bash
npm install
node scripts/bootstrap-plan.js --input examples/sample-input.json --outdir out/sample
```

This writes a planning package under `out/sample/` (`AGENTS.md`, `.planforge/docs/`, `planning/plan-output.json`, `adrs/`, `tasks/`, `exports/scaffoldkit-input.json`, and more). See [docs/operational-workflow.md](docs/operational-workflow.md) for the full output list and the rest of the CLI workflow.

## Usage

The HTTP service wraps the same planner core over the network, so project-forge or other agents can drive it without shelling out to the CLI:

```bash
curl -X POST http://localhost:8223/api/generate \
  -H "Authorization: Bearer $PLANFORGE_SERVICE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "input": {
      "projectName": "Ops Console",
      "summary": "Internal ops tool.",
      "targetUsers": ["operations team"],
      "coreFeatures": ["dashboard"],
      "constraints": []
    }
  }'
```

Run the service locally with `cd server && npm install && PLANFORGE_SERVICE_TOKEN=dev-token npm run dev` (requires Node.js 20.19+ or 22.12+), or as a container (`docker build -f server/Dockerfile -t agent-planforge .`). Full endpoint, environment, and deployment reference: [server/README.md](server/README.md).

## Documentation

- [docs/architecture.md](docs/architecture.md): how planning works end to end, design principles, current scope, and repository layout
- [docs/operational-workflow.md](docs/operational-workflow.md): the full CLI workflow: input formats, clarification, rerun/resume, consistency analysis, remaining flags, exit codes
- [docs/configuration.md](docs/configuration.md): planner config keys, override merge semantics, and CLI environment variables
- [docs/output-layout-migration.md](docs/output-layout-migration.md): migrating from the older flat output layout
- [docs/scaffoldkit-planforge-workflow.md](docs/scaffoldkit-planforge-workflow.md): division of responsibility with scaffoldkit
- [server/README.md](server/README.md): HTTP service endpoint, environment, and deployment reference

## Development And Contributing

Install root dependencies with `npm install`, then install the server's own dependencies with `npm install --prefix server` (the server is a separate package, Node.js 20.19+ or 22.12+). Run the full test suite with `npm test` (CLI tests plus `server/` tests). See [CONTRIBUTING.md](CONTRIBUTING.md) for the full development workflow and pull request expectations, [SECURITY.md](SECURITY.md) for vulnerability reporting, and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for community expectations.

## License

This project is licensed under the MIT license. See [LICENSE](LICENSE).

Status: pre-1.0, maintained on a best-effort basis. Work is tracked as [GitHub Issues](https://github.com/LanNguyenSi/agent-planforge/issues). CLI, HTTP API, and output schema compatibility is not yet guaranteed across minor versions.
