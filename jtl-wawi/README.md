[← Alle Projekte](../README.md)

# SQL-Vorlage für JTL-Wawi mit Google-Sheets-Synchronisation

Eine lokale Weboberfläche, mit der sich Artikeldaten aus der Warenwirtschaft JTL-Wawi per Klick abfragen, in Google Sheets bearbeiten und auswerten lassen, ohne selbst SQL zu schreiben.

**Konzipiert und mit KI-Unterstützung umgesetzt von Oleksii** · Node.js, T-SQL (SQL Server), Google Sheets API

![Auswertung je Set mit Einkaufspreis, Verkaufspreis und Marge](bilder/10-bericht-zusammenfassung.png)

> Die Bilder zeigen Demoversionen: Aufbau und Formeln des Programms sind geblieben, alle Firmendaten wurden entfernt. Artikel, Preise, Hersteller, Fotos und Aufträge sind frei erfunden. Es besteht keine Verbindung zu einer echten Datenbank oder Google-Tabelle. Die Tabellenbilder stellen die erzeugten Blätter außerhalb von Google Sheets dar. Der Quellcode ist nicht Teil dieses Repositorys.

## Warum es die Vorlage gibt

In JTL-Wawi liegen Preise, Bestände, Stücklisten und Marktplatzangaben in vielen Tabellen. Wer sie zusammen auswerten will, braucht jedes Mal eine passende SQL-Abfrage und muss das Ergebnis danach von Hand in eine Tabelle bringen. Die Vorlage macht daraus einen festen Ablauf: auswählen, prüfen, übertragen.

Sie ist nicht an eine bestimmte Firma gebunden. Für einen anderen JTL-Bestand werden Datenbankzugang, Google-Tabellen und Feldzuordnung angepasst.

## In Kürze

| Aufgabe im Alltag | Lösung in der Vorlage |
|---|---|
| Für jede Frage eine neue SQL-Abfrage schreiben | Felder ankreuzen, Artikel wählen, die Vorlage setzt das SQL zusammen |
| Ergebnisse als CSV speichern und in Tabellen kopieren | Export direkt in das Google-Tabellenblatt, fertig formatiert |
| Eigene Felder für mehrere Marktplätze einzeln pflegen | Pflege in einer geprüften Tabelle, Abgleich mit JTL in beide Richtungen |
| Prüfen, ob ein Set noch richtig kalkuliert ist | Bericht, der jedes Set in Komponenten zerlegt und Abweichungen farbig zeigt |

## Ablauf

```mermaid
flowchart LR
    A[Artikel und Felder<br>in der Oberfläche wählen] --> B[SQL wird<br>zusammengesetzt]
    B --> C[(JTL-Wawi<br>SQL Server<br>nur Lesezugriff)]
    C --> D[CSV]
    D --> E[Google Sheets]
    E --> F[Eigene Felder<br>pflegen und prüfen]
    F --> G[Importblatt<br>für JTL]
    C --> H[Set- und<br>Komponentenbericht]
    H --> E
```

## 1. Die SQL-Vorlage

Jedes Feld der Oberfläche ist ein Baustein mit eigenem SQL-Ausdruck. Wird es angekreuzt, ergänzt das Programm die passende Spalte und nur die dafür nötigen Teilabfragen (CTEs).

![Feldauswahl](bilder/02-felder.png)

- **Artikelauswahl:** Liste von Artikelnummern, Kategorien und Suchbedingungen, auch kombiniert
- **Felder:** Stammdaten, Bestände, Preise und Marge, Stücklisten, Kategorien, Texte, Merkmale, Bilder, Lieferanten, Verkaufskanäle
- **Ausgabeform:** eine Zeile je Artikel, je Kategoriepfad oder je Set-Komponente
- **Sicherheit:** Vor der Ausführung wird das SQL geprüft. Erlaubt sind nur lesende Abfragen, Schlüsselwörter wie `UPDATE` oder `DELETE` werden abgelehnt.

<details>
<summary>Weitere Ansicht: Artikelauswahl</summary>

![Artikelauswahl](bilder/01-artikelauswahl.png)

</details>

## 2. Synchronisation mit Google Sheets

Die Verbindung läuft über die Google Sheets API mit einem Service-Account. Auswertungen werden vollständig neu geschrieben. In Blättern, in denen auch von Hand gearbeitet wird, ändert das Programm nur abweichende Zellen, nach Vorschau und Sicherung.

<details>
<summary>So laufen Export und Abgleich ab</summary>

### Export: Blatt vollständig neu schreiben

Für Auswertungen leert das Programm das Exportblatt und schreibt die aktuellen Daten hinein.

- Die Blattgröße wird an die Daten angepasst, die Kopfzeile fixiert und ein Filter gesetzt.
- Spalten mit gemeinsamen Feldern sind blau, Spalten für einzelne Marktplätze gelb.
- Sehr lange Texte werden vor dem Zellenlimit von Google gekürzt, und das Programm meldet es.
- Ab 500.000 Zellen fragt das Programm vor dem Senden nach.
- Bei vorübergehenden API-Fehlern wiederholt es die Anfrage mit wachsendem Abstand.

![Exportblatt](bilder/12-export-google-sheets.png)

### Abgleich: nur geänderte Zellen schreiben

Im Arbeitsblatt wird auch von Hand gearbeitet. Deshalb wird es nicht überschrieben, sondern Zelle für Zelle abgeglichen:

1. **Lesen:** Das Programm liest die gefüllten Werte aus JTL und den aktuellen Stand des Blatts.
2. **Vorschau:** Es zeigt, wie viele Zeilen aktualisiert oder angefügt und wie viele Zellen überschrieben würden.
3. **Prüfen:** Auswahllisten, Textlängen und Zahlenregeln der Tabelle gelten auch für die Werte aus JTL. Unpassende Werte werden übersprungen und gemeldet.
4. **Sichern:** Vor dem Schreiben entsteht eine ausgeblendete Kopie des Blatts.
5. **Schreiben und kontrollieren:** Nur geänderte Zellen werden geschrieben und danach zurückgelesen.

Leere Werte löschen nichts, Formeln und geschützte Zellen bleiben unberührt. Hat jemand das Blatt seit der Vorschau geändert, bricht das Programm ab und verlangt eine neue Vorschau.

![Arbeitsblatt vor und nach dem Abgleich](bilder/13-arbeitsblatt-vorher-nachher.png)

<details>
<summary>Weitere Ansicht: Vorschau vor dem Schreiben</summary>

Im Beispiel passt „Erdspieß“ nicht zur Auswahlliste der Montagearten. Der Wert wird gemeldet und nicht übernommen.

![Vorschau](bilder/06-jtl-vorschau.png)

</details>

</details>

## 3. Eigene Felder füllen

Marktplätze wie Amazon oder OTTO verlangen eigene Angaben je Artikel. In JTL liegen sie in „Eigenen Feldern“. Gepflegt werden sie in einer geprüften Google-Tabelle, aus der das Programm ein Importblatt erzeugt.

<details>
<summary>So entsteht das Importblatt</summary>

1. **Zuordnung festlegen:** Ein Mapping-Blatt beschreibt für jede Tabellenspalte das Zielfeld in JTL, den Marktplatz, den Datentyp und die Einschränkung.
2. **Werte pflegen:** Vorhandene Werte kommen aus JTL, fehlende werden in der Tabelle ergänzt. Auswahllisten und Längenregeln verhindern falsche Eingaben.
3. **Importblatt erzeugen:** Das Programm wandelt die breite Tabelle in das Importformat um, mit einer Zeile je Artikel und Feld. Leere Werte werden weggelassen, widersprüchliche Werte gemeldet.
4. **Import nach JTL:** Der Import selbst ist ein eigener Schritt. Die Vorlage schreibt nie direkt in die JTL-Datenbank.

![Felder mit Marktplatz-Zuordnung](bilder/07-import-felder.png)

![Importblatt für Eigene Felder](bilder/14-import-eigene-felder.png)

<details>
<summary>Weitere Ansicht: Eigene Felder für den Export wählen</summary>

Welche Felder zu welchem Marktplatz gehören, liest das Programm aus den in JTL hinterlegten Verknüpfungen.

![Eigene Felder](bilder/03-eigene-felder.png)

</details>

</details>

## 4. Auswertung nach Komponenten

Ein Set besteht aus mehreren Artikeln. Ändert sich der Einkaufspreis einer Komponente, stimmt die Kalkulation des Sets oft nicht mehr. Der Bericht vergleicht deshalb die beim Set hinterlegten Werte mit der Summe seiner Komponenten.

| Kennzahl | Berechnung |
|---|---|
| EK Set aus Komponenten | Summe aus Einkaufspreis × Menge aller Komponenten |
| EK-Abweichung | hinterlegter EK des Sets − EK aus Komponenten |
| Netto-VK-Abweichung | Netto-VK des Sets − Summe der Netto-VK der Komponenten |
| Tatsächliche Marge | (Netto-VK Set − EK aus Komponenten) ÷ Netto-VK Set |
| Margenabweichung | tatsächliche Marge − Marge beim Einzelverkauf der Komponenten |

**Beispiel aus der Demo:** Beim „SET-TERRASSE“ liegt die Marge bei 28,99 %. Einzeln verkauft brächten dieselben Komponenten 53,90 %. Der Bericht markiert diesen Abstand von 24,91 Prozentpunkten dunkelrot.

![Komponentenbericht und Fehlerblatt](bilder/11-bericht-komponenten.png)

Das Ergebnis sind drei Blätter: eine Zusammenfassung je Set, die Details je Komponente und eine Fehlerliste.

<details>
<summary>Wie das Programm Einkaufspreise prüft</summary>

**Einkaufspreis mit fester Reihenfolge:** Der Einkaufspreis kann in JTL an mehreren Stellen stehen. Die Vorlage nimmt den ersten positiven Wert aus dieser Reihenfolge und nennt im EK-Prüfbericht die Quelle:

1. Staffelpreis des Standardlieferanten
2. EK-Netto des Standardlieferanten
3. EK-Netto des Artikels
4. letzter Einkaufspreis

**Keine geschätzten Zahlen:** Fehlt der Einkaufspreis einer Komponente, bleiben EK und Marge des Sets leer, und der Grund steht im Fehlerblatt.

Ergänzend prüft die **EK-Prüfung** Kombinationen aus Auftrag und Artikel: Ist der Artikel in JTL vorhanden, ist das Set vollständig, fehlt ein Einkaufspreis, und wann wurde versendet?

![EK-Prüfung](bilder/08-ek-pruefung.png)

</details>

## Weitere Projekte

**[JTL Bilder Studio](../jtl-bilder-studio/README.md):** Artikelfotos für alle Verkaufskanäle gesammelt zuordnen, lösen und sortieren.

### Bestandsverlauf in Google Sheets

Ein Python-Skript liest die Lagerbestände aus JTL und ergänzt in Google Sheets bei jedem Lauf eine neue Spalte mit Zeitstempel. Getrennte Blätter zeigen unter anderem Gesamtbestand, verfügbare, reservierte und gesperrte Mengen sowie erwartete Zugänge. Neue Artikel werden automatisch angehängt. So wird sichtbar, wie sich Bestände über die Zeit entwickeln. Das Skript ist für den automatischen Start über die Windows-Aufgabenplanung vorbereitet.

## Mein Vorgehen

1. **Datenmodell verstehen:** Tabellen und Spalten der JTL-Datenbank exportiert und ein eigenes Nachschlagewerk der wichtigsten Tabellen angelegt.
2. **Einzelne Abfragen entwickeln:** Preise, Bestände, Stücklisten und Versanddaten zuerst als einzelne SQL-Dateien gelöst. Das SQL entstand mit KI, die Ergebnisse habe ich mit JTL verglichen.
3. **Zur Vorlage zusammenführen:** Wiederkehrende Teile als Bausteine in eine Oberfläche übernommen.
4. **Mit Google Sheets verbinden:** Zuerst der einfache Export, später der Abgleich mit Vorschau, Prüfung und Sicherung.
5. **Absichern:** Automatische Tests für Mapping, Abgleich und Oberfläche.

**Meine Rolle:** Ich habe die Anforderungen, die Feldauswahl, die Filter- und Prüfregeln festgelegt und die Ergebnisse mit der Anzeige in JTL verglichen. Den Programmcode habe ich mit KI-Werkzeugen, unter anderem Claude, umgesetzt und Schritt für Schritt geprüft.

## Technik

| Bereich | Eingesetzt |
|---|---|
| Datenbank | Microsoft SQL Server, T-SQL mit CTEs und Fensterfunktionen, mit KI erstellt, Ergebnisse mit JTL verglichen |
| Programm | Node.js, lokaler Webserver, HTML, CSS, JavaScript |
| Ausführung | PowerShell mit Prüfung auf reinen Lesezugriff |
| Schnittstelle | Google Sheets API mit Service-Account |
| Warenwirtschaft | JTL-Wawi: Artikel, Stücklisten, Eigene Felder, Verkaufskanäle |
