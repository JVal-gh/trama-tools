**[Leer en español (EDITOR_GUIDE_ES.md)](EDITOR_GUIDE_ES.md)** · **[Back to README.md](README.md)**

# Quick Guide — Trama · Scenario Editor (`v0.4.6`)

If you just want to create a scenario, print the QR cards, and play, follow these **5 steps**.

---

## 1. Open the editor
- Run `TramaScenarioEditor_v0.4.6.exe` on Windows (launches maximized).
- Includes a UI language switcher (**ES / EN**) with flags to toggle between Spanish and English at any time.

## 2. Fill in the basics (**General** tab)
- Enter a short **ID** with no spaces (e.g., `midnight_mansion`).
- Enter the visible **Title** of the scenario.
- Under **Store (optional)**, you can set player count (excluding GM), duration in minutes, and an HTTPS cover URL (a single number or range such as `2-4` or `20-30`).
- Pick **Language (`lang`)** if needed (`es` or `en`). Leaving it blank omits the field.
- Write the **Intro** (the story premise shown to all players).
- Add 3–5 **global quick messages** to pace the game (manual or scheduled with **Send automatically in phase**).

## 3. Create **Roles** and **Clues & QR**
- **Roles:** add 4–6 characters with title, secret backstory, mission, and personal quick messages. Check **Hidden role (`hidden`)** for roles reserved for manual GM assignment during the game.
- **Clues & QR:**
  - Create 6–10 clues with body text and Radar increment (`alert_increment`, typically `5–25`).
  - Mark any **ephemeral** clue with `ttl_seconds` (e.g., `25` seconds).
  - Under **Timeline & phase**, optionally set `timeline`, `timeline_order`, `phase` (`1+`), a spoiler-free **`locked_title`**, and `locked_message`.
  - To chain clues, set **`requires_clues`**, **`requires_scope`** (`player` or `global`), and `requires_message`.
  - To restrict clues to certain roles, set **`allowed_roles`** and `denied_message`.
  - To show different text for a specific role on the same QR, add a **`role_override`**.
  - Make sure every clue has at least one **QR hash** (8-character short code).
  - Click **Test** to open the **timeline simulator** and verify phase locks, prerequisites, timers, and Radar without running a server.

## 4. Add **Endings** and **Validate**
- **Endings:** create at least 2 endings (group victory and culprit victory).
- Click **Validate** (or open **QR Map & Validation**) and fix any red **errors**.

## 5. Save, print QRs, and load on mobile
1. Click **Save** (`Ctrl+S`) to export your `.yaml` file.
2. Click **Export QR (PDF)** to generate a printable **3×4** A4 sheet (spoiler-free).
3. Optionally export the **GM Script (HTML / PDF)** with the full script, relationship graph, and `Role × Clue` matrix.
4. Copy the YAML to the GM's phone. In **Create Game (Game Master)**, tap **Import scenario**, select the file, and tap **Start game**.

---

## Keyboard shortcuts
| Shortcut | Action |
|---|---|
| `Ctrl+N` | New scenario |
| `Ctrl+O` | Open file (`.yaml`, `.yml`, or `.json`) |
| `Ctrl+S` | Save |
| `Ctrl+Shift+S` | Save as… |
