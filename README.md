# REFA-Flussdiagramm

Ein kleines Programm im Browser, mit dem man REFA-Flussdiagramme (Arbeitsablaufbögen) mit Wegen und Zeiten erstellt und auswertet. Es besteht aus einer einzigen Datei (`index.html`) und braucht keine Installation.

## Starten

`index.html` mit einem Doppelklick im Browser öffnen (Chrome, Edge, Firefox oder Safari). Das ist alles.

## Funktionen

- **Fünf Ablaufarten nach REFA**: Bearbeiten ○, Transportieren ⇨, Prüfen □, Warten D, Lagern ▽. Pro Zeile klickt man das Symbol an, und die Flusslinie verbindet die Schritte automatisch.
- **Zeitglieder Prozesszeit und Transportzeit** je Schritt, dazu der Weg in Metern. Die Summe beider ergibt die Durchlaufzeit (Σ Zeit läuft je Zeile mit). Die Zeiteinheit ist wählbar (min, s, h, HM). Wechselt ein Schritt zu oder von „Transportieren“, wandert die eingetragene Zeit automatisch ins passende Zeitglied.
- **Kopfdaten**: Arbeitsablauf, Arbeitsgegenstand, Abteilung/Ort, Ersteller, Datum, Menge.
- **Auswertung**: Durchlaufzeit (auch je Stück), Prozesszeit und Transportzeit mit Anteil, Wertschöpfungsanteil, Transportweg, Warte- und Lagerzeit, Zeitanteile je Ablaufart.
- **Ist- und Soll-Zustand**: Mit „Ist als Soll übernehmen“ einen verbesserten Ablauf entwerfen und beide vergleichen (Einsparung je Ablaufart).
- **Bedienung**: Rückgängig/Wiederholen (Strg+Z / Strg+Y), Schritte einfügen, verschieben und löschen. Alt+1…5 setzt die Ablaufart, Enter legt den nächsten Schritt an, Alt+↑/↓ verschiebt einen Schritt.
- **Export**: JSON (Projektdatei zum späteren Öffnen), CSV (für Excel, Semikolon-getrennt) und SVG (druckfertige Grafik). Außerdem Drucken bzw. als PDF speichern.
- **Automatisches Speichern** im Browser (localStorage). Für dauerhaftes Sichern oder Weitergeben als JSON exportieren.

Beim ersten Start ist ein Beispiel geladen („Flansch fertigen“). Mit „Neu“ beginnt man ein leeres Diagramm.
