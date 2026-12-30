**[Leer en español (SERVER_GUIDE_ES.md)](SERVER_GUIDE_ES.md)** · **[Back to README.md](README.md)**

# Trama Server for Windows · Guide

Extract the entire ZIP archive and keep the `assets` folder next to `TramaServer.exe`. To open the interactive wizard, run the executable with no arguments: press Enter to launch the demo, enter the path to a YAML or JSON scenario, or drag a `trama_backup.json` file onto the console to resume it.

## Quick start

From PowerShell, inside the executable folder, start the demo with browser access enabled:

```powershell
.\TramaServer.exe --demo --web
```

1. Create a GM password with at least four characters. You will need it to restore the match.
2. Connect players to the same local network. If Windows prompts for firewall access, allow the **private network** for the game.
   - The mobile app discovers the room automatically via **UDP 41234** (manual IP and TCP port are also supported).
   - To play in a browser (Safari or Chrome), open the local-network HTTP address shown in the console. `127.0.0.1` only works on the host PC.
3. Run `players` to see participant numbers. Use `assign` to distribute roles automatically, or assign one manually with `role 1 detective`. Check `clues` and try code `1a2b3c4d` in the demo.
4. Run `help` to list all commands:
   - `message Five minutes remaining` — broadcast notice.
   - `private 1 Check the display case` — private message to one player.
   - `radar 50` — set the Suspicion Radar level (0–100).
   - `poll Where do we search? | Hall | Entrance`, `votes`, and `close`.
   - `endings` and `ending ID` to trigger a game ending.
5. Type `exit` or press `Ctrl+C` to save and stop the server.

## Language and Tab completion

When started without `--lang`, the wizard prompts `Idioma / Language [es/en] (es):`. You can also set it via command-line arguments:

```powershell
.\TramaServer.exe --demo --web --lang en
```

- The console accepts commands in both **English and Spanish** (`help`/`ayuda`, `status`/`estado`, `players`/`jugadores`, `assign`/`repartir`, `role`/`rol`, `sound`/`sonido`, `exit`/`salir`, etc.).
- With `--demo --lang en`, it automatically loads the English demo (`demo_robo_galeria_en.yaml`).
- Press **Tab** to autocomplete commands and IDs (player numbers, roles, sounds, phases, and endings). Use **↑/↓** to browse history.

## Web player settings

The gear icon in the web client lets players choose **System**, **Español**, or **English** before joining and during gameplay. The preference is saved in the browser per host and port. Players can test sound before joining and open the camera once inside the room. Keep `assets/web/l10n.js` next to `index.html`.

## Scenarios, phases, and backups

In *The Blue Diamond Heist* demo, distribute the four starting roles with `assign`. Confirm `phase 2` when seven minutes remain to vote. To view the log, the Inspector or Guard must scan the display case first. The GM can assign the hidden role during gameplay with `role N complice_oculto`.

Use `phase 2` to request a phase change. Review the target phase and type `yes` (or `sí`) to confirm, or press Enter to cancel.

Quick messages tied to a phase are sent automatically to each player who has held their role for at least 10 seconds. The backup tracks sent messages to prevent duplicates.

### Multiple rooms and restoring

```powershell
.\TramaServer.exe "C:\Games\Mystery.yaml" --port 8081 --data-dir "C:\Games\Room1" --web
.\TramaServer.exe --restore --data-dir "C:\Games\Room1" --port 8081
```

- The server saves state to `%LOCALAPPDATA%\Trama\servidor\trama_backup.json` or the directory specified with `--data-dir`.
- Starting a new match archives the previous backup into a `partida-…` subfolder.
- Each concurrent room requires its own data directory and port.
- Player numbers are local to each run: run `players` again after restoring.
- `--restore` recovers the saved web mode. Pass `--web` or `--no-web` to override it.
- Pass `--no-udp` to allow manual connections only. Run `--help` to view all startup flags.
