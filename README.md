# Scoop bucket for Rookparcel

[![Tests](https://github.com/Balls0fSteel/scoop-rookparcel/actions/workflows/ci.yml/badge.svg)](https://github.com/Balls0fSteel/scoop-rookparcel/actions/workflows/ci.yml) [![Excavator](https://github.com/Balls0fSteel/scoop-rookparcel/actions/workflows/excavator.yml/badge.svg)](https://github.com/Balls0fSteel/scoop-rookparcel/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) manifest for [Rookparcel](https://github.com/Balls0fSteel/Rookparcel),
a lightweight BitTorrent client in the spirit of µTorrent 2.2.1.

```pwsh
scoop bucket add rookparcel https://github.com/Balls0fSteel/scoop-rookparcel
scoop install rookparcel/rookparcel
```

- Installs the portable zip from the project's GitHub releases: `rookparcel.exe` gets a Start
  menu shortcut, `rookparcel-nox` goes on `PATH`.
- Settings and torrents stay in `%APPDATA%\Rookparcel`, as with the setup and the zip, so
  `scoop update rookparcel` and `scoop uninstall rookparcel` leave them alone.
- New releases are picked up every four hours by the Excavator workflow.

Rookparcel is source-available under the
[PolyForm Noncommercial License 1.0.0](https://github.com/Balls0fSteel/Rookparcel/blob/main/LICENSE.md):
free for noncommercial use only. The files of this bucket itself are under the Unlicense
([LICENSE](LICENSE)).

Problems with Rookparcel itself go to its
[issue tracker](https://github.com/Balls0fSteel/Rookparcel/issues); problems with the
manifest can go here.
