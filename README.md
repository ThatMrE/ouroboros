# Ouroboros

A continuous monitoring and on-body dosing loop. This repository holds the public site, the pre-registered N=1 study protocol, the analysis code, and the data templates for an open self-experiment (Repair Continuum).

**Live site:** [https://ouroboros-dose.netlify.app](https://ouroboros-dose.netlify.app)

The site is static HTML. Netlify publishes `repair-continuum-site/` from the root [`netlify.toml`](netlify.toml). Methods, data, and code are meant to be released in the open; the site marks released data as CC-BY-4.0. Source code in this repository is MIT — see [LICENSE](LICENSE).

These files are a study record and a working reference. They are not medical advice, and they do not describe how to prepare or administer a compound.

## Repository

| Path | Contents |
|------|----------|
| `repair-continuum-site/` | Public site (HTML, SVG favicon, hero image) |
| `study-protocol/` | Pre-registration, analysis plan, data infrastructure, bench-test notes, OSF form |
| `analysis/` | Seeded allocation, randomization test, effect sizes, simulated dry run |
| `data-templates/` | Blank CSVs matching the data dictionary |
| `docs-site/` | Methods-only index (can be deployed as its own static site) |
| `diy-loop-notes/` | Unofficial AndroidAPS + Omnipod DASH notes |
| `redcap/` | REDCap data dictionary |
| `tools/` | REDCap dictionary helper |

## Local preview

There is no build step. From the repository root:

```bash
python3 -m http.server 8080 --directory repair-continuum-site
```

Open [http://127.0.0.1:8080/](http://127.0.0.1:8080/).

The methods index:

```bash
python3 -m http.server 8081 --directory docs-site
```

Open [http://127.0.0.1:8081/](http://127.0.0.1:8081/).

## Analysis pipeline

Statistics only. Dependencies are listed in `analysis/requirements.txt`.

```bash
make setup
make dry-run
```

`make help` lists the other targets. Read [`analysis/README.md`](analysis/README.md) before running the pipeline on real data. `make dry-run` uses simulated data and does not need a sealed keyfile.

## Deploy

The root `netlify.toml` sets `publish = "repair-continuum-site"` and sends security headers on every path (`X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`). A push to the linked branch updates [https://ouroboros-dose.netlify.app](https://ouroboros-dose.netlify.app).

`docs-site/` is not part of that publish directory. To ship the methods index on its own, set the Netlify base and publish directories to `docs-site` on a separate site. See [`docs-site/README.md`](docs-site/README.md).
