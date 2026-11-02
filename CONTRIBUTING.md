# Contributing

Dashboard is the configuration-driven reporting and analytics frontend. Changes
must preserve its documented contract with Framework, backward compatibility
for existing JSON definitions, and the backend's authority over security.

## Configuration feature contract

Any change that adds, changes, aliases, or deprecates a JSON configuration property must update all applicable parts of the configuration contract in the same change:

1. TypeScript configuration types.
2. Runtime validator and conditional dependencies.
3. Loader/parser/resolver behavior and defaults.
4. Public focused JSON example.
5. Applicable complete reference example.
6. `src/config/featureRegistry.ts`.
7. Configuration documentation.
8. Validator and loader regression tests.
9. Configuration coverage audit.
10. Relevant ignored runtime JSON only when locally necessary; never force-add it.

Run `npm run config:audit`, the full tests, type checking, lint, production build, and `git diff --check`. Missing registry example/document references or invalid public configurations fail the audit.

## Before you start

- Keep changes scoped to the frontend repository.
- For substantial features, discuss the intended behavior before investing in a large implementation.
- Read the [architecture](docs/ARCHITECTURE.md), including its [ownership boundary](docs/ARCHITECTURE.md#ownership-boundary), and the [roadmap](docs/ROADMAP.md) so you don't restart completed work.
- Never commit credentials, local `.env` files, generated builds, or coverage artifacts.
- Report suspected vulnerabilities privately to the repository maintainers. Do
  not include credentials, exploit data, or private deployment details in a
  public issue.

## Development workflow

1. Create a focused branch from the current default branch.
2. Install locked dependencies with `npm ci`.
3. Make the smallest cohesive change and add or update meaningful tests.
4. Update documentation when behavior, configuration, or public authoring rules change, and add a `CHANGELOG.md` entry. If you change a schema, re-validate the files in `examples/`.
5. Run the complete validation suite.

```bash
npm test
npm run lint
npm run typecheck
npm run build
git diff --check
```

## Engineering expectations

- Preserve TypeScript type safety and existing component accessibility.
- Keep SQL as the source of query/data logic and JSON as the source of UI/UX presentation.
- Do not add backend-specific implementation details or change backend code from this repository.
- Keep JSON Query configuration within the documented backend public contract.
- Do not introduce frontend SQL parsing or use JSON `request` definitions to carry SQL-backed resource logic.
- Avoid unrelated formatting or refactors in a focused change.
- Do not change tests only to make a failure disappear; fix the production behavior or update an assertion when the intended contract genuinely changed.
- Preserve public JSON compatibility unless a documented migration is approved.
- Use focused commits following `<type>(<scope>): <summary>` where practical,
  for example `docs(configuration): clarify database resolution`.

## Documentation and examples

- Update the canonical document instead of creating a competing description.
- Use relative links inside this repository and the published repository URL
  for cross-project links.
- Public examples must use illustrative data, contain no secrets, and pass
  `npm run config:audit`.
- Record behavior, configuration, security, deployment, or compatibility
  changes in `CHANGELOG.md`; do not rewrite historical entries.
- Release preparation must reconcile `package.json`, `src/config/version.ts`,
  the changelog, and release documentation without changing Framework's
  independent version.

## Pull requests and review

Describe the problem, chosen solution, affected configuration and user flows,
compatibility impact, security considerations, and exact validation results.
Include screenshots for visible UI changes. Reviewers should verify the
ownership boundary, schema completeness, accessibility, tests, documentation,
and example coverage before approval.

By contributing, you agree that your contributions will be licensed under the project's [MIT License](LICENSE).
