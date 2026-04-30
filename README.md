# ContextSnip Releases

This repository hosts the **public installers and auto-update manifest** for the ContextSnip desktop app.

The app's source code lives in a separate, private repository — this repo holds only the signed binaries that end users download.

---

## Download

> **Latest version:** see the [Releases page](https://github.com/romanized/contextsnip-releases/releases/latest).

| Platform | Installer |
| --- | --- |
| Windows (NSIS) | `ContextSnip_<version>_x64-setup.exe` |
| Windows (MSI) | `ContextSnip_<version>_x64_en-US.msi` |
| macOS | _coming soon_ |

For most users the easiest path is to install the app once, then let the in-app updater handle everything from there.

You can also download from [contextsnip.com](https://contextsnip.com).

## Auto-updates

ContextSnip ships with a built-in auto-updater. Once installed, the app periodically checks this repo for new releases and prompts you when one is available — you don't need to come back here.

The updater fetches its manifest from:

```
https://github.com/romanized/contextsnip-releases/releases/latest/download/latest.json
```

If you run ContextSnip in a network that restricts outbound traffic (corporate proxy, firewall, etc.) you may need to allow `github.com` and `objects.githubusercontent.com` for updates to work.

## Verifying signatures

Every installer is published alongside a `.sig` file produced with the Tauri updater signing key. The auto-updater verifies these automatically before applying an update — manual verification isn't required for normal use, but the signatures are there for anyone who wants them.

## What's NOT here

- Source code
- Issue tracker
- Documentation

For the product itself, head to **[contextsnip.com](https://contextsnip.com)**. For support, email **info@contextsnip.com**.

## Releases policy

- Versions follow [Semantic Versioning](https://semver.org/) (`vMAJOR.MINOR.PATCH`).
- Older versions are kept for archival reasons — always install the [latest](https://github.com/romanized/contextsnip-releases/releases/latest) unless you have a specific reason not to.
- Draft releases are work-in-progress builds and should be ignored.

Enjoy :)
