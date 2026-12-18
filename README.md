# DevNotify Homebrew tap

Install the DevNotify CLI with Homebrew on macOS (Apple Silicon or Intel) and Linux x86_64.
Linux ARM is not supported because no Linux ARM release archive is available yet.

## Install

```sh
brew tap OumarouSandaSouley/tap
brew install devnotify
```

Or install directly:

```sh
brew install OumarouSandaSouley/tap/devnotify
```

Check the installed version:

```sh
devnotify --version
```

On Linux x86_64, Homebrew installs the `alsa-lib` dependency automatically.

## Upgrade and uninstall

```sh
brew update
brew upgrade devnotify
brew uninstall devnotify
```

## Maintainers

For each release, update `Formula/devnotify.rb` with the new version, GitHub
release archive URLs, and SHA-256 checksums. Validate and test on supported
native macOS and Linux systems before publishing:

```sh
brew audit --strict --new Formula/devnotify.rb
brew install --formula Formula/devnotify.rb
brew test devnotify
```
