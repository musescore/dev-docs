# CI/Automation

This project covers CI builds and automation.

Project language is English. Write code, comments, commits, and documentation in English.

**Important:** documents must never contain secret values. Record only names and IDs.

## Repositories

- MF — `../../../muse_framework`
- MSS — `../../../MuseScore`
- AU — `../../../audacity`

MF is used in MSS and AU as the `muse` submodule.

## CI

CI is GitHub Actions.

In each repository:

- Workflows are in `.github/workflows`
- CI scripts are in `buildscripts/ci`

## Project structure

- `refs` — reference data in formats convenient for AI (`.md`, `.csv`). Catalog index: `refs/README.md`
- `research` — discussion notes and investigations. These are not accepted decisions.
- `tmp` — temporary and intermediate data. This folder can be deleted at any time, so keep nothing in it that must be preserved.

