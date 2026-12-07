# homebrew-msoa

Homebrew tap for [MSoA](https://github.com/ciao22king/MSoA) — run apps and installers built for a newer macOS on the macOS you already have.

## Install

```sh
brew install ciao22king/msoa/msoa
```

That tracks the latest tagged release (currently v0.1.1, macOS 10.13 or later).

To follow `main` instead:

```sh
brew install --HEAD ciao22king/msoa/msoa
```

## Upgrade

```sh
brew upgrade msoa              # next tagged release
brew reinstall --HEAD msoa     # latest main, if you installed with --HEAD
```

## Uninstall

```sh
brew uninstall msoa
brew untap ciao22king/msoa
```

MSoA changes nothing on your system until you run it, and every change it makes is reversible from `msoa revert`.
