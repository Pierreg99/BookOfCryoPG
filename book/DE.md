# Book of CryoPG
## Vom ersten Funken zum vernetzten Engineering-Ökosystem

![Ein Funke wird zu einem Netz aus Systemen](../art/cover.svg)

[Startseite](../README.md) · [English edition](EN.md) · [Quellen](../EVIDENCE.md)

*Dokumentarische Erzählung mit metaphorischen Szenen. Die technischen Ereignisse sind an öffentliche Commits gebunden; Gedanken, Dialoge und ungemessene Arbeitsstunden werden nicht als Tatsachen erfunden.*

## 1. Der Funke

Stell dir eine dunkle Fläche vor, auf der nur ein Cursor blinkt. Noch ist kein Universum zu sehen. Alles, was diese Fläche verspricht, muss erst in Regeln, Daten und ausführbaren Code verwandelt werden.

So beginnt die Frage hinter CryoPG: Wie weit lässt sich eine Idee tragen, wenn ein Mensch und KI-gestützte Werkzeuge gemeinsam an ihr arbeiten? Nicht nur ein Programm soll entstehen, sondern eine Welt, in der Werkzeuge, Spiele, Sprachen und technische Experimente zusammenpassen können. Das ist die Vision dieser Chronik, nicht die Behauptung, alle Teile seien bereits fertig.

Die erste Schwierigkeit ist die Übersetzung: Aus „es soll funktionieren“ müssen konkrete Anforderungen werden. Eine Anwendung braucht Zustände, Eingaben, Fehlerpfade und eine Möglichkeit festzustellen, ob sie wirklich tut, was sie verspricht.

## 2. Der erste Widerstand

**5. September 2026, 23:43:51 UTC.** In der öffentlich sichtbaren Geschichte von Cyberdash findet sich eine bemerkenswerte Korrektur: Ein naives Entfernen von Kommentaren hatte ES-Module beschädigt; zudem endete eine rekursive Kopierroutine zu früh. Der Commit beschreibt den Wechsel zum unveränderten Kopieren der JavaScript-Dateien. Zwei Tage später folgt ein Commit für den Pages-fähigen Distributionsstand v2.0.3. [E01–E02](../EVIDENCE.md)

Ein Spiel ist mehr als ein Bild. Wenn ein einziger Schritt des Build-Prozesses falsch arbeitet, kann die gesamte Bühne dunkel bleiben. Der Fehler ist klein genug, um harmlos zu wirken, und groß genug, um den Start zu verhindern.

Am 29. September dokumentiert ein weiterer Commit die Ablösung von Marketingbildern durch Aufnahmen aus dem laufenden Spiel. Das ist eine andere Art technischer Ehrlichkeit: Das Bild soll das tatsächlich gebaute Produkt zeigen. [E03](../EVIDENCE.md)

## 3. Hinter der Demo

**15.–22. Oktober 2026.** Nexo bringt eine neue Herausforderung in die Erzählung: die Oberfläche soll nicht nur gut aussehen, sondern mit realen Plattformgrenzen umgehen. Die Commit-Historie dokumentiert Android-Paketierung und danach optimierte 3D-Renderprofile, einen Fallback bei verlorenem WebGL-Kontext sowie ergänzende Tests. [E04–E06](../EVIDENCE.md)

Wenn ein Grafik-Kontext verloren geht, hilft keine schönere Animation. Ein System muss entscheiden, wie es einen Fehler erkennt und welche Funktion trotz Ausfall erhalten bleibt. Android wiederum verlangt andere Build- und Laufzeitbedingungen als ein Browser.

![Vom Entwurf über Implementierung und Fehler bis zur erneuten Prüfung](../art/engineering.svg)

Hier liegt die unsichtbare Schwierigkeit: Dieselbe Idee muss auf mehreren Ebenen funktionieren. Build, Oberfläche, Laufzeit, Ressourcenverbrauch und Fehlerbehandlung sind nicht unabhängig. Eine Änderung an einer Stelle kann eine andere beschädigen.

## 4. Eine eigene Sprache

**14. Dezember 2026.** Um 21:35:18 UTC beginnt die sichtbare Historie von CRYPG-Programminglanguage mit einem Initial-Commit. Um 21:44:56 wird ein erster PR mit Sprachkern, Interpreter, Bytecode-VM und Roadmap gemergt. Um 21:49:18 folgt ein Merge für begrenzten Kontrollfluss, lexikalische Scopes und Bytecode-Verifikation. Um 22:03:07 folgt der Merge, dessen Titel typisierte Funktionen, CFG-Datenfluss und einen SSA-Prototyp nennt. [E09–E12](../EVIDENCE.md)

**27 Minuten und 49 Sekunden** liegen zwischen den ausgewählten Commit-Zeitpunkten. Das ist eine belegbare Abfolge veröffentlichter Git-Ereignisse. Sie sagt nicht, wann die Planung begann oder wie viele Menschen- und Rechenstunden investiert wurden.

Eine Sprache verlangt Entscheidungen, die sich gegenseitig beeinflussen: Welche Typen gibt es? Was passiert bei einem Funktionsaufruf? Wie werden Variablen sichtbar? Wie lässt sich eine Zwischenrepräsentation analysieren? Ein Prototyp beantwortet erste Fragen. Ein stabiler Compiler muss darüber hinaus Fehlerdiagnosen, Semantik, Optimierung und Sicherheit zuverlässig beherrschen.

Am selben Abend entwickelt sich auch das Web-Engineering-Lab: Vom Baseline-Commit um 21:04:41 bis zum Merge des SVG Vector Composer um 21:56:00 vergehen **51 Minuten und 19 Sekunden**. Dazwischen stehen Studio-, Browser- und Build-Themen in der öffentlichen Historie. [E07–E08](../EVIDENCE.md)

![Zeitfenster ausgewählter öffentlicher Ereignisse](../art/timeline.svg)

## 5. Der Preis der Geschwindigkeit

Die Geschwindigkeit von KI-gestützter Entwicklung verändert die Lage, aber sie entfernt die schwierigen Fragen nicht. Eine KI kann einen Entwurf schnell formulieren; Integration verlangt, dass Schnittstellen dieselbe Bedeutung haben. Ein Test kann schnell geschrieben werden; entscheidend ist, ob er relevante Fehler erkennt und tatsächlich ausgeführt wurde.

| Bereich | Warum schwierig? | Was als Beleg nötig ist |
|---|---|---|
| Programmiersprachen | Grammatik, Typen, Laufzeit, fehlerhafte Eingaben | Parser-, Semantik- und Negativtests |
| Spiele und 3D | Frame-Budget, Eingabe, Grafikzustände | Laufende Builds, Gerätetests |
| Web und Design | Browserunterschiede, Bedienbarkeit, Zugänglichkeit | reproduzierbare Builds, Browser-Tests |
| Vernetzung | Versionen, Verträge, Abhängigkeiten | Integrations- und Vertragstests |
| Sicherheit | Rechte, untrusted inputs, Isolation | Bedrohungsmodell und Negativtests |
| Koordination | konkurrierende Aufgaben und Reviews | priorisierte Etappen, nachvollziehbare Abnahmen |

Die Tabelle erklärt allgemeine Engineering-Anforderungen, keine bereits bestandenen Prüfungen. Zeitersparnis gegenüber einem konventionellen Team lässt sich ohne vergleichbare Ausgangslage nicht seriös beziffern. KI-Beiträge entheben die menschliche Seite nicht der Verantwortung für Entscheidungen und Freigaben.

## 6. Die unvollendete Zukunft

Am 14. Dezember 2026, 22:07:28 UTC, erscheint der Initial-Commit des BookOfCryoPG. [E13](../EVIDENCE.md) Die ausgewählten Spuren reichen damit über drei Kalendermonate: vom 5. September bis zum 14. Dezember, 100 Kalendertage Abstand.

Das ist weder der gesicherte Ursprung des gesamten Projekts noch seine gesamte Entwicklungsdauer. Es ist das Zeitfenster, das diese erste Edition mit konkreten Quellen erzählt.

Die nächste Herausforderung ist nicht die bloße Zahl der Projekte. Sie ist die Fähigkeit, Systeme wiederzufinden, zu warten, zu prüfen und miteinander zu verbinden, ohne dass Geschwindigkeit auf Kosten von Qualität geht. Jeder weitere Meilenstein verdient dieselbe Frage: Was ist tatsächlich nachweisbar?

Der Cursor blinkt noch. Die Geschichte ist nicht zu Ende.

---

[Quellen und Messregeln](../EVIDENCE.md) · [English](EN.md)
