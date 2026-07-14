# Homebrew Lumen

Official Homebrew tap for [Lumen](https://github.com/Skyline-23/Lumen).

After the first signed Lumen release is published, install it on Apple Silicon
Macs running macOS 15 or newer:

```bash
brew tap Skyline-23/lumen
brew install --cask Skyline-23/lumen/lumen
```

The fully qualified cask name is intentional. Homebrew's default cask
repository contains an unrelated application that also uses the `lumen` token.

`Casks/lumen.rb` is updated automatically by the Lumen release workflow from
the notarized GitHub Release DMG and its SHA-256 checksum.
