# Contributing to doc-site

This repository holds the ecosystem documentation for the Modeled Information
Format (MIF) organization. Changes arrive by pull request against `main`.

## Reporting a problem

1. Search the [existing issues](https://github.com/modeled-information-format/doc-site/issues).
2. If none matches, open a new issue. Name the page, say what it states and
   what is wrong with it.

A problem with the specification itself belongs in the
[`MIF`](https://github.com/modeled-information-format/MIF/issues) repository.

## Making a change

1. Fork the repository and create a branch from `main`.
2. Edit the Markdown under `docs/`. Put a page in the Diataxis folder that
   fits it: `tutorials`, `how-to`, `reference` or `explanation`.
3. Build the site and read your page in it:

   ```bash
   npm ci
   npm run build
   npm run dev
   ```

4. Open a pull request against `main`.

## Checks

A pull request runs these checks:

| Check | What it does |
| --- | --- |
| `build` | Builds the site with `npm run build` |
| `sca` | Scans dependencies with OSV-Scanner |
| `sast` | Runs CodeQL |
| `style-gate` | Checks the org style rules |

## Style

Follow the org
[style guide](https://github.com/modeled-information-format/.github/blob/main/STYLE-GUIDE.md).
It is the only place the style rules are stated.

Every GitHub Action in a workflow is pinned to a full commit SHA.

## Decision records

The records under `docs/adr/` mirror those of the `MIF` repository. Propose a
change to a decision there, not here.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<scope>): <short summary>
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`.

## License

By contributing, you agree that your contribution is licensed under the
[MIT License](LICENSE).
