<!-- Generated from docs/README.md; edit the repository source. -->

<a id="cx-user-handbook"></a>

# 📚 CX User Handbook

New to CX? Start with [Getting Started](https://github.com/BenjaminHerrera/CX/wiki/Getting-Started). The same guides are
in the [GitHub Wiki](https://github.com/BenjaminHerrera/CX/wiki) and in every
release.

<a id="set-up-and-use-cx"></a>

## 🚀 Set Up and Use CX

| Guide | What it covers |
|---|---|
| [Getting Started](https://github.com/BenjaminHerrera/CX/wiki/Getting-Started) | Install, sign in and open your first project |
| [Installation](https://github.com/BenjaminHerrera/CX/wiki/Installation) | Releases, portable bundles, other drives, build options and removal |
| [Upgrade and Back Up](https://github.com/BenjaminHerrera/CX/wiki/Upgrade-and-Back-Up) | Upgrade, back up your data and roll back |
| [Sessions](https://github.com/BenjaminHerrera/CX/wiki/Sessions) | Find, resume, rename, archive and switch between conversations |
| [CX on Your Phone](https://github.com/BenjaminHerrera/CX/wiki/CX-on-Your-Phone) | Use your conversations from Discord with your own bot |
| [Accounts and History](https://github.com/BenjaminHerrera/CX/wiki/Accounts-and-History) | Logins, API keys, shared conversations and GitHub access |
| [Workspaces and Environments](https://github.com/BenjaminHerrera/CX/wiki/Workspaces-and-Environments) | Share files, hide paths and keep development tools |
| [Import Native Sessions](https://github.com/BenjaminHerrera/CX/wiki/Import-Native-Sessions) | Copy conversations from your normal Codex or Claude installation |

<a id="work-with-servers-and-github"></a>

## 🌐 Work with Servers and GitHub

| Guide | What it covers |
|---|---|
| [Issue Workflows](https://github.com/BenjaminHerrera/CX/wiki/Issue-Workflows) | Hand over GitHub issues and get back reviewed, merged pull requests |
| [Watch for Changes](https://github.com/BenjaminHerrera/CX/wiki/Watch-for-Changes) | Wait for CI, reviews, commands or files |
| [SSH and Remote Files](https://github.com/BenjaminHerrera/CX/wiki/SSH-and-Remote-Files) | Work on a server and browse its files |
| [Slurm Setup](https://github.com/BenjaminHerrera/CX/wiki/Slurm-Setup) | Use CPU and GPU allocations |

<a id="look-things-up"></a>

## 💡 Look Things Up

| Guide | What it covers |
|---|---|
| [Command and Configuration Reference](https://github.com/BenjaminHerrera/CX/wiki/Command-Reference) | Every command, option, setting and path |
| [Issue Workflow Reference](https://github.com/BenjaminHerrera/CX/wiki/Issue-Workflow-Reference) | Brief format, limits, states and recovery rules |
| [Troubleshooting](https://github.com/BenjaminHerrera/CX/wiki/Troubleshooting) | Fix startup, menu, terminal, mount and allocation problems |
| [Changelog](https://github.com/BenjaminHerrera/CX/blob/main/CHANGELOG.md) | What changed in each version |

<a id="understand-the-data-model"></a>

## 🧱 Terms You Will See

- **Account:** a named Codex or Claude login with its own settings.
- **Session:** a conversation. Accounts of the same assistant share them.
- **Workspace:** your project at `/workspace/main`, plus anything else you share.
- **Environment:** development tools that stay installed for a project.
- **SSH shell:** a terminal on your server. The assistant still runs on your computer.
- **Workflow:** a run that takes a GitHub issue to a merged pull request.

CX does not convert conversations between Codex and Claude, and it does not lift
the limits of your accounts. Read the
[access model](https://github.com/BenjaminHerrera/CX/wiki/Architecture#access-boundaries) to see what the assistant can
reach.

<a id="contribute-or-maintain"></a>

## 🤝 Contribute or Maintain

| Guide | What it covers |
|---|---|
| [Contributing](https://github.com/BenjaminHerrera/CX/wiki/Contributing) | Report problems and propose changes |
| [Development](https://github.com/BenjaminHerrera/CX/wiki/Development) | Local setup, components and checks |
| [Architecture](https://github.com/BenjaminHerrera/CX/wiki/Architecture) | How CX is built and where its boundaries are |
| [Maintenance](https://github.com/BenjaminHerrera/CX/wiki/Maintenance) | Verification and packaging |
| [GitHub Maintenance](https://github.com/BenjaminHerrera/CX/wiki/GitHub-Maintenance) | Releases, wiki, triage and repository settings |
| [Support](https://github.com/BenjaminHerrera/CX/wiki/Support) · [Security](https://github.com/BenjaminHerrera/CX/wiki/Security) · [Code of Conduct](https://github.com/BenjaminHerrera/CX/wiki/Code-of-Conduct) | Project policies |

<a id="validation-and-versions"></a>

## 📜 Validation Records

These [records](https://github.com/BenjaminHerrera/CX/wiki/Validation-Records) describe what was tested when a feature was built.
They are not kept up to date. Current checks are in [Maintenance](https://github.com/BenjaminHerrera/CX/wiki/Maintenance),
and each release lists its own results and limits.
