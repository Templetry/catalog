# AGENTS.md - Templetry default catalog (public repo)

The official template registry. `registry.json` (schema v2) lists every parent repo, its forms and the common pieces. The CLI, the desktop app and the MCP server read it. MIT.
**`main` is live:** the engine's default registry URL points at `registry.json` on `main`, so a merge reaches users at once.

## Layout
- `registry.json`: the data
- `bin/validate.mjs`: validator
- `README.md`: parents/forms table and format notes
- `.github/workflows/validate.yml`: runs the validator on push to `main`, pull requests, weekly and by hand

## Check (from CI; not run when this file was written)
```sh
node bin/validate.mjs     # Node 22 in CI, no dependencies to install
```
It reads files from GitHub over the network. `GITHUB_TOKEN` is optional and raises the rate limit; never write it to a file. No build or lint step exists.

## What the validator enforces
- `schema_version` is 2. Parents need `key`, `label`, `repo`, `ref`, `forms`; forms need `form`, `name`, `path`, `status`, `description`; pieces need `name`, `repo`, `ref`, `path`.
- Parent keys, form names per parent and template names are unique.
- `status` is `ready`, `preview` or `deprecated`. The README says `ready` | `planned`; the validator is what CI enforces.
- `kinds` only from: frontend, backend, database, infra, multiplatform, android, ios, desktop, cli. `languages` and `frameworks` are kebab-case.
- Each form's `<path>/template.yml` and each piece's `<path>/piece.yml` must exist at the declared repo and ref.
- Manifest `name`, `kinds`, `languages` and `frameworks` must match the registry entry, in the same order.
- A form not mentioned in the README is a warning: add it to the table anyway.

## Dependencies between repos
- Forms live in parent repos (`Templetry/<parent>`); common pieces in Templetry/pieces. Change the source repo first, then the registry.
- A piece and its registry entry check each other (pieces CI reads this `main`), so one side fails until both are merged. Tell the owner the order.
- Templetry/engine parses this schema (`catalog` package); Templetry/desktop uses it too.

## Conventions
- The format is public API: add fields compatibly; do not rename or remove them without an agreed schema version change.
- `status: ready` is only for a form whose parent CI builds it green.
- A new form needs a `template.yml`, an `AGENTS.md` and a job in its parent's Verify workflow.
- Several piece directories may share one `name` if their `applies_to` lists are disjoint.
- English for data descriptions, docs and commit messages; match the existing JSON formatting (2 spaces).
- Commits use the owner's configured git identity, with no `Co-Authored-By` or any other trailer. Commit or push only when asked.

## Do not
- Do not push to `main` or merge a pull request without the owner's approval (it is live).
- Do not create tags or releases.
- Do not remove or rename a parent, form or piece unless asked: existing projects and users refer to them.
- Do not add secrets, private repo names or local paths. Do not change repository settings (owner only).
