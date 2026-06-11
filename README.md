# StarLegends Contracts

Soroban smart contract repository for the StarLegends strategy game.

This repository contains the on-chain contract layer for StarLegends, including the contract metadata, development tooling, and integration guidance required by backend and frontend services.

## Overview

StarLegends is a play-to-earn space strategy game built on Stellar Soroban. The contract layer implements the game economy, NFT assets, token rewards, marketplace trading, battle logic, and governance flows.

This repository is intended for:

- Soroban smart contract source code and deployable modules
- contract integration metadata for other repos
- developer tooling for Solidity-style contract linting and formatting
- branch and commit workflow enforcement for contributors

## Repository Structure

The repository includes:

- `CONTRACT_INTEGRATION.md` — integration guide for backend/frontend consumers
- `CONTRIBUTING.md` — contribution workflow, branch rules, and PR guidance
- `.solhint.json` — Solidity linting rules and project style enforcement
- `.lintstagedrc.json` — staged file linting configuration for pre-commit hooks
- `.husky/` — Git hook scripts for pre-commit validation
- `.prettierrc` — Prettier formatting rules
- `package.json` — development tooling, scripts, and dependency configuration

## Getting Started

### Prerequisites

- Node.js 18+ or compatible version
- npm
- Git

### Install dependencies

```bash
cd /workspaces/contracts
npm install
```

This installs:

- `prettier` for formatting Markdown and config files
- `solhint` for Solidity linting
- `husky` for Git hooks
- `lint-staged` for staged-file validation
- `validate-branch-name` for branch naming enforcement

## Development Workflow

### Branch creation

Create a branch from `main` for every change:

```bash
git checkout main
git pull origin main
git checkout -b feature/<topic>
```

Branch names are enforced using `validate-branch-name`.
Allowed branch patterns:

- `main`
- `develop`
- `feature/<topic>`
- `fix/<topic>`
- `chore/<topic>`
- `docs/<topic>`
- `refactor/<topic>`
- `hotfix/<topic>`

### Commit and push

Keep commits focused and descriptive. Use the imperative style and common prefixes such as:

- `feat:` for new features
- `fix:` for bug fixes
- `chore:` for maintenance
- `docs:` for documentation updates
- `refactor:` for internal restructuring
- `test:` for tests

### Pre-commit validation

A Husky pre-commit hook runs automatically and enforces:

- branch name validation (`npm run validate-branch-name`)
- staged-file linting via `lint-staged`

## Scripts

| Script                         | Description                                                                |
| ------------------------------ | -------------------------------------------------------------------------- |
| `npm run format`               | Format repository Markdown/config files with Prettier                      |
| `npm run lint:solidity`        | Lint Solidity files with Solhint                                           |
| `npm run fix`                  | Format and automatically fix Solidity files (`prettier` + `solhint --fix`) |
| `npm run validate-branch-name` | Validate the current branch against naming conventions                     |
| `npm run test`                 | Placeholder test command                                                   |

## How to Run

After installation, use these commands while working in this repository:

```bash
pnpm install
pnpm run format
pnpm run lint:solidity
pnpm run validate-branch-name
```

For an automatic formatting + Solidity fix step, run:

```bash
pnpm run fix
```

The Husky hook is installed automatically via `npm install` and will run on commit.

## Contract Integration

For details on how other StarLegends services should interact with contract functionality, see `CONTRACT_INTEGRATION.md`.

This repository should expose the contract interface and deployment metadata that backend and frontend services use to:

- identify Soroban contract addresses
- call contract read-only functions
- execute signed transactions
- verify NFT and token state
- keep off-chain state in sync with on-chain assets

## Linting and Formatting

Use the following commands during development:

```bash
npm run format
npm run lint:solidity
```

If you add or modify Solidity files, ensure they are linted and pass the rules defined in `.solhint.json`.

## Contributing

See `CONTRIBUTING.md` for branch conventions, code review expectations, pull request guidance, and the full contributor workflow.

## Notes

This repository is intended to grow as StarLegends contract modules are added. Keep documentation and tooling in sync with contract API changes.

## License

This repository is licensed under the terms of the `LICENSE` file.
