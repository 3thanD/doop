# Doop and Toolbox

[![Tests](https://github.com/3thanD/doop/actions/workflows/test.yml/badge.svg)](https://github.com/3thanD/doop/actions/workflows/test.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Two small command-line tools for looking after a Mac.

- **Doop** checks a Mac for suspicious startup items and unneeded services, keeps Homebrew current, and audits and locks down your GitHub repos.
- **Toolbox** answers "what did I install in this terminal again?"

Both are plain Bash scripts you can read before you run. Neither uses `sudo`, and neither sends your reports anywhere.

## Install

You need macOS. This downloads both tools into `~/.local/bin`:

```bash
mkdir -p ~/.local/bin
for t in doop toolbox; do
  curl -fsSL "https://raw.githubusercontent.com/3thanD/doop/main/$t" -o ~/.local/bin/$t
  chmod +x ~/.local/bin/$t
done
```

If `~/.local/bin` isn't on your PATH yet, add it and open a new terminal window:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
```

Then try `doop help`.

Some commands need extra tools:

| Command | Needs |
|---|---|
| `doop`, `toolbox` | Nothing extra. They report more if you have [Homebrew](https://brew.sh). |
| `doop github` | `brew install gh gitleaks`, then `gh auth login` |
| `doop github scrub` | Those, plus `brew install git-filter-repo` |

## Doop

| Command | What it does | Changes anything? |
|---|---|---|
| `doop` | Checks this Mac and writes `~/doop-mac-report.txt` | No* |
| `doop update-brew` | Updates Homebrew packages from official sources only | Yes, asks first |
| `doop github` | Checks your repos and writes `~/doop-github-report.txt` | No |
| `doop github fix` | Turns on GitHub's free protections | Yes, asks first |
| `doop github setup` | Asks what is private to you, for `scrub` to use | Saves one local file |
| `doop github scrub` | Erases those private words from your repos, history included | **Yes, asks per repo** |
| `doop update` | Gets the latest Doop and Toolbox from this repo | Yes, asks first |
| `doop publish` | Keeps your own copy of Doop in your GitHub | Yes, asks first |

\* It refreshes Homebrew's package list, so the "outdated" results are right.

### Checking a Mac

`doop` looks at built-in protections, everything that starts by itself, who signed your apps, running programs, open network ports, DNS and proxy settings, shell startup files, and Homebrew.

Lines marked `CHECK` are worth a look. They don't mean something is malware. **Doop is not a virus scanner**: it finds unusual setups, not known viruses, and it doesn't check browser extensions.

Your user name and anything that looks like a password or token are masked in the Mac report. Read any report before sharing it, because it still describes your computer or your repos.

### Checking GitHub

`doop github` looks through each repo you own, including its history, for leaked passwords and keys, personal email addresses, sensitive files such as `.env`, and weak settings. It skips forks and organization repos.

`doop github fix` sets your private GitHub email for new commits, and turns on dependency alerts, automatic security pull requests, secret scanning and push protection. It then asks, repo by repo, about read-only Actions and making public repos private.

> If it finds a real password or key, replace it at the service it belongs to first. Deleting it from GitHub isn't enough.

### Erasing private details

`doop github setup` asks for things like your email, work domains and phone number, and saves them in `~/.config/doop/private.txt`. That file stays on your Mac. **Never upload it.**

`doop github scrub` then previews each repo and asks before rewriting it.

> [!WARNING]
> `scrub` rewrites Git history and force-pushes. Before you say yes:
>
> - Tell anyone else who uses the repo. Everyone needs a fresh copy afterwards, and pushing from an old copy puts the private details back.
> - Backups go in `~/doop-backups`. They still contain the private details, so delete them once you're happy.
> - GitHub can keep old commits reachable by their ID. [GitHub explains how to ask for their removal](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository).
> - It can't reach forks or copies that other people already made.

## Toolbox

```bash
toolbox
```

Lists the terminal picture viewers and file managers you have, your Homebrew tools with a description of each, your aliases and functions, and other command-line tools from places like `~/.local/bin`, Cargo and npm. It only reads.

It prints your aliases as written, so check for anything private before sharing a screenshot.

## Uninstall

```bash
rm ~/.local/bin/doop ~/.local/bin/toolbox
rm -rf ~/.config/doop ~/.local/share/doop
```

You can also delete the `doop-*-report.txt` files in your home folder, and `~/doop-backups` if you used `scrub`.

## Feedback and contributing

Tell me what broke, what confused you, or what you'd like it to do: [open an issue](https://github.com/3thanD/doop/issues/new/choose). Leave out private details, and don't attach a whole report.

Want to change something yourself? Fork it, make a branch, and send a pull request. [CONTRIBUTING.md](CONTRIBUTING.md) walks through each step, and it's written for people who haven't done it before. See [CHANGELOG.md](CHANGELOG.md) for what's new.

## About

Designed and maintained by [Ethan Davis](https://bonappel.com), and built with AI assistance. These tools are young, so read what they show you before saying yes. [MIT licensed](LICENSE), with no warranty.
