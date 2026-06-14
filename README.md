# cleared

**Catch App Store rejection reasons in your CI — on every push.** `cleared` runs the same deterministic checks as [Cleared](https://cleared.sakaax.com) (the macOS app), as a command-line tool you drop into any pipeline.

- ✅ **Build-only checks — free.** Empty/placeholder usage strings, missing privacy manifest, export compliance, ATT/tracking — powered by the open-source [Preflight](https://github.com/Sakaax/preflight).
- 🔒 **App Store Connect cross-checks — license-gated.** The real moat: your build's declared data vs your actual App Privacy labels, support/privacy URLs, screenshots, age rating, demo account, version coherence. Needs a [Cleared](https://cleared.sakaax.com) license.
- 🛡️ **100% local.** Everything runs on *your* runner. Your build and your App Store Connect key never leave your CI — nothing is sent to any Cleared server. ASC access is **GET-only** (read, never write).

## Install

```sh
brew install sakaax/tap/cleared-cli
```

Or grab the binary from [Releases](https://github.com/Sakaax/cleared-cli/releases) (macOS, Apple Silicon):

```sh
curl -fsSL https://github.com/Sakaax/cleared-cli/releases/latest/download/cleared-macos-arm64.tar.gz | tar xz
./cleared --version
```

## Usage

```sh
# Build-only checks (free, no license needed)
cleared check --build path/to/MyApp.xcarchive

# Full check incl. App Store Connect cross-checks (needs a license + an ASC API key)
cleared check \
  --build path/to/MyApp.xcarchive \
  --bundle-id com.example.app \
  --license "$CLEARED_LICENSE" \
  --asc-key-id "$ASC_KEY_ID" \
  --asc-issuer-id "$ASC_ISSUER_ID" \
  --asc-p8 "$ASC_P8"

# Machine-readable
cleared check --build MyApp.xcarchive --json
```

Credentials can also be passed via environment variables: `CLEARED_LICENSE`, `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_P8` (a path to the `.p8` **or** its raw contents).

### Advisory by default, blocking when you want it

`cleared check` is **advisory** — it always exits `0` so it never breaks your build on its own. To make it gate a build, use `--strict` with a **baseline** (a ratchet): existing issues are recorded once and never block; only *new* regressions (error/warning) fail the build.

```sh
cleared baseline --build MyApp.xcarchive          # record the accepted state → .cleared/baseline.json
cleared check    --build MyApp.xcarchive --strict # exits 1 only on NEW error/warning findings
```

### Set it up in a repo

```sh
cleared init
```

Scaffolds `.github/workflows/cleared.yml`, an empty `.cleared/baseline.json`, and prints the CI secrets to create.

## GitHub Actions

```yaml
name: Cleared
on: [push]
jobs:
  cleared:
    runs-on: macos-15
    steps:
      - uses: actions/checkout@v4
      - run: brew install sakaax/tap/cleared-cli
      # build your app first (xcodebuild archive ...), then:
      - run: |
          cleared check \
            --build build/MyApp.xcarchive \
            --bundle-id com.example.app \
            --strict
        env:
          CLEARED_LICENSE: ${{ secrets.CLEARED_LICENSE }}
          ASC_KEY_ID:      ${{ secrets.ASC_KEY_ID }}
          ASC_ISSUER_ID:   ${{ secrets.ASC_ISSUER_ID }}
          ASC_P8:          ${{ secrets.ASC_P8 }}
```

> Tip: use a **dedicated, minimal read-only** App Store Connect API key for CI, stored as an encrypted secret.

## What it reads

`cleared` parses the **build artifact** (`.ipa` / `.xcarchive`) — a standard app bundle — not your `.xcodeproj`. It works regardless of the Xcode version that produced the build. Your CI builds the app (as it already does); `cleared` checks the result.

## Relationship to Cleared & Preflight

- **[Cleared](https://cleared.sakaax.com)** — the macOS app: the full local experience (analysis, AI explanations, on-device AI, license).
- **[Preflight](https://github.com/Sakaax/preflight)** — the open-source (MIT) build-only engine `cleared` builds on.
- **`cleared` (this CLI)** — brings both into CI: free build-only checks + license-gated App Store Connect cross-checks.

## License

The `cleared` binary is proprietary (free to use; App Store Connect cross-checks require a Cleared license). The build-only engine it uses, [Preflight](https://github.com/Sakaax/preflight), is open source under MIT.
