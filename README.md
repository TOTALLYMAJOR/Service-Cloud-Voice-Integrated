# Service Cloud Voice Integrated

A Salesforce DX workspace for building Service Cloud Voice customizations with source control, repeatable org setup, and a cleaner path from local work to deployment.

> Current state: the project foundation is in place. Tooling, scratch-org config, and helper scripts are committed; business metadata and Voice-specific implementation are the next layer to land.

## Why This Repo Exists

Service Cloud Voice work tends to sprawl across metadata, automation, UI, org setup, and ad hoc admin changes. This repository is meant to keep that work source-driven so changes can be reviewed, tested, and deployed with less guesswork.

## Project Snapshot

| Area | Details |
| --- | --- |
| Platform | Salesforce DX project |
| API version | `65.0` |
| Main package directory | `force-app/` |
| Scratch org definition | `config/project-scratch-def.json` |
| Dev tooling | ESLint, Prettier, Husky, lint-staged, LWC Jest |
| Helper scripts | Anonymous Apex and SOQL examples in `scripts/` |
| Current metadata status | `force-app/` is ready but does not yet contain committed source |

## Quick Start

### Prerequisites

- Salesforce CLI (`sf`) with access to a Dev Hub
- Node.js and npm
- VS Code with Salesforce extensions recommended

### Bootstrap The Workspace

```bash
npm install
sf org login web --alias devhub --set-default-dev-hub
sf org create scratch --definition-file config/project-scratch-def.json --alias scv-dev --set-default --duration-days 7
sf org open --target-org scv-dev
```

## Daily Workflow

When metadata is added under `force-app/`, the usual loop looks like this:

```bash
sf project deploy start --target-org scv-dev
npm run prettier:verify
npm run test
```

## Repository Layout

- `force-app/` holds Salesforce source-format metadata and LWCs.
- `config/project-scratch-def.json` defines the default scratch org shape for local development.
- `scripts/apex/hello.apex` is a starter anonymous Apex script for quick execution from VS Code or the CLI.
- `scripts/soql/account.soql` is a sample query file for validating org data access.
- `package.json` contains formatting, testing, and pre-commit automation.
- `.husky/pre-commit` runs the repository pre-commit workflow.

## Tooling Notes

- Prettier is configured for Salesforce metadata, JavaScript, JSON, YAML, and Markdown.
- Jest support is wired for Lightning Web Components through `@salesforce/sfdx-lwc-jest`.
- Husky and lint-staged are set up so the repo can enforce formatting and checks at commit time.

## What Comes Next

- Commit the first round of Service Cloud Voice metadata into `force-app/`.
- Add Voice-specific automation, LWCs, permissions, and supporting Apex.
- Expand tests beyond the starter tooling so changes are safer to merge and deploy.
- Document deployment expectations for sandbox, scratch-org, and production promotion flows.

## Reference Links

- [Salesforce DX Developer Guide](https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/)
- [Salesforce CLI Command Reference](https://developer.salesforce.com/docs/platform/salesforce-cli/guide/cli-reference.html)
- [Lightning Web Components Jest](https://github.com/salesforce/sfdx-lwc-jest)
