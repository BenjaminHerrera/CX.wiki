<!-- Generated from docs/GETTING-STARTED.md; edit the repository source. -->

<a id="getting-started"></a>

# 🚀 Getting Started

[Handbook home](https://github.com/BenjaminHerrera/CX/wiki/Home) · [Installation options](https://github.com/BenjaminHerrera/CX/wiki/Installation) · [Troubleshooting](https://github.com/BenjaminHerrera/CX/wiki/Troubleshooting)

CX runs Codex or Claude Code in a Docker container on your computer. You open
one of your projects, and the assistant works on it. Follow the steps from top
to bottom. Run every command in a normal terminal on your computer.

<a id="before-you-start"></a>

<a id="check-your-computer"></a>

## 🩺 Check Your Computer

You need:

- Linux, or Windows with WSL2
- Docker, running on the same computer
- Bash 4+, Python 3.11+ and Git
- A Codex or Claude account. CX does not include one.

These commands have to work as your normal user, without `sudo`:

```bash
docker info
python3 --version
```

If one of them fails, see [Prepare Your Computer](https://github.com/BenjaminHerrera/CX/wiki/Installation#1-prepare-docker).

<a id="install-from-the-repository"></a>

<a id="install-cx"></a>

## 📦 Install CX

```bash
git clone https://github.com/BenjaminHerrera/CX.git
cd CX
./install.sh
export PATH="$HOME/.local/bin:$PATH"
cx --doctor
```

The first installation builds a Docker image and can take several minutes. Add
the `export` line to `~/.bashrc` as well, so that new terminals find `cx`.

`cx --doctor` lists what CX found. If a line says `MISSING`, fix that first.

<a id="choose-your-first-account"></a>

<a id="add-an-account-and-sign-in"></a>

## 👤 Add an Account and Sign In

An account in CX is a login with a name you choose, such as `personal` or
`work`. Create one for the assistant you want to use:

| Assistant | 1. Create the account | 2. Sign in |
|---|---|---|
| Codex | `cx accounts add --agent codex --account personal --auth subscription` | `cx --agent codex --account personal --login` |
| Claude | `cx accounts add --agent claude --account personal --auth subscription` | `cx --agent claude --account personal --login` |

Complete the sign-in steps on the screen yourself. CX does not reuse a login
from Codex or Claude outside CX. Then check the result:

```bash
cx accounts list
cx --agent codex --account personal --auth-status     # or --agent claude
```

You can add more accounts later. For API keys, see
[Authentication](https://github.com/BenjaminHerrera/CX/wiki/Accounts-and-History#authentication).

<a id="open-a-project"></a>

## 📁 Open a Project

```bash
cx ~/projects/app
```

Use the path of one of your projects. CX refuses your home directory, because it
contains your logins.

1. Type the number of your account and press Enter.
2. For Claude, CX asks once whether you [trust the project](https://github.com/BenjaminHerrera/CX/wiki/Workspaces-and-Environments#trust-a-project).
3. CX starts a new conversation. If you already have conversations, it opens
   the Sessions menu instead. Press `n` there to start a new one.
4. Ask for something, for example:

   > Look at main/ and explain how to run this project's tests.

Inside CX, your project is at `/workspace/main`. It is your real project, not a
copy. The assistant can change every file in it and usually does not ask before
it runs a command. Commit your work first.

To skip the account question, name the account:

```bash
cx --agent codex --account personal ~/projects/app
```

<a id="return-to-a-conversation"></a>

<a id="leave-and-come-back"></a>

## 💬 Leave and Come Back

CX shortcuts start with **Ctrl-]**. Press it, let go, then press the next key:

| Key | Effect |
|---|---|
| **s** | Open Sessions, the list of your conversations |
| **?** | Show every shortcut. Esc closes the help |
| **q** | Exit CX and stop its assistants. Conversations stay saved, an unsent draft does not |

To continue later, open the project again with `cx ~/projects/app`, select a
conversation with the arrow keys and press Enter. [Sessions](https://github.com/BenjaminHerrera/CX/wiki/Sessions)
explains how to search, rename, archive and switch.

<a id="choose-your-next-task"></a>

<a id="choose-your-next-step"></a>

## 📚 Choose Your Next Step

| You want to… | Guide |
|---|---|
| Bring in conversations from your normal Codex or Claude | [Import Native Sessions](https://github.com/BenjaminHerrera/CX/wiki/Import-Native-Sessions) |
| Share more files or keep tools installed | [Workspaces and Environments](https://github.com/BenjaminHerrera/CX/wiki/Workspaces-and-Environments) |
| Hand a GitHub issue to CX | [Issue Workflows](https://github.com/BenjaminHerrera/CX/wiki/Issue-Workflows) |
| Use `gh` inside CX | [GitHub CLI Access](https://github.com/BenjaminHerrera/CX/wiki/Accounts-and-History#github-cli-access) |
| Work on a server | [SSH and Remote Files](https://github.com/BenjaminHerrera/CX/wiki/SSH-and-Remote-Files) |
| Use Slurm CPU or GPU sessions | [Slurm Setup](https://github.com/BenjaminHerrera/CX/wiki/Slurm-Setup) |
| Test whether both assistants can connect | [Connection check](https://github.com/BenjaminHerrera/CX/wiki/Command-Reference#test-both-provider-connections) |
| Upgrade or back up CX | [Upgrade and Back Up](https://github.com/BenjaminHerrera/CX/wiki/Upgrade-and-Back-Up) |
| Fix a problem | [Troubleshooting](https://github.com/BenjaminHerrera/CX/wiki/Troubleshooting) |
