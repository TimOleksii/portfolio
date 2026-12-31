[← Alle Projekte](../README.md)

# Mathe-Lernplattform „Math Trainer“

Eine Web-App für Mathe-Nachhilfe. Lehrkraft und Lernende schreiben auf einer gemeinsamen Tafel, eine KI prüft handschriftliche Lösungen, und eine Wissenskarte zeigt, welche Fähigkeiten sitzen und wo Lücken sind.

**Konzipiert und mit KI-Unterstützung umgesetzt von Oleksii.** Entstanden aus eigenem Interesse, um Verwandten und Freunden bei Mathe zu helfen.

![Übersicht für Lehrkräfte: Stunde und Aufgaben](bilder/uebersicht.png)

> Die Oberfläche ist im Original russischsprachig und wurde für diese Bilder ins Deutsche übertragen. Alle Personen und Daten sind erfunden. Der Quellcode ist nicht Teil dieses Repositorys.

## Die Idee: Jede Aufgabe weiß, was sie prüft

| | |
|---|---|
| **Aufgaben** | 13.934 |
| **Einzelfähigkeiten** | 340 in 89 Themen, von der Grundschule bis zur Oberstufe |

Jede Aufgabe ist den Fähigkeiten zugeordnet, die man für sie braucht. Die Fähigkeiten bauen aufeinander auf. Daraus ergibt sich fast alles Weitere:

- **Eine Lösung sagt etwas über mehrere Fähigkeiten aus.** Wer eine schwere Aufgabe allein löst, hat die einfachen Grundlagen darunter gleich mit gezeigt.
- **Die App findet die Ursache.** Klappt ein Thema nicht, sucht sie die Lücke in den Grundlagen davor.
- **Vermutung und Nachweis bleiben getrennt.** „Wahrscheinlich bekannt“ wird anders angezeigt als „in Aufgaben gezeigt“.
- **Wissen veraltet.** Was lange nicht vorkam, wird zur Wiederholung vorgemerkt.

![Wissenskarte mit Lernstand nach Bereichen](bilder/wissenskarte.png)

<details>
<summary>Weitere Ansicht: Themen eines Bereichs nach Klassenstufe</summary>

![Themen im Bereich Brüche, Prozente und Proportionen](bilder/wissenskarte-themen.png)

</details>

## Diagnose und Aufgabenauswahl

Am Anfang steht eine Diagnose. Sie nähert sich dem Niveau wie beim Zahlenraten: Die nächste Aufgabe liegt dort, wo das Ergebnis noch offen ist. Was deutlich darunter liegt, gilt vorläufig als bekannt.

Danach wählt die App die nächste Aufgabe selbst und begründet die Wahl. **Diese Auswahl trifft ein festes Regelwerk ohne KI.** Sie ist nachvollziehbar und kostet keine Token.

![Smarte Aufgabe mit Begründung der Auswahl](bilder/smarte-aufgaben.png)

## Gemeinsame Tafel mit KI-Prüfung

Lernende rechnen von Hand auf der Tafel. Nach dem Klick auf „Fertig“ liest die KI die Handschrift und vergleicht die Schritte mit der Musterlösung. Sie nennt die Stelle, **verrät aber nicht die Lösung**. Im Beispiel wurde 4 addiert statt subtrahiert:

![Handschriftliche Lösung mit Rechenfehler und Hinweis der KI](bilder/ki-tafel.png)

## Stunden vorbereiten und auswerten

- **Vorbereiten:** Thema wählen, passende Aufgaben nach Schwierigkeit erhalten, auf Unterricht und Hausaufgabe verteilen. Bereits gelöste Aufgaben werden ausgelassen.
- **Auswerten:** Die Lehrkraft notiert zu einer Aufgabe, wie es lief. Die KI liest den Kommentar, fasst ihn zusammen und aktualisiert damit die passenden Fähigkeiten.
- **Google Sheets:** Stunden lassen sich aus einer Tabelle importieren, Ergebnisse dorthin zurückschreiben.

![Neue Stunde mit Aufgabenvorschlägen anlegen](bilder/neue-stunde.png)

## Wenig KI, gezielt eingesetzt

- **Günstiges Modell:** Handschrift und Hinweise laufen über ein kleines Modell. Die fertige Musterlösung und Prüfpunkte je Aufgabe geben ihm vor, worauf es achten soll.
- **Code prüft mit:** Eindeutige Ergebnisse vergleicht eigener Code.
- **Kostengrenze vor jeder Anfrage:** Der höchstmögliche Preis wird vorab berechnet. Dazu kommen Tageslimits pro Person und insgesamt.
- **Nur Mathe:** Fachfremde Fragen werden abgewiesen.
- **Datenschutz:** An die KI gehen Aufgabe, Tafelbild und Frage, aber keine Namen.

## Architektur

```mermaid
flowchart LR
    B["Browser<br/>Tafel, Wissenskarte"] <--> W["Cloudflare Worker<br/>API, Rechteprüfung"]
    W <--> D["Durable Object<br/>Unterrichtslogik"]
    D <--> S[("SQLite<br/>Stunden, Tafeln, Lernstand")]
    D <--> O["OpenAI API<br/>Handschrift, Hinweise"]
    D <--> G["Google Sheets<br/>über Apps Script"]
```

<details>
<summary>Ansicht auf dem Smartphone</summary>

<img src="bilder/smartphone.png" alt="Wissenskarte auf dem Smartphone" width="300">

</details>

Die Oberfläche kommt ohne Frontend-Framework aus und funktioniert auch auf dem Smartphone. Automatische Tests prüfen Antworten, Aufgabenbank, Auswahl, Rechte und parallele Anfragen.

## Meine Rolle

Idee, Lernmethode, Anforderungen und Entscheidungen stammen von mir, und ich habe das Ergebnis selbst geprüft. Den Programmcode habe ich mit KI-Werkzeugen, unter anderem Claude, umgesetzt.
