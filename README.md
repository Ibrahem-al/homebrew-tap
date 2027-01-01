# Homebrew tap for loadcap

[loadcap](https://github.com/Ibrahem-al/loadcap) is a local build queue for parallel coding agents. When Codex, Claude Code and
your own terminals build and test at once, each job waits until its CPU and RAM request fits. [Website](https://ibrahem-al.github.io/loadcap/)

```bash
brew install ibrahem-al/tap/loadcap
loadcap init
```

`loadcap init` asks before it sets up a login service and your agents. To only try it: `loadcap start`, then `loadcap doctor`, which
shows one job waiting for another.

Upgrade: `brew update && brew upgrade loadcap`, then `loadcap doctor`.
Before `brew uninstall loadcap`, run `loadcap agents uninstall --all` if you set up agents, then `loadcap uninstall` to remove the background service.
Something doesn't work? [Open an issue](https://github.com/Ibrahem-al/loadcap/issues/new/choose) in loadcap's repository.

To see the queue inside Orca or Herdr: [loadcap-panel](https://github.com/Ibrahem-al/loadcap-panel).

## How updates arrive

`.github/workflows/update.yml` looks at the latest loadcap release once a day. A release carries its own
filled-in `loadcap.rb`; when its version differs from the one here, the workflow installs and tests it on
macOS and Linux and commits it if that passes. No token from another repository is involved.

Run it by hand with `gh workflow run update.yml`. GitHub disables scheduled workflows in a public
repository after 60 days without activity; re-enable it from the Actions tab if that happens.
