# Claude Code Pilot — Binary Releases

This repository hosts the signed binary releases (`.app.tar.gz`, `.dmg`,
`.sig`, `latest.json`) for [Claude Code Pilot][cc-pilot], a macOS session
manager for Claude Code.

It contains **no source code** — releases are built and published from a
private upstream repo via GitHub Actions.

## Why split?

The in-app auto-updater needs anonymous HTTP access to `latest.json` and the
update tarball. Keeping the source private but publishing release artifacts
here lets the updater work without shipping a GitHub token inside the app.

## Verifying a release

Every artifact is [minisign][minisign]-signed. The Tauri updater verifies the
signature before applying any update, using the public key embedded in the
app. If you want to verify by hand:

```sh
# Public key (also embedded in the app):
echo "RWQa8XODo4UaC9wnUrw57mAXK83ZGW6pR7WtHGTm88HvCtfoVfBlRWcO" > cc-pilot.pub
minisign -Vm Claude.Code.Pilot_*.app.tar.gz -p cc-pilot.pub
```

Installing

Grab the latest .dmg from Releases and drag the app into
/Applications. macOS will require a manual first-launch approval (right-click
→ Open) until Apple Developer ID notarization is wired up upstream.
