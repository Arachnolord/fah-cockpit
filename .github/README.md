# FAH-Cockpit – deine Projekte und Claude in einer Mac-App

Alle Projekte auf einen Blick: Stand, offene To-dos, Git-Zustand. Ein Klick auf „Erledigen“, und Claude arbeitet das
To-do im Hintergrund ab – auch mehrere Aufträge gleichzeitig. Was nach außen geht (push, ssh, Deploy, Uploads, Löschen),
wartet als Karte auf dein Ja. Alles läuft lokal auf deinem Mac.

## ⬇️ Download

**[FAH-Cockpit herunterladen (ZIP, ca. 45 MB)](https://github.com/Arachnolord/fah-cockpit/releases/latest/download/fah-cockpit_release.zip)**

Alle Versionen: [Releases](https://github.com/Arachnolord/fah-cockpit/releases) · für Macs mit Apple-Chip (M1 und neuer), ab macOS 14

## So sieht es aus

**Übersicht** – oben deine Favoriten (Stern ☆ an jeder Zeile, auch in der Seitenleiste), darunter alle übrigen Projekte
mit Stand, Version, letzter Änderung, Git-Zustand und offener Arbeit:

<img src="../docs/screenshots/uebersicht.png" alt="Übersicht aller Projekte" width="760">

**Projektseite** – Stand, To-dos nach Art, Git und letzte Commits; unten der Auftrag an Claude, hier mit eingefügtem Bild:

<img src="../docs/screenshots/projekt-bild-einfuegen.png" alt="Projektseite mit Auftrag und eingefügtem Bild" width="760">

**Mehrere To-dos in einem Auftrag** – „Mehrere wählen“, To-dos antippen, dann „Als ein Auftrag erledigen“: Claude
arbeitet sie der Reihe nach in einem Gespräch ab und pusht am Ende einmal gesammelt. Auch deine eigenen Schritte sind
wählbar, wenn ihre Anleitung einen Satz „Erledige …“ für Claude hat:

<img src="../docs/screenshots/todos-mehrere-waehlen.png" alt="Mehrere To-dos auswählen" width="760">

**Auftrag in Worten** – Claudes Sätze als Kapitel, die Schritte verständlich statt roher Befehle, rechts der Überblick
(Fortschritt der To-dos, geänderte Dateien, Commits, Tests); „Pausieren“ hält vor dem nächsten Schritt an, **Esc**
unterbricht sofort wie in Claude Code – danach einfach weiterschreiben, das Gespräch bleibt:

<img src="../docs/screenshots/auftrag-mehrere-todos.png" alt="Auftrag mit Kapiteln, Schritten in Worten und Überblick" width="760">

**Fehler in Worten**: Jeder Schritt, der nicht geklappt hat, sagt, was passiert ist und ob dabei etwas verändert wurde.
Grau heißt nicht ausgeführt oder nur nachgesehen, rot heißt ging schief, dazu „✓ danach Tests grün“, wenn es später geklappt hat:

<img src="../docs/screenshots/fehler-in-worten.png" alt="Schritte mit Kurzinfo zum Fehler: behoben und harmlos" width="760">

**Auftrag mit Bild** – Claude arbeitet im Hintergrund, du kannst jederzeit nachschreiben:

<img src="../docs/screenshots/auftrag-mit-bild.png" alt="Laufender Auftrag mit Verlauf" width="760">

**Nachricht ändern oder löschen** – solange Claude deine Nachricht noch nicht gelesen hat, lässt sie sich ändern oder zurückziehen:

<img src="../docs/screenshots/nachricht-aendern.png" alt="Abgeschickte Nachricht ändern, bevor Claude sie liest" width="760">

**Bilder, GIFs und Clips im Schritt** – was Claude ansieht oder rendert, steht direkt im Verlauf, ohne Aufklappen:

<img src="../docs/screenshots/auftrag-bild-im-schritt.png" alt="Bild direkt im Schritt des Auftrags" width="760">

**Freigabe** – Schritte nach außen warten auf dein Ja:

<img src="../docs/screenshots/freigabe.png" alt="Freigabe-Karte für einen git push" width="760">

| Aufträge – unter jedem laufenden Auftrag, woran Claude gerade arbeitet und welcher Schritt läuft; jedes Projekt mit eigener Farbe, mehrere gleichzeitig, der Rest in der Schlange (am Griff sortieren, vorziehen oder abbrechen), „Alle pausieren“ | Offene To-dos – Favoriten zuerst, Filter, Prüfstand und „Prüfen“, unter deinen Schritten „So geht's“ mit Befehl zum Kopieren |
|---|---|
| <img src="../docs/screenshots/auftraege.png" alt="Aufträge" width="380"> | <img src="../docs/screenshots/todos.png" alt="Offene To-dos" width="380"> |
| **Notizen** | **Wissensnetz** |
| <img src="../docs/screenshots/notizen.png" alt="Notizen" width="380"> | <img src="../docs/screenshots/wissensnetz.png" alt="Wissensnetz" width="380"> |

**Themes** – 18 Farbschemata nach Terminal-Vorbild (Profile der macOS-Terminal-App, Solarized, Dracula, Nord, Gruvbox,
Tokyo Night …) oder „Wie macOS“; die Titelleiste färbt sich mit:

<img src="../docs/screenshots/themen.png" alt="Dieselben Seiten in Basic, Solarized Dunkel, Dracula und Homebrew" width="760">

**Einstellungen** – Modell, Aufwand, wie viele Aufträge gleichzeitig laufen (empfohlen 2), „To-dos automatisch prüfen“,
„Claude Code auf diesem Mac“ (Version, Aktualisieren, Installieren, Anmelden/Abmelden ohne Terminal), „Woher kommt was“,
Nutzungslimit und Aussehen:

<img src="../docs/screenshots/einstellungen.png" alt="Einstellungen" width="760">

**Anmelden ohne Terminal** – wie `/login`: Die Anmeldeseite geht im Browser auf und meldet sich von selbst zurück; zeigt sie
einen Code, kommt er ins Feld:

<img src="../docs/screenshots/claude-anmelden.png" alt="Neu anmelden im Cockpit" width="760">

## Erster Start

1. ZIP entpacken und **FAH-Cockpit.app** in „Programme“ ziehen.
2. Starten. Die App ist nicht von Apple notarisiert: Meldet macOS, dass sie sich nicht öffnen lässt, unter
   Systemeinstellungen → Datenschutz & Sicherheit ganz unten „Trotzdem öffnen“ wählen.
3. Der **Einrichtungs-Assistent** führt durch den Rest: Claude Code installieren und anmelden, git, Projektordner,
   Vault, Mitteilungen und „Beim Anmelden starten“.

## So benutzt du es

- **Projekte** sind Ordner unter `~/claude` (je ein Git-Repo). „+ Neues Projekt“ legt Ordner, Git und Stand-Datei an –
  auf Wunsch baut Claude es gleich nach deiner Beschreibung.
- **Stand und To-dos** stehen je Projekt in einer Markdown-Datei im Vault (`~/claude/Arbeit/maschine/projekte/<Ordner>.md`)
  mit den Abschnitten `## Stand`, `## Offen` (`- [ ] …`) und `## Erledigt`. Claude pflegt sie nach jedem Auftrag, du
  kannst sie im Cockpit selbst bearbeiten. Ein Kennzeichen vorn am To-do sortiert es: `(Betreiber)` für deine eigenen
  Schritte, `(Praxistest)` für Prüfungen am echten Gerät, `(optional)`.
- **Angefangener Text bleibt:** Ein halb geschriebener Auftrag steht nach einem Wechsel im Cockpit wieder da – je Projekt, auch nach
  einem Neustart der App.
- **Favoriten:** Der Stern ☆ an einem Projekt heftet es oben in der Übersicht, in den To-dos und in der Seitenleiste an.
- **Stimmen die To-dos?** „Stand abgleichen“ an einem Projekt (oder oben in der Übersicht für alle veralteten zusammen) startet einen
  Auftrag: Claude gleicht jedes offene To-do mit seinem Gedächtnis, der Projekt-Doku, dem Code und Git ab, hakt Erledigtes
  mit Beleg ab, macht Halbfertiges zu deinem Schritt und streicht Überholtes – ohne Rückfrage. Danach zeigt das Projekt
  „✓ To-dos abgeglichen“ – bis neue Commits kommen („seitdem 2 Commits“); solche Projekte prüft das Cockpit von selbst nach, eins nach
  dem anderen, wenn nichts anderes ansteht und dort gerade niemand arbeitet – die Pille sagt, wann („automatisch gegen 14:40“,
  „in Arbeit – automatisch frühestens 15:06“). Abschaltbar in den Einstellungen.
- **Aufträge:** „Erledigen“ an einem To-do, „Mehrere wählen“ für mehrere To-dos in einem Auftrag oder eine eigene
  Anweisung auf der Projektseite. Ein wartender Auftrag lässt sich mit „Abbrechen“ aus der Schlange nehmen: Seine To-dos
  bleiben offen, eine eigene Anweisung kommt als To-do in die Stand-Datei. Bilder und jede andere Datei
  (ZIP, PDF …) kommen mit ⌘V, durch Hineinziehen (auch aus der Vorschau oder aus Fotos) oder über „Anhängen …“ dazu –
  Bilder sieht Claude direkt, von Dateien bekommt er den Pfad. Während Claude arbeitet, kannst du
  nachschreiben. Bis zu acht Aufträge laufen gleichzeitig (Standard zwei). Ein neues To-do für ein Projekt, in dem schon
  ein Auftrag läuft oder wartet, kommt zu diesem dazu – ein Projekt, ein Lauf, nichts doppelt.
- **Menüleiste:** Das Symbol zeigt, wenn ein Auftrag auf dich wartet, und das Nutzungslimit; dazu gibt es echte
  Mitteilungen.
- **Notizen und Wissensnetz:** Ideen und Notizen im Vault direkt bearbeiten (speichert von selbst), Dateien per
  Hineinziehen als Notizen importieren (Titel = Dateiname); das Wissensnetz zeigt Projekte, Notizen und Doku als Graph.
- **Sichern (optional):** Stand und Claudes Notizen je Projekt in einen Ordner (iCloud, NAS) oder auf einen eigenen
  Git-Server wie [FAH-Git](https://github.com/Arachnolord/fah-git).

## Voraussetzungen

- Mac mit Apple-Chip, macOS 14 oder neuer
- [Claude Code](https://claude.com/claude-code) mit Claude-Abo – oder ein API-Schlüssel
- git (Xcode-Befehlszeilenwerkzeuge)

## Gut zu wissen

- Das Cockpit lauscht nur auf diesem Mac (127.0.0.1:8130) und antwortet nur mit dem Schlüssel, den die App bei jedem
  Start des Dienstes neu würfelt; nach außen spricht nur Claude Code mit deinem Konto.
- Jeder Auftrag ist ein eigenes Claude im Hintergrund. Mehrere gleichzeitig sind schneller fertig, verbrauchen das
  Nutzungslimit aber auch schneller. Eine Speicherbremse startet einen weiteren Auftrag nur, wenn der Mac genug freien
  Speicher hat, nicht gerade aus dem Swap zurückholt und nicht ausgelastet ist.
- Protokoll: `~/Library/Logs/fah-cockpit.log`.

## Fremdbestandteile

- [Node.js](https://nodejs.org) (offizielles Paket, MIT-Lizenz) liegt der App bei: `Contents/Resources/node/LICENSE`.

(c) 2026 Fabian Hammer – Alle Rechte vorbehalten.
