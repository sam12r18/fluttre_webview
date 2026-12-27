# Repository instructions for contributors and AI agents

## Reuse-first development (mandatory)

- Before any change, including a small or urgent fix, read this file and all relevant nested `AGENTS.md` files, then inspect the affected existing implementation and repository conventions. Search the relevant entry points, routes, models, services, controllers, UI components/widgets, layouts, styles/assets, configuration/settings, schemas/migrations, and tests, where applicable.
- Extend the established shared implementation and source of truth instead of creating parallel versions. Reuse existing components (including repeated file-tree, list, or dialog patterns), layout/error-page designs, styles, APIs, helpers, and service abstractions. Use the existing settings mechanism/table when it fits; justify any new table, component, service, or abstraction by a genuine domain or integrity need.
- Keep established behavior, data, accessibility, permissions, and security intact. Respect deliberate project-specific boundaries and existing documentation; do not force abstraction where it conflicts with those boundaries. Keep changes scoped, verify the actual affected entry point and related regressions, and explicitly report what was not tested. Never access or modify production systems without explicit authorization.

For Flutter work, inspect `lib/` and existing widgets, navigation, platform integration, assets and widget tests before adding a new widget or platform abstraction.
