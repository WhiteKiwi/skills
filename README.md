<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/skills-cover-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/skills-cover-light.svg">
  <img src="assets/skills-cover-light.svg" alt="WhiteKiwi Skills — Clear intent. Useful skills." width="100%">
</picture>

# WhiteKiwi Skills

**Focused workflows. Explicit boundaries. Verified outcomes.**

Portable agent skills for reference research, design guidelines, PIP integration, local schedules, and native user services. Install only what you need.

[Choose a skill](#choose-a-skill) · [Install](INSTALL.md) · [Workflows](docs/workflows.md) · [Distribution](docs/distribution.md) · [Maintain](docs/maintaining.md)

## Choose a skill

| You want to… | Use | What you get |
|---|---|---|
| Learn how practitioners have solved a similar problem | **[Find References](skills/find-references/SKILL.md)** | Credible examples, practitioner guidance, and a first step suited to your constraints |
| Create, audit, or implement a visual system | **[Create Design Guideline](skills/create-design-guideline/SKILL.md)** | A canonical guideline, evidence-backed findings, semantic tokens, and visual QA for authorized changes |
| Build with PIP and improve its shared components | **[Kiwi Design System](skills/kiwi-design-system/SKILL.md)** | PIP integration, scoped improvement proposals, upstream contributions, and consumer verification |
| Find out why a local job did not run | **[Locron](skills/locron/SKILL.md)** | Version-aware diagnosis, dry-run previews, and exact-target verification |
| Manage native services for your login account | **[Loboot](skills/loboot/SKILL.md)** | Read-only previews, explicit runtime/activation changes, and ownership-aware diagnosis |

**Which design skill?** Use `create-design-guideline` for brand and product guideline creation, audits, and implementation. Choose `kiwi-design-system` when the product uses PIP and needs its components, tokens, or a shared improvement. Both are self-contained and independently installable.

`design-guidelines` has been consolidated into `create-design-guideline`. See the [migration guidance](INSTALL.md#migrate-from-design-guidelines) for existing installations.

Pushman is maintained separately in [pushmanhq/skills](https://github.com/pushmanhq/skills).

## Quick start

### Portable skills

With Node.js/npm and Git available, list the collection first:

```sh
npx skills add WhiteKiwi/skills --list
```

Then choose a skill and your agent interactively:

```sh
npx skills add WhiteKiwi/skills --skill create-design-guideline
```

The [Vercel skills CLI](https://github.com/vercel-labs/skills) supports clients including Cursor, Gemini CLI, GitHub Copilot, OpenCode, and Hermes. Installation support does not guarantee that every client exposes the same tools. Review the selected destination and back up existing same-name skills before replacing them. [Client-specific commands →](INSTALL.md)

### Native clients

<details open>
<summary><strong>Hermes Agent</strong> · GitHub tap, no separate registry account</summary>

```sh
hermes skills tap add WhiteKiwi/skills
hermes skills inspect WhiteKiwi/skills/skills/create-design-guideline
hermes skills install WhiteKiwi/skills/skills/create-design-guideline
```

Uses the authored `skills/` directories and their supporting files. Review Hermes' community-skill scan before installing; no force flag is needed in the documented path.

</details>

<details>
<summary><strong>Claude Code</strong> · independent plugins</summary>

```sh
claude plugin marketplace add WhiteKiwi/skills
claude plugin install create-design-guideline@whitekiwi-skills
```

</details>

<details>
<summary><strong>Codex / ChatGPT</strong> · independent plugins</summary>

```sh
codex plugin marketplace add WhiteKiwi/skills
codex plugin add create-design-guideline@whitekiwi-skills
```

Use the installed client's plugin catalog UI where available. CLI commands apply to Codex CLI.

</details>

<details>
<summary><strong>OpenClaw</strong> · ClawHub or local payload</summary>

```sh
openclaw skills install @whitekiwi/create-design-guideline
```

This requires a published ClawHub version. A GitHub push alone does not publish to ClawHub. For unpublished versions, clone the repository and install the generated local payload using [the installation guide](INSTALL.md).

</details>

For Git-backed clients, replace `create-design-guideline` with `find-references`, `kiwi-design-system`, `locron`, or `loboot`. Adding a catalog never means installing the entire collection.

## Try it

```text
Use find-references to compare how CLI authors help a new user run their first command.
Use create-design-guideline to create a brand and product guideline for this app.
Use create-design-guideline to audit our light/dark themes and interaction states.
Use create-design-guideline to implement the approved guideline and verify the changed screens.
Use kiwi-design-system to apply PIP and propose a shared component improvement.
Use locron to explain why the backup job did not run.
Use loboot to preview this user service without starting or enabling it.
```

| Workflow | Prerequisites |
|---|---|
| Find References | Access to the original materials or a way to search and open public sources |
| Create Design Guideline | Product context and assets; Node.js for the bundled contrast checker, or an equivalent verified measurement |
| Kiwi Design System | A PIP product or explicit request to adopt it; access to the app and design-system source; Node.js and the repository-pinned package manager for builds |
| Locron | [Locron CLI](https://github.com/WhiteKiwi/locron#installation) on `PATH`; workflow tested through 0.9.2 |
| Loboot | [Loboot CLI](https://github.com/WhiteKiwi/loboot/blob/main/docs/INSTALL.md) on `PATH`; 0.1.0 contract, offline-tested on both backends; real login-session acceptance remains separate |

An instruction-only client can use the guidance, but CLI operations, browser research, and rendered UI checks require the corresponding tools. Installing a skill does not install those tools or authenticate their services.

[Detailed workflow examples and setup →](docs/workflows.md)

## Small workflows, clear boundaries

- **Evidence before action.** Inspect the installed tool and current state before making changes
- **Authorization stays scoped.** A guideline, audit, or draft request does not authorize deployment or a notification
- **Verification is explicit.** Measure color pairs, read back changed jobs and services, and distinguish accepted sends from confirmed delivery
- **One source, independent releases.** Authored skills generate platform packages with per-skill versions and reproducible checksums

<details>
<summary><strong>Design helper: measure contrast without guessing</strong></summary>

From the installed `create-design-guideline` directory:

```sh
node scripts/contrast-check.mjs '#171717:#C6FF4A'
node scripts/contrast-check.mjs --min 4.5 --json '#171717:#C6FF4A'
```

Report mode measures without failing on low contrast. `--min` enables a gate. Exit codes: `0` for a report or passing gate, `1` for a missed threshold, `2` for invalid input. The helper accepts opaque sRGB hex pairs; resolve alpha, CSS tokens, OKLCH, or P3 separately. Color-pair checks alone do not establish WCAG conformance.

</details>

## Verification

[![Validate](https://github.com/WhiteKiwi/skills/actions/workflows/validate.yml/badge.svg)](https://github.com/WhiteKiwi/skills/actions/workflows/validate.yml)

Builds, generated adapters, contrast helpers, and regression tests run in CI. See [Actions](https://github.com/WhiteKiwi/skills/actions) for the exact checked revision. Runtime-dependent checks are reported separately when their tools are absent.

## For maintainers

```sh
git clone https://github.com/WhiteKiwi/skills.git
cd skills
./scripts/validate.sh
```

Python 3 and Node.js run the local build and tests. Optional official validators are detected when installed; CI installs its pinned validators.

```text
skills/          Authored, portable workflows
catalog.json     Independent versions and packaging metadata
plugins/         Generated Claude / Codex plugins
platforms/       Generated OpenClaw payloads
skills.sh.json   Generated discovery categories for skills.sh / Hermes
scripts/         Deterministic build, validation, release
tests/           Packaging, safety, and behavior regressions
```

Change sources, rebuild, validate, then commit. Keep each workflow independently installable. [Build and release guide →](docs/maintaining.md)

## Distribution status

Hermes can consume this public repository as a community tap. The portable source is ready for the skills CLI; skills.sh discovery depends on real installs and indexing. Neither means an official endorsement or a guaranteed store listing.

[Supported routes, publication requirements, and other directories →](docs/distribution.md)

## Design

Repository artwork follows [PIP, the WhiteKiwi design system](https://design.whitekiwi.link/): quiet neutral canvas, editorial type, and one kiwi signal. [Artwork contract and source values](docs/repository-design.md). `create-design-guideline` remains brand-agnostic; `kiwi-design-system` specifically applies and improves PIP.

## License

[MIT-0](LICENSE) for this catalog and its skill artifacts. External tools retain their own licenses; no Locron or Loboot implementation code is bundled.
