# Eile mit Weile – andersrum

Ein Brettspiel für Begegnungen nach dem Muster von «Eile mit Weile», aber ohne Start und Ziel: Gespielt wird mit zwei Würfeln (einen davon wählen), über vier Treppen geht es in die Begegnungszone in der Mitte. Wer auf einer anderen Figur landet, macht ihr ein Kompliment, und beide bekommen einen Punkt. Sonst gilt das Symbol des Feldes: Wahrheit (?), Pflicht (!), Wahl (★) oder Wechsel (⇄).

Das gedruckte Brett bleibt neutral. Die Inhalte kommen aus austauschbaren Kartensets.

## Aufbau

- `index.html`: die ganze App (Würfel, Kategorien, Karten, Regeln), ohne externe Abhängigkeiten
- `sets/index.json`: Liste der verfügbaren Sets
- `sets/<id>.json`: ein Kartenset

## Neues Set anlegen

1. `sets/crew-weihnacht.json` kopieren und umbenennen, z. B. `sets/mein-set.json`.
2. `id`, `title`, `lead` anpassen und die Karten in `wahrheit`, `pflicht`, `begegnung` und `wechsel` ersetzen. `tag` ist optional (z. B. eine SiKo-Nummer oder «Prognose»).
   Optional im Block `ui`: `tagPrefix` (Text vor dem Tag, z. B. `"SiKo "`) und `begegnung` mit `name`, `kicker` und `note`, um die Begegnung umzubenennen (z. B. «Mitnahme» statt Kompliment).
3. Das Set in `sets/index.json` eintragen.

Ablauf in der App: Startseite → «Wähle dein Spielszenario» (Liste aller Sets aus `sets/index.json`) → Einleitung mit der Begrüssung des Sets, Spielregeln und Startknopf → Spiel. Die Begrüssung ist das Feld `greeting` im Set (sonst `lead`). Das Handy merkt sich das zuletzt gewählte Szenario. Ein bestimmtes Set direkt öffnen (springt gleich zur Einleitung): `…/eile-mit-weile/?set=mein-set`.

Der QR-Code auf dem Brett führt auf die Startseite ohne Parameter. So bleibt das Brett für alle Sets brauchbar.
