# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This repository has no numbered releases: the site is published from `main`.

## [Unreleased]

### Added

- **[Docs]**: the org style guide as a reference page,
  `docs/reference/style-guide.md`, published from `STYLE-GUIDE.md` in the
  `.github` repository.
- **[Repo]**: `README.md`, `CONTRIBUTING.md`, `SECURITY.md`, the MIT `LICENSE`
  and this changelog.
- **[Lint]**: the org's `.editorconfig` and `.markdownlint.json`, copied from
  the `.github` repository.
- **[CI]**: the `style-gate` workflow, which checks the org style rules on
  every pull request.
- **[Brand]**: `src/styles/mif-brand.css.lock`, which records the commit of
  the `.github` repository the stylesheet was copied from.

### Changed

- **[Docs]**: the decision records under `docs/adr/` are taken over from
  the `MIF` repository as of its commit `316e5df`. ADR-005 is superseded by
  the new ADR-038, which says that a namespace is written without an
  underscore before its base type. ADR-030 is new on this site, and the
  index lists ADR-001 to ADR-038.
- **[Docs]**: the tutorial, the API reference and the schema reference write
  a namespace without an underscore before its base type:
  `semantic/decisions`, not `_semantic/decisions`. Older documents that hold
  the underscore stay valid, and tools read both forms as the same namespace.
- **[Site]**: retrieval is shown as part of `mif-rs`, where the
  `mif-retrieval` program is now built and released. The home page card opens
  `/mif-rs/retrieval/`, and the "MIF ecosystem" sidebar group no longer lists
  `mif-retrieval`.
- **[Brand]**: `src/styles/mif-brand.css` is now the org's canonical
  stylesheet, byte for byte. It adds the light-theme accents, the state
  colors, a focus ring and the home page mark classes.
- **[Site]**: the home page mark is drawn with stylesheet classes and
  variables, so it follows the light and dark themes. It held hard-coded
  colors before.
- **[Site]**: the home page mark's center box is smaller and the lower two
  quadrants sit lower, so the box no longer covers the dot before
  "Explanation".
- **[Site]**: the home page carries "MIF home" and "Specification" as hero
  links, in place of "Read the spec".
- **[Site]**: the "MIF ecosystem" sidebar group matches the style guide. The
  archived research harness is no longer listed, and "mif-docs plugin" is now
  "mif-docs".
- **[Site]**: Astro is pinned to 7.5.3 and Starlight to 0.43.4, exactly.
- **[Docs]**: the decision records are named `ADR-NNN-kebab-title.md`, and
  their index is `docs/adr/README.md`. Their addresses on the site are
  unchanged.
- **[Docs]**: links to the `MIF` repository's decision records point at
  `docs/adr/`, where that repository now keeps them.
- **[Docs]**: the home page says mif-release is built from a bundle, and
  describes mif-docs as the org landing page does.
