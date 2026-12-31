[← Alle Projekte](../README.md)

# JTL Bilder Studio: Artikelfotos für alle Verkaufskanäle

Ein lokales Werkzeug, mit dem sich Artikelfotos aus JTL-Wawi für viele Artikel und Verkaufskanäle auf einmal ordnen, zuordnen und wieder lösen lassen.

**Konzipiert und mit KI-Unterstützung umgesetzt von Oleksii**

> Die Bilder zeigen Demoversionen: Aufbau und Formeln des Programms sind geblieben, alle Firmendaten wurden entfernt. Artikel, Preise, Hersteller, Fotos und Aufträge sind frei erfunden. Der Quellcode ist nicht Teil dieses Repositorys.

## Das Problem

In JTL-Wawi hat jeder Artikel pro Verkaufskanal eine eigene Fotoauswahl und Reihenfolge. In meinem Arbeitsalltag fehlte ein Weg, Fotos bei vielen Artikeln gesammelt zu lösen oder neu zu ordnen. Bei vielen Varianten und mehreren Marktplätzen hieß das: jeden Artikel und jeden Kanal einzeln öffnen.

## Die Lösung

Bilder Studio lädt den aktuellen Stand aus JTL, lässt ihn lokal bearbeiten und bereitet daraus einen geprüften Import vor. Bis zum letzten Schritt wird nichts in JTL geschrieben.

![Startseite von Bilder Studio mit den wichtigsten Aufgaben](bilder/15-studio-start.png)

## Ablauf in neun Schritten

Download, Layout-Variante, Ordner und Namen, Gruppierung, Duplikate, Fotos und Kanäle, Prüfung, Server, Import.

## Fotos und Kanäle

Eine Tabelle zeigt für jeden Artikel, welches Foto in welchem Kanal an welcher Position steht. Ein Layout lässt sich nach Vorlage für eine ganze Artikelgruppe aufbauen oder von einem Kanal in andere übernehmen. Wichtige Positionen können fixiert werden.

![Fotos eines Artikels mit Position je Verkaufskanal](bilder/17-studio-kanaele.png)

## Duplikate

Das Programm berechnet für jedes Foto einen visuellen Fingerabdruck und findet so auch Kopien in anderer Größe oder anderem Dateiformat. Es schlägt nur vor. Ob zwei Fotos wirklich gleich sind, entscheidet ein Mensch.

![Gefundene Kopie desselben Fotos als PNG und JPG](bilder/18-studio-duplikate.png)

## Prüfung vor dem Import

Fehler, die einen Import abbrechen würden, sperren den nächsten Schritt. Dazu gehören doppelte Fotos in einem Kanal oder mehr als 20 Bilder. Zu kleine oder zu große Dateien erscheinen als Warnung.

![Prüfung mit einem Fehler und einer Warnung](bilder/19-studio-pruefung.png)

## Sicherer Import

Der Ablauf sieht immer zuerst einen Testlauf mit der JTL-Ameise vor. Vor dem echten Import wird eine Rollback-Datei mit dem vorherigen Stand erzeugt, danach folgt ein Abgleich mit JTL.

## Zusammenarbeit mit KI

Claude kann über eine Kommandozeile an derselben Ladung arbeiten, zum Beispiel Fotos ansehen, benennen und in Ordner sortieren. Änderungen werden zuerst als Vorschau gezeigt. Solange die KI arbeitet, ist die Bearbeitung im Browser gesperrt, damit sich beide nicht gegenseitig überschreiben.

![Schritt „Ordner und Namen“ mit fertigem Auftragstext für Claude](bilder/16-studio-ordner.png)

## Meine Rolle

Ich habe das Problem im Arbeitsalltag erkannt, die Arbeitsschritte und Prüfregeln festgelegt und die Ergebnisse mit der Anzeige in JTL verglichen. Den Programmcode habe ich mit KI-Werkzeugen, unter anderem Claude, umgesetzt.
