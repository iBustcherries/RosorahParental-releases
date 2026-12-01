# Rosorah Parental Controls releases

Installers for **Rosorah Parental Controls**: screen time, bedtime, and app and website rules
for a family's Linux and Windows PCs.

Download the latest version from the **[Releases](../../releases)** page:

| System | File | Install |
|---|---|---|
| Fedora | `rosorah-parental-controls-<version>.fc45.noarch.rpm` | `sudo dnf install ./<file>.rpm` |
| Windows 10/11 | `Rosora-Setup-<version>.exe` | Run it as an administrator (Windows may warn because it's unsigned) |

Installed PCs check this page every six hours and update themselves. Each release has a
`release.json` that lists every installer's SHA-256, signed with the release key
(`release.json.sig`, Ed25519). A PC installs only a release that is newer than its own copy and
whose installer matches that signed list.

These are development previews.
