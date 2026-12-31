[← Alle Projekte](../README.md)

# Sprachtrainer „Language Trainer“: weiß, welche Wörter man schon kann

Eine Web-App zum Deutsch- und Englischlernen. Sie merkt sich für jede Person, welche Wörter, Wendungen und Grammatikthemen schon sitzen, und stellt daraus passende Aufgaben zusammen.

**[Demo öffnen](https://language-trainer.my-online-tutor.workers.dev/demo)** · ohne Anmeldung, auf Deutsch oder Englisch

**Konzipiert und mit KI-Unterstützung umgesetzt von Oleksii.** Ich lerne selbst Deutsch und habe die App zuerst für mich gebaut.

![Startseite mit Tagesplan und Übungsserie](bilder/start.png)

> Die Bilder zeigen eine Demoversion mit erfundenem Lernfortschritt. Der Quellcode ist nicht Teil dieses Repositorys.

## Die Idee: fast alles bekannt, nur wenig neu

Die App folgt der Idee „i+1“ des Linguisten Stephen Krashen: Man soll fast alles verstehen, und nur ein kleines Stück ist neu. Dafür muss die App wissen, was die Person kann. Sie führt deshalb für jedes Wort einen eigenen Lernstand, **getrennt für Lesen, Hören, Schreiben und Sprechen**: Ein Wort im Text zu erkennen ist leichter, als es im Gespräch zu finden.

- **Sicher bekannt:** in Aufgaben gezeigt
- **Wahrscheinlich bekannt:** unter dem gewählten Niveau, noch nicht geprüft
- **Im Aufbau:** neu oder zuletzt falsch, kommt nach Plan wieder

Jede Antwort verschiebt Wörter zwischen diesen Gruppen. Ein langer Einstufungstest ist dadurch nicht nötig.

![Wissensbasis mit eigenem Stand je Fertigkeit](bilder/wissensbasis.png)

Der Weg einer Antwort:

```mermaid
flowchart LR
    A[Regeln wählen Wörter<br>aus dem Lernstand] --> B[KI schreibt<br>einen Satz damit]
    B --> C[Code prüft<br>Wort und Sprache]
    C --> D[Person antwortet<br>mündlich oder schriftlich]
    D --> E[KI erklärt<br>die Fehler]
    E --> F[(Lernstand<br>je Wort)]
    F --> A
```

Der Wortschatz umfasst rund 14.000 deutsche und 12.000 englische Wörter.

## Was man üben kann

| Bereich | Besonderheit |
|---|---|
| **Sprechen** | Satz mündlich übersetzen, die KI erklärt Fehler in der eigenen Sprache und schlägt eine natürlichere Fassung vor |
| **Schreiben** | Sätze übersetzen oder eigene Texte verbessern lassen |
| **Hören** | nur echte Sprachaufnahmen, keine Computerstimme, ausgewählt nach dem eigenen Wortschatz |
| **Lesen** | Text zum Wunschthema aus bekannten Wörtern und wenigen neuen, mit Fragen |
| **Grammatik** | 151 Themen für Deutsch und 178 für Englisch, in sinnvoller Reihenfolge |
| **Spiel „Spion“** | Gesprächsrunde mit vier KI-Mitspielern, in der man ein Wort umschreibt, ohne es zu verraten |

So sehen korrigierte Antworten aus. Im Beispiel lernt eine deutschsprachige Person Englisch:

![Korrigierte Antworten mit kurzer Erklärung des Fehlers](bilder/versuche.png)

Dasselbe Prinzip für Deutsch:

> *Ich wohne ~~für drei Jahre~~ in Köln.* → *seit drei Jahren*
> Für etwas, das in der Vergangenheit begann und noch andauert, steht im Deutschen „seit“ mit Dativ und Präsens.

## Regeln im Code, KI nur wo nötig

- **Auswahl ohne KI:** Welches Wort als Nächstes dran ist, entscheiden Regeln und der offene Wiederholungsalgorithmus FSRS.
- **Code kontrolliert die KI:** Er prüft, ob das geübte Wort wirklich im Satz steht und die Sprache stimmt. Sonst wird die Anfrage wiederholt.
- **Zweiter Blick:** Übungssätze liest die KI vor der Anzeige noch einmal auf grobe Fehler.
- **Modelle nach Vergleich gewählt:** Eine Aufgabe kostet meist etwa ein Zehntel Cent. Die Kosten jeder Anfrage werden erfasst, jede Person hat ein Tageslimit.
- **Aus Fehlern lernen:** Wer dieselbe Grammatikregel mehrfach verletzt, bekommt das Thema gezielt wieder.

<details>
<summary>Weitere Ansicht: Spiel „Spion“</summary>

![Einstellungen des Spiels Spion](bilder/spion.png)

</details>

## Technik

| Bereich | Eingesetzt |
|---|---|
| Oberfläche | React, TypeScript, Vite, Tailwind CSS |
| Server | Cloudflare Workers, Hono |
| Daten | Cloudflare D1 (SQLite), R2 für Aufnahmen |
| KI | OpenAI API, Spracherkennung mit Whisper |
| Tests | Vitest und Playwright, mehr als 300 automatische Tests |

## Meine Rolle

Idee, Lernmethode, Anforderungen und Entscheidungen stammen von mir, und ich prüfe das Ergebnis selbst auf der Seite. Den Programmcode habe ich mit KI-Werkzeugen, vor allem Claude Code, umgesetzt.
