# Renovate Configuration Preset

This repository holds the shared [Renovate](https://docs.renovatebot.com) preset for the `3ware` GitHub organisation. The preset is defined in `default.json` and is consumed by repositories that extend `local>3ware/renovate-config`. Changes can affect dependency updates across the organisation, so keep them deliberate, minimal, and consistent with the documented policy.

## Tech stack

- Renovate shared preset in `default.json`, using Renovate's JSON configuration format.
- [Trunk](https://trunk.io) Code Quality (CLI 1.25.0), configured to validate `default.json` with the `renovate-preset` linter.
- GitHub Actions for CI and release automation.
- `.github/README.md` documents the preset's behaviour and how consuming repositories use it.

## Guidelines

- Treat `default.json` as organisation-wide policy. Before changing behaviour, inspect the existing preset and explain non-obvious settings with a concise comment or description.
- Check configuration options and matchers against the [Renovate documentation](https://docs.renovatebot.com/configuration-options/); do not add unsupported or speculative settings.
- Keep `.github/README.md` in sync with changes to the preset, including package rules and their effects.
- Follow `.editorconfig`: 2-space indentation, LF line endings and a final newline.
- Use British English spelling and grammar.

### Code Ownership

- CODEOWNERS assigns `@3ware/repo-maintainers` by default, with explicit exceptions for paths without a designated owner.
- Keep the paths without a designated code owner in CODEOWNERS and the PR Check `path-filters` list in sync - with the exception of `.github/workflows/pull-request-ci.yaml`.

### Linting and Formatting

- Run `trunk check` to validate preset changes. Use `trunk fmt` to apply configured formatting when needed. The trunk executable is at `.trunk/tools/trunk` if it is not on `PATH`.
- Keep repo-specific linter configs in `.trunk/configs/`, rather than the repository root.
- For linters shared by Trunk and CodeRabbit, keep CodeRabbit’s tool disabled where Trunk owns the corresponding check.

## Project structure

- `default.json`: the shared Renovate preset.
- `.github/renovate.json`: extends this preset for Renovate's own repository maintenance; it is not the shared preset.
- `.github/README.md`: explains the preset's behaviour, requirements and usage.
- `.trunk/trunk.yaml`: configures Trunk, including validation of `default.json`.

## Resources

- [Renovate configuration options](https://docs.renovatebot.com/configuration-options/)
- [Renovate configuration presets](https://docs.renovatebot.com/config-presets/)
