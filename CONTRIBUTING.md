# Contributing

Feedback is as welcome as code. You don't need to be a programmer to help.

## Give feedback

[Open an issue](https://github.com/3thanD/doop/issues/new/choose) and pick a form. "This message confused me" is a useful report. Please remove private details first, and don't paste a whole report.

Found a security problem? See [SECURITY.md](SECURITY.md) instead of opening a public issue.

## Make a change

1. **Fork** the repo with the button at the top of the page. That gives you your own copy.
2. **Clone** it and make a branch:

   ```bash
   git clone https://github.com/YOUR-USERNAME/doop.git
   cd doop
   git checkout -b my-change
   ```

3. **Edit**, then try it without installing anything:

   ```bash
   ./doop help
   ./toolbox
   shellcheck -S warning doop toolbox   # brew install shellcheck
   ```

4. **Commit and push** to your fork:

   ```bash
   git commit -am "Say what changed"
   git push -u origin my-change
   ```

5. **Open a pull request** back to `main`. GitHub shows a button for it on your fork.

Every pull request is checked automatically, including a run on a real Mac. For a big change, open an issue first so we can agree on it before you spend the time.

## House rules

- **Ask before changing anything.** Checks only read. Anything that changes a computer or a repo shows what it will do and defaults to no.
- **No `sudo`**, and nothing is sent anywhere except GitHub and Homebrew.
- **Use the Bash that ships with macOS** (version 3.2), so no `mapfile`, `declare -A`, or `${x,,}`.
- **Write messages in plain words.** Say what happened and what to do next.
- **Test `scrub` on a throwaway repo**, never on one you care about.
