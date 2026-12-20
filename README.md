# Italia Open Source website

> [!IMPORTANT]
> **This project is archived.** The site stays online as a read-only snapshot at
> <https://italia-opensource.github.io/italiaopensource.com>, and the repository no longer accepts
> contributions.

## Why it is archived

I decided to archive Italia Open Source and European Open Source.

The open-source world is changing, and not the way I expected. AI lets anyone create and run
projects with a speed and a capacity never seen before. Open source grew on community and on the
exchange of ideas, and that is what produced standards over time, through stable, maintained and
widespread projects.

Today projects are more and more a one-man show: code published with AI-generated documentation
for developers and users (the agent will read it anyway), used in 99% of cases only by the
developer who "built" it. The sense of community and the exchange of ideas are fading.

In my view, Italia Open Source and European Open Source are anachronistic today. This does not
mean that open source is dead or that there are no valuable projects. I see the flood of new
projects as a sign of a narrow view of software, because building your own solution now costs
very little.

Thanks to all the contributors (more than 100 people), to all the projects listed (more than 450)
over these years, and to the communities and events across Italy we partnered with. All of this
let me meet many people, learn new things and challenge myself.

Fabrizio Cafolla

## About

The website for [Italia Open Source](https://italia-opensource.github.io/italiaopensource.com), the
fully open-source platform that discovers and explores Italy's tech innovations: open-source
projects, tech communities, partners and reports.

Built with the [harness-walle](https://github.com/FabrizioCafolla/harness-walle) Astro design
system. The catalog data is synced from
[awesome-italia-opensource](https://github.com/italia-opensource/awesome-italia-opensource).

## Development

Everything runs through `just` (see `just --list`):

```bash
just dev        # install deps + start the dev server → http://localhost:4321
just build      # production build (static, output in dist/)
```

Or directly with yarn: `yarn dev`, `yarn build`, `yarn lint`.

## Data sync

The `opensource` and `community` catalogs are Astro content collections
(`src/content.config.ts`) loaded from `src/content/data/*.json`, synced from the awesome repo.
The Partners page (`src/pages/partners/index.astro`) is a hand-maintained list, not synced data.

```bash
just sync-database                       # from the published awesome-italia-opensource (main)
just sync-database <ref> <local-path>    # from a local clone, offline
```

In CI the `Sync Database` workflow runs this on a `repository_dispatch` from the awesome repo and
opens a pull request with the updated data.

## Deploy

Deployed to **GitHub Pages** on every push to `main` (`.github/workflows/deploy.yml`), served at
<https://italia-opensource.github.io/italiaopensource.com> under the `/italiaopensource.com` base
path (`astro.basePath` in `src/configs/app.json`). No custom domain and no server-side
infrastructure.

## Design system

`src/@walle/` is the managed harness-walle design system — do not hand-edit it; it is re-synced with
`just walle-update`. Your customizations live in `src/configs/` (branding, navbar, footer, theme),
`src/styles/`, `src/pages/`, `src/components/` and `src/content/`.

## License

See the `LICENSE` file.
