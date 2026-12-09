# PlayShip Releases

A fast, native desktop client for Google Play Console.

**Website:** https://playship.kardlab.site  
**Built by:** [LanS Studio](https://kardlab.site) · Updates on X: [@Lans_tt](https://x.com/Lans_tt)

> This public repository is used strictly for Public Beta binary distribution (`Releases`), checksum verification (`SHA256SUMS.txt`), and community feedback (`Issues` / `Discussions`).

---

## Download Public Beta

Download the latest installers for macOS (Apple Silicon & Intel) and Windows (x64) from the [Releases](https://github.com/Lans/playship-releases/releases) page or via https://playship.kardlab.site.

### Verify Checksums

Every release includes `SHA256SUMS.txt`. Verify your download before opening:

```bash
# macOS
shasum -a 256 PlayShip-macos-arm64.dmg

# Windows (Command Prompt / PowerShell)
certutil -hashfile PlayShip-windows-x64-setup.exe SHA256
```

### Public Beta OS Gatekeeper / SmartScreen Notice

While Apple notarization and Windows EV code signing are finalized for Public Beta builds:

- **macOS**: After dragging `PlayShip.app` into `/Applications`, run once in Terminal:
  ```bash
  xattr -cr /Applications/PlayShip.app
  ```
- **Windows**: If Windows Defender SmartScreen displays a prompt, click **More info** then **Run anyway**.

---

## Feedback & Bug Reports

- **Report a bug:** [Open a Bug Report](https://github.com/Lans/playship-releases/issues/new?template=bug_report.yml)
- **Request a feature:** [Open a Feature Request](https://github.com/Lans/playship-releases/issues/new?template=feature_request.yml)
- **General discussion:** [Discussions](https://github.com/Lans/playship-releases/discussions)
