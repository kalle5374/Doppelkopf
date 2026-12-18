# kalle5374-github.io

Eine kleine Web-App für unseren Doppelkopf-Abend: Spiele eintragen, Kasse führen, Spielverlauf per WhatsApp verschicken und am Ende des Jahres auswerten, wer wie oft gewonnen, verloren oder solo gespielt hat.

Die App besteht aus **einer einzigen HTML-Datei** ohne Build-Schritt und ohne Server. Alle Daten bleiben im Browser des jeweiligen Geräts.

## Funktionen

- **4 bis 6 Spieler** mit einstellbarer Sitzreihenfolge. Der Geber rotiert reihum. Bei 5 Spielern sitzt der Geber aus, bei 6 sitzen Geber und Gegenüber aus.
- **Stammspieler und Gäste:** Helmut, Dieter, Stefan, Ralf, Bernd und Kalle sind vorbelegt. Gäste lassen sich namentlich ergänzen.
- **Späteinstieg** mitten im Abend mit freier Platzwahl. Der Neue startet mit dem bis dahin höchsten Minusbetrag am Tisch.
- **Spielarten:** Normal/Hochzeit, Solo, Falsch bedient und Geschmissen.
- **Automatische Abrechnung:** Du trägst die Augen des Re-Teams, Ansagen, Absagen und Sonderpunkte ein. Die App ermittelt Gewinner, Punkte und Euro-Beträge und zeigt die Zählung so, wie ihr sie ansagt, zum Beispiel `60, 90, 90, 120, Re, Sonder = 6 × 2 = 1,20 €`.
- **Kasse:** Es zählen nur Verluste. Abwesende Stammspieler zahlen den Höchstbetrag des Abends.
- **Spielverlauf-Tabelle** wie auf dem Papier: Spalten pro Spieler mit aufaddierten Verlusten, Geber mit 🎲, Spalte „Spiel“ und Summenzeile.
- **Versand:** Kassenstand, Einzahlungen und Spielverlauf als Text per Teilen-Menü, WhatsApp-Link oder Kopieren.
- **Abende archivieren:** Jeder Abend wird gespeichert mit Datum und Ort („bei Helmut“ oder frei), kann abgeschlossen und später wieder geöffnet werden.
- **Jahresauswertung:** Abende (da/fehlt), Spiele, Siege und Niederlagen mit Quote, gewonnene Beträge, Verlust am Tisch, Abwesenheits- und Einstiegszahlungen, Solospiele, Absagen und Falsch bedient. Dazu eine Partner-Matrix („wer mit wem“) und eine Übersicht, wie oft wo gespielt wurde.
- **Sicherung und Übertragung:** Gesamtsicherung als lesbare JSON-Datei, Datenlink für einen einzelnen Abend und Import per Link, Code oder Datei. Abende werden beim Import zusammengeführt.
- **Hell und Dunkel**, für das Handy gebaut.

## Zählregeln

Das sind unsere Hausregeln, so wie die App sie anwendet.

**Wer gewinnt**

| Situation | Bedingung |
|---|---|
| Ohne Ansage | Re ab 121 Augen, Kontra ab 120 |
| Absage „Keine 90 / 60 / 30 / Schwarz“ | Das ansagende Team braucht mindestens 151 / 181 / 211 / 240 Augen |
| Ansage oder Absage verfehlt | Die Gegenpartei gewinnt |

**Punkte (Spielwert)**

| Bestandteil | Punkte |
|---|---|
| Gewonnen | +1 |
| Erreichte Stufe des Gewinners (Gegner unter 90, 60, 30 oder schwarz) | +1 je Stufe |
| Re und/oder Kontra angesagt | +1 je Ansage |
| Absagen | +1 je angesagter Stufe, „Keine 60“ zählt also 2 |
| Verfehlte Absage | Die Gegenpartei bekommt die Stufe zusätzlich, mindestens in Höhe der Absage |
| Gegen-Bonus (Kontra gewinnt, nur Normalspiel) | +1 |
| Solo | +1, verloren nochmal +1 (ohne Gegen-Bonus) |

**Verdoppeln und Sonderpunkte**

- Jede Ansage (Re, Kontra) verdoppelt den Spielwert: eine Ansage ×2, beide ×4.
- Sonderpunkte (Fuchs gefangen, Doppelkopf, Fuchs am Ende) zählen je +1 für das Team, das sie holt. Verrechnet wird die Differenz, und zwar **vor** dem Verdoppeln.

**Geld**

- Standard sind 10 Cent pro Punkt (einstellbar). Jeder Verlierer zahlt dem Gewinner den Spielwert.
- Beim Solo bekommt oder zahlt der Solospieler das Dreifache.
- **Falsch bedient:** (5 + Ansagen + Absagen) × Verdoppelung. Der Verursacher zahlt das an jeden Gegner am Tisch.
- **Geschmissen:** 0 €, der Geber rotiert aber weiter.

**Kassenprinzip**

- Es werden nur Verluste aufgeschrieben und aufaddiert. Gewinne mindern den Minusbetrag nicht.
- Abwesende Stammspieler zahlen am Ende den Höchstbetrag des Abends.
- Späteinsteiger starten mit dem zum Einstiegszeitpunkt höchsten Betrag am Tisch.

Weitere Hausregeln (zum Nachlesen, nicht von der App geprüft): keine Kupfermünzen, Abheben wenn der Geber mitspielt, keine Pflichtansage, Ansagen nur bis zur fünften Karte, Solo kommt nicht pauschal aus, Fuchs am Ende und Doppelkopf je +1, kein Charly, keine Bockrunden.

## Bedienung

1. **Abend vorbereiten:** Unter „Spieler & Einstellungen“ Sitzreihenfolge einstellen (Platz 1 gibt zuerst), Cent pro Punkt prüfen und festlegen, wo gespielt wird.
2. **Spiele eintragen:** Spielart wählen, Re-Spieler antippen, Augen des Re-Teams eintragen, Ansagen, Absagen und Sonderpunkte setzen. Die Vorschau zeigt die Abrechnung, dann „Spiel speichern“.
3. **Zwischendurch:** Späteinsteiger über „Spieler & Einstellungen“ ergänzen. „💾 Abend speichern“ speichert sofort.
4. **Abend beenden:** Unter dem Kassenstand „✔ Abend abschließen“, dann Kassenstand und Spielverlauf teilen und „Sicherung speichern“ nicht vergessen.
5. **Nächster Abend:** „Neuen Abend starten“. Alte Abende bleiben unter „Abende & Jahresauswertung“ erhalten und lassen sich mit „Öffnen“ wieder aufrufen.

## Installation und Betrieb

Die App läuft lokal und braucht keine Installation. Zum gemeinsamen Nutzen empfiehlt sich eine kleine Webseite:

1. Die Datei als `index.html` in das Repository legen.
2. In den Repository-Einstellungen **GitHub Pages** aktivieren (Branch und Ordner wählen). Alternativ geht jeder statische Hoster wie Netlify oder Cloudflare Pages.
3. Den Link an die Mitspieler schicken. Auf dem Handy im Browser öffnen und über „Zum Home-Bildschirm“ ablegen.

Eine HTML-Datei direkt als WhatsApp-Anhang zu öffnen funktioniert nicht zuverlässig. Die Vorschau führt keine Skripte aus und speichert nichts.

## Daten und Sicherung

- **Speicher:** Die Daten liegen im `localStorage` des Browsers (`dk-runde-v2` für den aktuellen Abend, `dk-archiv-v1` für das Archiv). Jedes Gerät hat sein eigenes Archiv.
- **Hauptgerät:** Am besten sammelt ein Gerät dauerhaft alle Abende. Läuft ein Abend auf einem anderen Handy, überträgst du ihn per Datenlink oder Sicherungsdatei zurück.
- **Nur ein Handy gleichzeitig:** Tragen zwei Geräte parallel in denselben Abend ein, bleibt beim Zusammenführen nur die Fassung mit mehr Spielen erhalten.
- **Sicherung:** „Sicherung speichern“ legt eine JSON-Datei mit allen Abenden an. Über das Dateifeld daneben wird sie wieder geladen, dabei werden Abende zusammengeführt.
- **Datenlink:** Der Link mit `?data=…` enthält den aktuellen Abend. Öffnen oder in das Importfeld einfügen genügt.
- **Alles zurücksetzen:** Löscht Archiv, aktuellen Abend und Einstellungen. Vorher wird eine Sicherung angeboten.

### Aufbau der Sicherungsdatei

```json
{
  "cur": "<id des aktuellen Abends>",
  "archive": {
    "<id>": {
      "date": "2026-12-02",
      "place": "Stefan",
      "order": ["Stefan", "Dieter", "Kalle", "Helmut", "Bernd"],
      "cent": 10,
      "vor": true,
      "late": {},
      "done": true,
      "id": "<id>",
      "games": [
        { "nr": 1, "geber": "Dieter", "text": "…", "type": "normal", "re": [1, 2], "augen": 185,
          "aRe": 1, "aKo": 0, "lRe": 1, "lKo": 0, "sRe": 1, "sKo": 0, "n": 5, "pl": [0, 1, 2, 3, 4], "d": 1 }
      ]
    }
  }
}
```

- `re`, `pl` und `d` sind Positionen in der Spielerliste `order` (beginnend bei 0).
- `type` ist `normal`, `solo`, `falsch`, `schmiss` oder `manuell`. Bei `manuell` (zum Beispiel aus einer Papierliste) stehen die Beträge je Spieler in Cent in `am`, dazu ein Klartext in `txt`.
- `late` merkt sich Späteinsteiger mit Startbetrag: `{ "Name": { "at": <Spielnummer>, "start": <Cent> } }`.
- Felder wie `nr`, `geber`, `re_namen` und `text` sind nur zum Lesen und werden beim Import ignoriert.

## Bekannte Grenzen

- Absagen werden pro Team erfasst, nicht pro Person. In der Statistik zählen sie für beide Partner.
- Auf dem Papier eingetragene Altabende (`manuell`) kennen weder Teams noch Ansagen. Dafür gibt es keine Absage-, Solo- oder Partner-Statistik.
- Spieler lassen sich nach dem ersten Spiel eines Abends nicht mehr entfernen. Nur der Späteinstieg ist möglich.
- Gäste mit gleichem Namen an verschiedenen Abenden werden in der Jahresauswertung zusammengezählt.
- Die Zählregeln sind fest eingebaut. Andere Hausregeln erfordern eine Anpassung im Code (Funktion `calc`).

## Entwicklung

- Eine Datei, reines HTML, CSS und JavaScript, ohne Abhängigkeiten. Einzige externe Ressource ist die Schrift „Bricolage Grotesque“ von Google Fonts mit Fallback auf die Systemschrift.
- Die Rechenlogik steckt in `calc(g, d)`, die Verlaufs- und Kassenberechnung in `stats()`, die Jahresauswertung in `renderAna()`.
- Die Logik lässt sich mit Node.js testen, indem man den Skriptteil der Datei auslädt und `calc` mit Beispielspielen aufruft. Wichtige Prüffälle sind in den Zählregeln oben beschrieben, zum Beispiel:
  - Re, Keine 60 angesagt, 185 Augen, 1 Fuchs ergibt `60, 90, 90, 120, Re, Sonder = 6 × 2` und damit 1,20 €.
  - Re sagt Keine 90 an und verfehlt es, Kontra gewinnt: `90, 90, 120, Re, Gegen = 5 × 2` und damit 1,00 €.
  - Re und Kontra angesagt, 204 Augen, 2 Füchse: `7 × 4` und damit 2,80 €.

## Lizenz

Noch nicht festgelegt.
