# homebrew-tap

Homebrew formulae for [mrkayhyun](https://github.com/mrkayhyun)'s projects.

## Usage

```bash
brew install mrkayhyun/tap/gito
```

Or tap explicitly first:

```bash
brew tap mrkayhyun/tap
brew install gito
```

## Formulae

| Formula | Description | Source |
| ------- | ----------- | ------ |
| `gito` | A fast, subcommand-based Git TUI for people who live in the terminal | [mrkayhyun/gito](https://github.com/mrkayhyun/gito) |

## Maintenance

Formulae in `Formula/` are **generated** — do not edit them by hand.

[GoReleaser](https://goreleaser.com) writes them from the source repository's
`.goreleaser.yaml` during a tagged release, pushing here with a PAT exposed to
the release workflow as `HOMEBREW_TAP_GITHUB_TOKEN`. To change a formula, change
the `brews:` block in the source repo and cut a new release.
