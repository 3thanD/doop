# Doop

<!-- made by doop publish; delete this line to keep your own edits -->

A small Mac admin toolkit: check a Mac for suspicious startup items and unneeded services, keep Homebrew current, and audit and lock down GitHub repos.

```
Doop: a small Mac admin toolkit.

  doop                 check this Mac          -> ~/doop-mac-report.txt
  doop update-brew     update Homebrew packages from official sources (asks first)
  doop github          check your GitHub repos -> ~/doop-github-report.txt
  doop github fix      fix what can be fixed safely (asks first)
  doop github setup    answer a few questions about what is private to you
  doop github scrub    erase private words from your repos, history included (asks per repo)
  doop update          install newer copies of your tools from ~/Downloads
  doop publish         save this script to your own GitHub repo (asks first)
  doop help            show this

The checks change nothing, except refreshing Homebrew's package list. No sudo.
Reports stay on this Mac, with your user name and anything that looks like a
secret masked.

"doop github" needs gh (signed in) and git, plus gitleaks to search for
passwords and API keys. It downloads temporary copies of your repos and deletes
them afterwards. Only "doop github scrub" changes your code or Git history. It also
needs git-filter-repo, and reads what to erase from ~/.config/doop/private.txt.
"doop github setup" writes that file for you, or edit it yourself:
  email:me@example.com          swap for your private GitHub address
  remove:resume.pdf             delete this file from all of history
  Some Name==>placeholder       replace text (or regex:PATTERN==>placeholder)
```

Needs macOS. The GitHub tools also need `gh`, `git` and `gitleaks`. It is not a virus scanner.
