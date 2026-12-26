# ronkitay/homebrew-tap

Personal Homebrew tap for CLI tools by [@ronkitay](https://github.com/ronkitay).

## Usage

Install directly:

```bash
brew install ronkitay/tap/<package>
```

Or tap once and install:

```bash
brew tap ronkitay/tap
brew install <package>
```

Upgrade installed packages:

```bash
brew upgrade <package>
```

Or add to a `Brewfile`:

```ruby
tap "ronkitay/tap"
cask "griffin"
```

## Available Packages

- **[griffin](https://github.com/ronkitay/griffin)** — Git Repository Indexer for Fuzzy Finding and Inspection (`brew install ronkitay/tap/griffin`)
