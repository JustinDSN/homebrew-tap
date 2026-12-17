# homebrew-tap

Casks carried here until upstream catches up.

- `voxtype`: [peteonrails/homebrew-voxtype#11](https://github.com/peteonrails/homebrew-voxtype/pull/11) unchanged (1.3.2, installs `Voxtype.app`).
  Upstream's tap is still on 0.7.5. Once #11 merges, switch back to `peteonrails/voxtype/voxtype`.
  Bump per release: `version` + `sha256` from the release's `SHA256SUMS-macos.txt`.

```sh
brew tap justindsn/tap
brew install --cask justindsn/tap/voxtype
```
