# JD-Planer – Werkzeug für Schuldebatten

Eine einzelne Webseite (`index.html`) für Schulwettbewerbe im Format von *Jugend debattiert*:

1. **Teilnehmende** eintragen (ein Name pro Zeile)
2. **Themen** (Streitfragen) pflegen und auslosen
3. **Runden auslosen** – automatische Zuteilung zu Pro 1, Pro 2, Contra 1, Contra 2
   - *Rückrunden-Logik:* Wer bisher öfter Pro war, wird Contra (und umgekehrt); wer Nr. 1 war, wird bevorzugt Nr. 2
   - *Neue Gegenüber:* niemand landet erneut mit denselben Personen in einer Debatte (soweit möglich)
   - Bei Teilnehmerzahlen, die nicht durch 4 teilbar sind, übernehmen die übrigen Personen Zeitnahme/Jury und sind in der nächsten Runde zuerst dran
   - Namen per Klick tauschen, Zuteilung drucken
4. **Debatte leiten** – Beamer-taugliche Ansicht mit Zeitleiste, Countdown-Ring und Klingelzeichen
   (1× 15 s vor Ende, 2× bei Ablauf, Dauerklingeln per Knopf), Redeanteile in der Freien Aussprache
5. **Präsentation** – Vollbild-Folien fürs Smartboard (passen sich jeder Bildschirmgröße an):
   Titel → Ablauf → „Runde 1“ → Übersicht → je Debatte Pro vs. Contra (mit Los-Animation) → großer Timer → Siegerehrung.
   Bedienung mit Pfeiltasten, Presenter-Fernbedienung (Bild↑/↓) oder Klick.
6. **Jury** – Punkte nach den vier Kriterien (Sachkenntnis, Ausdrucksvermögen, Gesprächsfähigkeit, Überzeugungskraft), Gesamtwertung über alle Runden

## Datenschutz (DSGVO)

- Kein Server, keine Datenbank, kein Tracking, keine Cookies, keine externen Schriften oder Skripte.
- Eine Content-Security-Policy verbietet der Seite technisch jede Netzwerkverbindung (`connect-src 'none'`).
- Eingaben werden – abschaltbar – nur im `localStorage` des eigenen Browsers gemerkt. „Alle Daten löschen“ entfernt sie.
- GitHub Pages liefert nur die leere Seite aus; die Namen verlassen das Gerät nie.

## Veröffentlichen mit GitHub Pages

1. `index.html` (und diese README) ins Repository hochladen.
2. Auf GitHub: **Settings → Pages → Source: „Deploy from a branch“**, Branch `main`, Ordner `/ (root)` → **Save**.
3. Nach ca. einer Minute ist die Seite unter `https://<benutzername>.github.io/<repository>/` erreichbar.

Die Datei funktioniert auch offline: einfach `index.html` doppelklicken.

*Inoffizielles Hilfsmittel – nicht von der Jugend debattiert gGmbH herausgegeben.*

## Schrift

Überschriften: *Mattone* von Collletttivo, lizenziert unter der SIL Open Font License 1.1 (`fonts/OFL-Mattone.txt`).
