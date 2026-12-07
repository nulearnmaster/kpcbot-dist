# kpcbot distribution

kpcbot is an MIT AND MPL-2.0 licensed AI coworker that reads every channel you give it, decides what matters, and acts on its own computer. Self-hosted, any model. Author: Joshua Paik.

Release v0.1.0: <https://github.com/nulearnmaster/kpcbot-dist/releases/tag/v0.1.0>

Requires [Node.js](https://nodejs.org) 24 or newer.

## Install

```sh
# npm
npm install -g kpcbot

# or Homebrew
brew tap nulearnmaster/kpcbot
brew install nulearnmaster/kpcbot/kpcbot

# or from the release tarball (v0.1.0), when the registry is not reachable
npm install -g https://github.com/nulearnmaster/kpcbot-dist/releases/download/v0.1.0/kpcbot-0.1.0.tgz
```

Then run `kpcbot init`. Full instructions: the `README.md` inside the package.

## Update

kpcbot never updates itself; you upgrade when you choose. With Homebrew, run `brew upgrade kpcbot`. Or install a newer tarball from this repo's releases (`npm install -g kpcbot-<version>.tgz`). After any upgrade, run `kpcbot service install` again, not only `kpcbot service restart`: the service file (the launchd plist on macOS, the systemd unit on Linux, Task Scheduler on Windows) records the exact install path of the version that registered it, so after `brew upgrade` it still runs the old version's files, and `brew cleanup` removes them. Re-running `kpcbot service install` rewrites the service file for the new version.

## Files

| File | What it is |
|---|---|
| `kpcbot-0.1.0.tgz` | The npm package tarball, attached to Release `v0.1.0` |
| `LICENSE`, `THIRD-PARTY-LICENSES.md` | The same notices as inside the package; the original author's MIT notice is kept inside those license files |
| `RELEASE-STEPS.md` | How to cut a release and attach the tarball |