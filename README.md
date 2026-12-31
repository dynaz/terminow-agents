# TermiNow Agents

TermiNow Agents is the platform-neutral home for the TermiNow host agent distribution.

## Platforms

| Platform | Installer planned | Status |
| --- | --- | --- |
| [Linux](linux/) | `.deb` (Ubuntu first) | Release candidate testing |
| [Windows](windows/) | `.exe` and command-line installer | Release candidate testing |
| [macOS](macos/) | `.pkg` | Development |

Each platform uses a common task and session contract. Installation does not automatically authorize access to sessions or enable external delivery. Session pairing, access control, and notification settings are managed separately.

## Downloads

No production installers are published in this repository yet. Only use artifacts explicitly marked as a verified release, with their published integrity checks.

See the [release checklist](RELEASE-CHECKLIST.md) for release requirements.
