# notewiki-server

Backend API for the collaborative notes/wiki app.

## Setup
npm install
cp .env.example .env   # fill in values
npm run dev

## Branching Convention

Branch name pattern:

<issue_number>-<repo>-<type>/<short_description>

- `<issue_number>` - the GitHub issue this branch addresses (omitted for `release`)
- `<repo>` - `be` (backend) or `fe` (frontend)
- `<type>` - one of `feature`, `bugfix`, `chore`, `hotfix`, `release`
- `<short_description>` - 3-5 words, kebab-case

### Types

| Type | Meaning | Branches off | Targets | Example |
|---|---|---|---|---|
| `feature` | New functionality | `develop` | `develop` | `112-be-feature/add-dropdown-api` |
| `bugfix` | Fixing existing broken behavior | `develop` | `develop` | `114-fe-bugfix/fix-modal-close` |
| `chore` | Non-logic-changing addition (docs, config, infra, tooling) | `develop` | `develop` | `115-be-chore/update-readme` |
| `hotfix` | Urgent fix for production | `main` | `main` | `120-be-hotfix/fix-auth-crash` |
| `release` | Promote `develop` to `main` | `develop` | `main` | `release/2026-08-04` |

### Titles

Issue and PR titles follow:

<REPO>: <Type> - <Short description>

Example: `BE: Feature - Add Dropdown API`

### Merge rules

- **`develop`** — requires 1 approval from any collaborator + passing CI
- **`main`** — requires approval from a Code Owner + passing CI (only `release` and `hotfix` branches target `main`)
