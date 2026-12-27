# Doop

<!-- made by doop publish; delete this line to keep your own edits -->

A small Mac admin toolkit: check a Mac for suspicious startup items and unneeded services, keep Homebrew current, and audit and lock down GitHub repos.

```
Doop: a small Mac admin toolkit.

  doop                 check this Mac          -> ~/doop-mac-report.txt
  doop update-brew     update Homebrew packages from official sources (asks first)
  doop github          check your GitHub repos -> ~/doop-github-report.txt
  doop github fix      fix what can be fixed safely (asks first)
  doop publish         save this script to your own GitHub repo (asks first)
  doop help            show this

The checks change nothing, except refreshing Homebrew's package list. No sudo.
Reports stay on this Mac, with your user name and anything that looks like a
secret masked.

"doop github" needs gh (signed in) and git, plus gitleaks to search for
passwords and API keys. It downloads temporary copies of your repos and deletes
them afterwards. Nothing here ever changes your code or your Git history.
```

Needs macOS. The GitHub tools also need `gh`, `git` and `gitleaks`. It is not a virus scanner.
