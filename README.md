**[Leer en español (README_ES.md)](README_ES.md)**

# Trama Tools

Official external tools and downloads for **Trama · Live scenario creator**.

This public repository hosts the documentation and **GitHub Releases** for Trama's desktop utilities without exposing the private mobile app source code.

## Tools included

### 1. Trama Scenario Editor (Windows)
Visual editor to create, edit, and validate mystery and escape-room scenarios in `.yaml` format, featuring:
- Interactive form for scenario metadata, roles, clues, QR hashes, phases, and endings.
- Built-in **timeline simulator** and phone preview.
- Export ready for Trama mobile app and `TramaServer.exe`.
- Includes ES/EN UI language switcher with flags.

Read the **[Scenario Editor guide (English)](EDITOR_GUIDE_EN.md)**.

### 2. Trama Server (Windows CLI)
Standalone console server sharing the same `GmServerCore` engine as the mobile app, allowing you to host a local LAN match directly from a Windows PC.

```bash
TramaServer.exe --demo --web
```

Read the **[Trama Server guide (English)](SERVER_GUIDE_EN.md)**.

## Downloads

Download the latest signed/packaged builds from the **[Releases page](https://github.com/JVal-gh/trama-tools/releases)**.

## License & notice

All tools are distributed as official companions for **Trama · Live scenario creator** by Jonathan Valcárcel.
