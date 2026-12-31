<p align="center">
  <img src=".github/social-preview.png" width="860"
       alt="MIF Docs — ecosystem documentation. The line Written Once. Read By Both. above three points: tutorials and how-to guides, reference and explanation, decision records. On the right, four labeled quadrants (Tutorials, How-to guides, Reference, Explanation) around the chevron-M mark.">
</p>

# doc-site

[![CI](https://github.com/modeled-information-format/doc-site/actions/workflows/ci.yml/badge.svg)](https://github.com/modeled-information-format/doc-site/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Docs](https://img.shields.io/badge/docs-modeled--information--format.github.io%2Fdocs-5c4a32.svg)](https://modeled-information-format.github.io/docs/)

The ecosystem documentation for the Modeled Information Format (MIF)
organization. It is an [Astro](https://astro.build/) and
[Starlight](https://starlight.astro.build/) site, served at
<https://modeled-information-format.github.io/docs/>.

The normative MIF specification is not here. It is at <https://mif-spec.dev/>,
served from the [`MIF`](https://github.com/modeled-information-format/MIF)
repository.

## What is in this repository

| Path | Holds |
| --- | --- |
| `docs/tutorials/` | Lessons that teach by doing |
| `docs/how-to/` | Steps to reach one goal |
| `docs/reference/` | Facts to look up, including the [site topology](docs/reference/site-topology.md) and the published [style guide](docs/reference/style-guide.md) |
| `docs/explanation/` | Background and reasons |
| `docs/adr/` | Decision records ADR-001 to ADR-012, ADR-030 and ADR-038, mirrored from the `MIF` repository. See the [index](docs/adr/README.md) |
| `src/`, `public/`, `astro.config.mjs` | The site: theme, logo, favicon and sidebar |

`src/content/docs` is a symlink to `docs/`, so the site is built from the same
files a reader sees on GitHub.

## Build

Node 24 is what CI uses.

```bash
npm ci
npm run build      # writes dist/; expect "Complete!"
npm run dev        # local server at http://localhost:4321/docs/
```

## How the site is published

This repository has no Pages deployment of its own. The
[`modeled-information-format.github.io`](https://github.com/modeled-information-format/modeled-information-format.github.io)
repository checks it out, builds it and serves it under `/docs`. A merge here
does not start that deploy. The
[site topology](docs/reference/site-topology.md) page has the full map.

## Style

The org style rules are in
[`STYLE-GUIDE.md`](https://github.com/modeled-information-format/.github/blob/main/STYLE-GUIDE.md)
in the `.github` repository. The `style-gate` workflow checks them on every
pull request.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). To report a vulnerability, see
[SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE).
