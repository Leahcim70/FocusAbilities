# FocusAbilities

Add-on für The Elder Scrolls Online: zeigt als Bogen um den Charakter, welche Fertigkeit wann dran ist. Veröffentlicht auf ESOUI und als GitHub-Release.

## Aufbau

- `FocusAbilities.addon` – Manifest
- `FocusAbilities.lua` – gesamte Logik: rechnen (`ComputeAll`), anordnen (`Layout`), zeichnen (`RenderAll`)
- `Settings.lua` – Einstellungen über LibAddonMenu-2.0
- `lang/en.lua` – Grundtexte; `lang/de.lua` überschreibt sie. Jeder neue Text kommt in beide Dateien.
- `textures/` – eigene weiße DDS-Formen, die im Code eingefärbt werden
- `.github/workflows/release.yml` – baut aus einem Tag das Release-Zip

Kommentare im Code sind deutsch, `README.md` und Commit-Nachrichten englisch.

## Arbeitsweise

- Lokal gibt es kein Lua und keine Tests. Der Nutzer prüft im Spiel mit `/reloadui`. Ungetestete Änderungen immer als ungetestet melden.
- Release: Tag wie `1.2.3` auf `main` pushen. Der Workflow schreibt die Version in Manifest und Code; `## Version`, `## AddOnVersion` und `FA.version` deshalb nicht von Hand ändern.
- Das Zip enthält nur `FocusAbilities.addon`, `*.lua`, `lang/` und `textures/`. Neue Ordner oder Dateitypen im Workflow ergänzen. `CLAUDE.md`, `README.md` und `.git*` gehören nicht hinein.

## ESOUI-Regeln

Quelle: <https://www.esoui.com/forums/showthread.php?t=10790> (Stand 17.12.2026), dazu die Upload-Regeln (`t=11`) und die Verbotsliste (`t=9865`). Bei Unsicherheit dort nachlesen, die Regeln ändern sich.

### Pflicht

- **KI-Hinweis:** Muss am Anfang der ESOUI-Beschreibung stehen und oben im `README.md` erhalten bleiben. Wortlaut vom Nutzer vorgegeben: Er ist professioneller Entwickler und verwendet KI (Claude Code) nur als Werkzeug.
- **Quellen nennen:** Wird Code, ein Konzept oder eine Grafik aus einem anderen Add-on oder einer anderen Quelle übernommen (auch über KI-Recherche), Lizenz prüfen und die Quelle in Beschreibung und `README.md` nennen. Bisher ist nichts übernommen.
- **Abhängigkeiten:** Pflicht-Abhängigkeiten oben in der Beschreibung nennen. Im Manifest `## DependsOn: Name>=Version`, mehrere nur durch Leerzeichen getrennt. Die Version ist die `## AddOnVersion` aus dem Manifest der Bibliothek (LibAddonMenu-2.0 derzeit 43). Bibliotheken nie mit ins Zip packen, kein LibStub.
- **`## APIVersion`:** höchstens zwei Werte, sonst gilt das Add-on als veraltet. Aktueller Wert im Spiel: `/script d(GetAPIVersion())`.
- **Zip:** nur `.lua`, `.xml` und `.dds`, dazu das Manifest. Keine versteckten Dateien (`.git`, `desktop.ini`), keine Archive im Archiv, keine ausführbaren Dateien. Höchstens drei Unterordner tief.
- **Kein Chat-Text beim Laden.** Prüfausgaben nur auf Befehl (`/fa debug`).
- **Verboten:** für den Spieler handeln (Fertigkeiten auslösen, bewegen, Interaktionen automatisieren), Chat-Nachrichten selbst senden, Positionen fremder Spieler oder NPCs auslesen, Dateien außerhalb von `live/AddOns` laden, Ladebildschirm, Charakterauswahl oder Kronen-Shop verändern. FocusAbilities zeigt nur an.

### Guter Stil

- **Globale Namen:** nur die eine Tabelle `FocusAbilities`. Alles andere `local`. Jede Datei holt sie sich oben als lokale Variable (`local FA = FocusAbilities`) und benutzt danach nur diese.
- **Keine überflüssigen Absicherungen:** kein `or 0` hinter dokumentierten API-Funktionen, die immer eine Zahl liefern, und keine Existenzprüfung auf dokumentierte Spiel-Globale (`if ACTION_BAR_FRAGMENT and ...`). Der Prüfer wertet beides als Zeichen für ungeprüften KI-Code.
- **Ereignisse:** mit `AddFilterForEvent` filtern, statt dieselbe Bedingung in Lua zu prüfen.
- **SavedVariables:** Ändert sich die Version oder der Namensraum in `ZO_SavedVars`, verlieren alle Nutzer ihre Einstellungen. Umstellungen deshalb über `sv.styleVersion` im Code lösen, wie in `OnAddOnLoaded`.
- **Texturen:** DDS mit DXT5 oder DXT3 komprimieren.
- **Beschreibung:** Änderungen gehören auf ESOUI in den Changelog-Reiter, neueste zuerst, nicht in die Beschreibung.

## Stand der ESOUI-Prüfung vom 19.12.2026

| Hinweis | Stand |
| --- | --- |
| Screenshot aus dem Spiel fehlt | offen, lädt der Nutzer auf ESOUI hoch |
| KI-Hinweis am Anfang der Beschreibung | steht oben im `README.md`; auf ESOUI trägt der Nutzer ihn selbst ein |
| `or 0` hinter API-Funktionen | behoben in 1.0.2; nicht wieder einführen |
| Existenzprüfung auf `ACTION_BAR_FRAGMENT` | behoben in 1.0.2 |
| LibAddonMenu-2.0 `>=38` | behoben, jetzt `>=43` |
| Einstellungen gelten für alle Server (`NewAccountWide` ohne `GetWorldName()`) | vom Nutzer so entschieden: Einstellungen gelten global für alle Server. |
| Texturen unkomprimiert (RGBA) | offen: alle fünf Dateien in `textures/` nach DXT5 wandeln und die weichen Ränder im Spiel prüfen |
| Lokale Variable für `FocusAbilities` in `lang/en.lua` und `lang/de.lua` | offen, Kleinigkeit |
| Manifest als `.addon` statt `.txt` | nur ein Hinweis, `.addon` bleibt |
