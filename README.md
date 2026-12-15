# loafoe/homebrew-tap

Homebrew formulae for loafoe's tools.

```sh
brew install loafoe/tap/fleetctl
```

The full name matters: Homebrew only loads formulae from taps you trust, and installing by full
name trusts that formula. For short names (`brew install fleetctl`), trust the whole tap once with
`brew trust loafoe/tap`. `brew upgrade` picks up new releases.

| Formula | What |
|---|---|
| [fleetctl](Formula/fleetctl.rb) | Command-line client for the fleetcom API ([source](https://github.com/loafoe/fleetctl)) |

`Formula/fleetctl.rb` is written by [loafoe/fleetctl](https://github.com/loafoe/fleetctl)'s
release workflow on every release; change the template there (`.github/scripts/render-formula.sh`),
not the formula here.
