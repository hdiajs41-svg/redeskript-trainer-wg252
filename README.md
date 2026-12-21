# Training: Materialgestütztes Schreiben – Redeskript (Deutsch GK, NRW)

Interaktive, komplett offline lauffähige Übungswebsite für den Deutsch-Grundkurs (Klasse WG252, Berufskolleg Bonn-Duisdorf – Europaschule) zur Klausurvorbereitung **„Materialgestütztes Verfassen argumentierender Texte – Redeskript“**.

## Live-Website (GitHub Pages)
Nach Aktivierung von GitHub Pages erreichbar unter:
`https://hdiajs41-svg.github.io/redeskript-trainer-wg252/`

## Enthaltene Module (alle 13)
1. **Startseite / Dashboard** – Animierter Hero-Bereich, Live-Countdown zur Klausur, Fortschrittsbalken und Punkteschwerpunkte.
2. **So läuft die Klausur ab** – Überblick, Situationsbeschreibung, Leitthese, 180-Minuten-Zeitplan und Abgabe-Checkliste.
3. **6 vollständige Übungssets** – Jeweils 5 frei erfundene Materialien (inkl. animiertem SVG-Diagramm), Zeilennummern alle 5 Zeilen, Arbeitsbereiche, Musterlösung Aufgabe 1 und Musterrede (mit ein-/ausblendbaren Bausteinen; Set 3 vertritt die Gegenposition).
4. **Trainer Kernaussagen (1.1)** – 15 Kurzübungen mit Checkliste und Satzbaukasten für bibliographische Angaben.
5. **Trainer Verwendbarkeit & Relevanz (1.2 / 1.3)** – 20 Quizfragen mit Begründung und kopierbaren Formulierungshilfen.
6. **Rede-Baukasten (Aufgabe 2)** – 7-Schritte-Assistent mit druckbarem Redegerüst.
7. **Einstiege & Schlüsse** – 3D-Flip-Karteikarten (12 Einstiege + 10 Schlüsse), 25 Erkennen-Sätze und Zufalls-Übungsmodus.
8. **Diagramme auswerten** – 8 animierte inline-SVG-Diagramme (Balken, Säulen, Torten, Linie, Flussdiagramm) mit Checkliste, Musterauswertung und Mini-Quiz.
9. **Redewiedergabe-Trainer (2.1)** – Konjunktiv-I-Tabelle, 30 Umformungen und 15 Quizfragen.
10. **Klausursimulation** – `Date.now()`-Timer mit Phasenhinweisen, Split-Ansicht, Wortzählern und Text-Sperre bei Zeitablauf.
11. **Selbstbewertung & Notenrechner** – Exaktes 100-Punkte-NRW-Schema (70 Verstehen + 30 Darstellung), Fehlerquoten-Abwertung, Schwächenanalyse und Verlaufsdiagramm.
12. **Mein Thema** – Bearbeitbare Projekt-Karteikarte zur Wiederholung.
13. **Einstellungen** – Klausurdatum, Dauer, Schriftgröße, Hell-/Dunkelmodus, `.txt`-Export und Reset.

## Technik
- Eine einzige, in sich geschlossene `index.html` ohne externe Abhängigkeiten, CDNs oder Tracking.
- Flüssige CSS- & SVG-Animationen inkl. `prefers-reduced-motion`-Unterstützung und sauberem A4-Drucklayout (`@media print`).
- Automatisches Speichern im `localStorage` (mit `try/catch` abgesichert).
