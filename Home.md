<!-- Generated from docs/README.md; edit the repository source. -->

# CX User Handbook

Start with [Getting Started](https://github.com/BenjaminHerrera/CX/wiki/Getting-Started) if this is your first CX session.
The same guides are published in the [GitHub Wiki](https://github.com/BenjaminHerrera/CX/wiki).
Repository Markdown is the source of truth and is included in both distribution editions.

## Set Up and Use CX

| Guide | What you will learn |
|---|---|
| [Getting Started](https://github.com/BenjaminHerrera/CX/wiki/Getting-Started) | Check prerequisites, install, choose Codex or Claude, sign in and open a project |
| [Installation](https://github.com/BenjaminHerrera/CX/wiki/Installation) | Custom prefixes, portable bundles, Docker/FUSE prerequisites and removal |
| [Accounts and History Reference](https://github.com/BenjaminHerrera/CX/wiki/Accounts-and-History) | Subscription/API-key profiles, authentication, shared storage and native ownership limits |
| [Sessions](https://github.com/BenjaminHerrera/CX/wiki/Sessions) | Open the menu, search, rename, delete and complete a queued switch |
| [Workspaces and Environments](https://github.com/BenjaminHerrera/CX/wiki/Workspaces-and-Environments) | Host/container paths, extra files, filtering and persistent development tools |
| [SSH and Remote Files](https://github.com/BenjaminHerrera/CX/wiki/SSH-and-Remote-Files) | Connect through an alias, hand off authentication, use commands and mount server files |
| [Slurm Setup](https://github.com/BenjaminHerrera/CX/wiki/Slurm-Setup) | Choose shared paths per alias and use existing CPU/GPU allocation functions |
| [Import Native Sessions](https://github.com/BenjaminHerrera/CX/wiki/Import-Native-Sessions) | Copy ordinary CLI histories, preview changes and handle conflicts or missing rollouts |
| [Upgrade and Back Up](https://github.com/BenjaminHerrera/CX/wiki/Upgrade-and-Back-Up) | Adopt the merged main branch, rebuild images and preserve private data |
| [Troubleshooting](https://github.com/BenjaminHerrera/CX/wiki/Troubleshooting) | Diagnose startup, menu, terminal, mount and allocation problems |
| [Command and Configuration Reference](https://github.com/BenjaminHerrera/CX/wiki/Command-Reference) | Complete options, settings, paths and remote-tool contracts |

## Understand the Data Model

- **Account:** a named Codex or Claude profile with private credentials/settings.
- **Session:** a conversation, shared among accounts of its original CLI.
- **Workspace:** a local project mounted at `/workspace/main`, with optional extras and remote view.
- **SSH shell:** a separate stateful remote terminal; the assistant still runs locally in Docker.
- **Environment:** a persistent named development environment associated with the local project's path.

CX does not translate histories between CLIs, bypass native account restrictions,
or make remote commands read-only when a file mount is read-only. See the
[access model](https://github.com/BenjaminHerrera/CX/wiki/Architecture#access-boundaries).

## Contribute or Maintain

| Guide | Purpose |
|---|---|
| [Contributing](https://github.com/BenjaminHerrera/CX/wiki/Contributing) | Issues, branches from main, PR review and project policies |
| [Development](https://github.com/BenjaminHerrera/CX/wiki/Development) | Component map, local setup and appropriate checks |
| [Architecture](https://github.com/BenjaminHerrera/CX/wiki/Architecture) | Persistence, terminal supervision and access boundaries |
| [Maintenance](https://github.com/BenjaminHerrera/CX/wiki/Maintenance) | Native/runtime verification and packaging |
| [GitHub Maintenance](https://github.com/BenjaminHerrera/CX/wiki/GitHub-Maintenance) | Wiki publication, issue triage, repository settings and releases |
| [V2 Integration History](https://github.com/BenjaminHerrera/CX/wiki/V2-Integration-History) | Completed integration scope and links to its merged PRs |
| [Support](https://github.com/BenjaminHerrera/CX/wiki/Support) | Report a reproducible problem with redacted output |
| [Security](https://github.com/BenjaminHerrera/CX/wiki/Security) | Report vulnerabilities privately |
| [Code of Conduct](https://github.com/BenjaminHerrera/CX/wiki/Code-of-Conduct) | Community expectations |

## Validation and Versions

The multi-CLI and menu integration is merged into `main`; `v2` is no longer
the implementation base. This did not change `VERSION`, currently `1.2.1`.
Use [Upgrade and Back Up](https://github.com/BenjaminHerrera/CX/wiki/Upgrade-and-Back-Up) for the current source workflow.

[CX-2 validation](https://github.com/BenjaminHerrera/CX/wiki/CX2-Validation) and [CX-7 validation](https://github.com/BenjaminHerrera/CX/wiki/CX7-Validation)
record implementation-time evidence and remaining live checks. A merged PR
does not turn a skipped provider, Windows Terminal, Docker or scheduler test
into a verified result. [Changelog](https://github.com/BenjaminHerrera/CX/blob/b85a0515dd7f4c8bec80c9af6ca2ea75855894c2/CHANGELOG.md) records user-visible changes.
