# Licoler — Personal Developer Hub

This repository is intended to be named exactly `Licoler` and owned by the `Licoler` account. GitHub shows its root `README.md` on the profile page when that special repository is public.

## Setup

1. Place these files in the root of the public `Licoler/Licoler` profile repository.
2. In **Settings → Secrets and variables → Actions**, add a repository secret named `METRICS_TOKEN`.
   - Create a **classic personal access token with no scopes** for public profile metrics. The Metrics action currently needs a classic token for its GraphQL requests; fine-grained tokens are not supported by this pinned release.
   - Add scopes only if you later enable plugins that need them. Private repository access can require the broad `repo` scope, so leave it off for this public profile setup.
   - Keep the token in GitHub Secrets; never paste it into a workflow or README.
3. In **Settings → Actions → General → Workflow permissions**, allow workflows to read and write repository contents. This is needed for generated SVG commits.
4. In **Settings → Public profile → Contributions & Activity**, enable private contribution counts if you want GitHub's public contribution calendar to include them. This does not expose private repository names or code.
5. Open **Actions** and manually run **Refresh GitHub Metrics** and **Refresh Profile Visuals** once. Verify their runs finish successfully and generated SVG files appear.

## Secrets and permissions

| Name | Required | Use |
| --- | --- | --- |
| `METRICS_TOKEN` | Yes | Classic personal access token without scopes for public Metrics GraphQL queries. Keep it as a repository secret. |
| `GITHUB_TOKEN` | Created by GitHub | Reads public contribution data and writes generated files in this repository. No manual secret is needed. |

The workflows use `GITHUB_TOKEN` for generated files wherever possible. Metrics has its own `METRICS_TOKEN` because it uses GitHub GraphQL queries and optional extended profile data. Do not create a secret named `GITHUB_TOKEN`; GitHub reserves that name for the workflow token.

## Update schedule and conflict prevention

- Metrics runs daily at 00:17 UTC.
- The contribution calendar, snake, and cards run daily at 00:47 UTC.
- Both workflows use the same `profile-refresh` concurrency group. They do not run concurrently or cancel an active refresh.
- The visual workflow commits the generated files once, after all generators complete.
- Both workflows can also be started manually from **Actions → workflow → Run workflow**.

Scheduled jobs use UTC. GitHub may delay scheduled workflows during periods of high load.

## Generated files

| Path | Generator |
| --- | --- |
| `github-metrics.svg` | `lowlighter/metrics` |
| `profile-3d-contrib/` | `yoshi389111/github-profile-3d-contrib` |
| `assets/github-contribution-grid-snake*.svg` | `Platane/snk` |
| `assets/profile-cards/cards.*.svg` | `seijikohara/profile-cards-action` |

Small preview SVGs are included for these paths so the README renders before the first Actions run. The generators replace the relevant preview files with real account data.

The trophy card in the README is served by the public `github-profile-trophy.vercel.app` endpoint; it does not need a workflow or secret.

## Local visual assets

| Path | Purpose |
| --- | --- |
| `assets/terminal.svg` | Animated terminal header; the text remains readable when animation is unavailable. |
| `assets/pixel-bot.svg` | Small, locally drawn pixel-art profile mascot. |
| `assets/tech-stack.svg` | Locally drawn stack badges, limited to technologies confirmed in public repositories. |

The generated-image files start as explicit `DATA PENDING` placeholders. They contain no activity counts and are replaced by the corresponding workflow after its first successful run.

## Pinned integrations

| Integration | Pinned release | Use |
| --- | --- | --- |
| `lowlighter/metrics` | `v3.34` | Daily metrics SVG |
| `yoshi389111/github-profile-3d-contrib` | `v0.9.3` | 3D calendar |
| `Platane/snk` | `v3.5.0` | Contribution snake |
| `seijikohara/profile-cards-action` | `v1.0.0` | Overview, languages, contribution cards |
| `actions/checkout` | `v4.2.2` commit SHA | Visual workflow checkout |

Community actions are version-pinned to releases; the checkout action is pinned to its full commit SHA. Review upstream release notes before intentionally upgrading any pin.

## Check locally before committing

From the repository root:

```sh
# Parse workflow YAML (requires Ruby and the standard Psych library)
ruby -e 'require "yaml"; ARGV.each { |f| YAML.load_file(f); puts "OK: #{f}" }' .github/workflows/metrics.yml .github/workflows/profile-assets.yml

# Check Markdown links and anchors with lychee, if installed
lychee --offline README.md docs/SETUP.md
```

GitHub Actions also parses workflow files when they are pushed. Review generated SVGs in the workflow run before relying on the first render.

## Adjust the profile

- Edit the featured-project list in `README.md` when a different project best represents current work.
- Add languages or tools to the `TECHNOLOGIES` section only after they appear in a real project.
- Update the terminal banner in `assets/terminal.svg` to change its color or copy.
- Remove an integration's image block and workflow step if that integration is no longer wanted.
