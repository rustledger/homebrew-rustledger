# rustledger Homebrew tap (deprecated)

> [!WARNING]
> **This tap is no longer maintained and will be archived.** Its formula stopped
> at rustledger 0.8.8. rustledger is in
> [homebrew-core](https://formulae.brew.sh/formula/rustledger), which is
> updated automatically on every release.

## Install

```bash
brew install rustledger
```

That installs from homebrew-core: a bottle on Apple Silicon macOS and on Linux
(x86_64 and arm64), a source build on Intel macOS. No tap is
needed.

## If you installed from this tap

The tap now holds only a [`tap_migrations.json`](tap_migrations.json) that
points `rustledger` at homebrew-core. Homebrew acts on it during
`brew update`: an existing install from this tap is moved to homebrew-core,
and the next upgrade brings it to the current release:

```bash
brew update
brew upgrade rustledger
rledger --version   # should print the current release, not 0.8.8
```

Then remove the tap:

```bash
brew untap rustledger/rustledger
```

If `rledger --version` still prints 0.8.8, reinstall from homebrew-core by
hand:

```bash
brew uninstall rustledger
brew untap rustledger/rustledger
brew install rustledger
```

## Links

- [rustledger](https://github.com/rustledger/rustledger)
- [Installation guide](https://rustledger.github.io/getting-started/installation.html)
- [homebrew-core formula](https://github.com/Homebrew/homebrew-core/blob/main/Formula/r/rustledger.rb)
