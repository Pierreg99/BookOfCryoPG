# Band II – Die Welt hinter dem Code

[Startseite](../README.md) · [English edition](WAVE02-EN.md) · [Quellen](../WAVE02-EVIDENCE.md)

![Vier Ebenen einer Softwarewelt: Spiel, Medien, Governance und Sicherheit](../art/world-behind-code.svg)

*Erzählerische Rekonstruktion aus öffentlichen Git-Ereignissen. Die Bildsprache ist symbolisch; es werden keine persönlichen Erlebnisse oder ungemessenen Arbeitsstunden behauptet.*

## 7. Der Horizont bewegt sich

Ein Flugzeug am Rand des Bildschirms, eine Kamera, die den Horizont verfolgt. Eine Steuerung, die auf dem Desktop selbstverständlich wirkt, muss auf einem Touchscreen neu gedacht werden. In einem Flugspiel wird die kleinste Entscheidung über Kamerabewegung, Kollisionsregeln und Rückmeldungen zu einem Teil des Spielerlebnisses.

Am 5. September 2026 um 22:42:09 UTC beschreibt ein Commit von Cryoplane einen überarbeiteten Touch-HUD und einen statischen Pages-Build. Am 19. Oktober um 02:53:03 folgen Korrekturen an Aufprall, Kamera und Radar. Zwischen den Kalenderdaten liegen 44 Tage. Das bedeutet nicht 44 Tage durchgehende Entwicklung. Es zeigt vielmehr, dass Software nach einem ersten sichtbaren Stand weiter verändert wird. [W02-01–02](../WAVE02-EVIDENCE.md)

Die eigentliche Herausforderung liegt im Zusammenhang: Eingabe verändert den Zustand; der Zustand verändert die Darstellung; die Darstellung muss dem Menschen verständlich bleiben. Ein einzelner Commit kann mehrere solcher Abhängigkeiten berühren. Ob eine Änderung auf verschiedenen Geräten funktioniert, bleibt ohne entsprechende Tests offen.

## 8. Eine Welt aus Regeln

Eine Welt muss nicht vollständig von Hand gezeichnet werden, um eine eigene Atmosphäre zu besitzen. Prozedurale Systeme erzeugen Bilder und Klänge durch Regeln. Doch diese Regeln müssen zusammenpassen. Wenn Rendering, Audio und Szenenverwaltung getrennt entwickelt werden, entstehen gerade an den Übergängen die anspruchsvollsten Fragen.

Am 18. November 2026 verzeichnet AETHERWILD um 14:52:21 UTC einen Renderer-Commit, um 14:52:37 einen Audio-Commit und um 14:52:46 einen Commit für Spielebene und Szenen. Um 14:53:39 folgt ein Commit mit Verifikation und Dokumentation im Titel. **78 Sekunden** liegen zwischen dem ersten und letzten dieser ausgewählten Ereignisse. [W02-03–06](../WAVE02-EVIDENCE.md)

Die Geschwindigkeit ist bemerkenswert als Publikationsfolge, nicht als Messung der gesamten schöpferischen Arbeit. Git zeigt hier die Ankunft der Änderungen; Entwurf, Vorarbeit und Laufzeitprüfung bleiben getrennte Fragen. Ein Spiel ist erst dann belastbar beurteilt, wenn Steuerung, Szenenwechsel, Bildrate, Audio und Fehlerpfade tatsächlich geprüft wurden.

## 9. Die Verantwortung wächst mit dem System

Noch vor dieser November-Sequenz, am 10. November 2026, zeigen öffentliche Commits von LunasFirstPromptpack eine andere Seite der Entwicklung: Rechte und Herkunft von Materialien, Browser-Zugänglichkeit, read-only CI und Release-Governance. Eine weitere Zusammenführung betrifft einen Entwurf kontrollierter Nutzungsbedingungen, keine bestätigte rechtliche Freigabe. [W02-07–09](../WAVE02-EVIDENCE.md)

Am 14. Dezember tritt im Ruby-Lab eine ähnliche Spannung auf: Ein Bootstrap-Commit um 21:08:46 UTC, eine Korrektur für Rack und festgeschriebene Abhängigkeiten um 21:15:45, ein Merge mit Puma-Sicherheitskorrekturen im Titel um 21:17:47. Das ausgewählte Fenster beträgt **9 Minuten und 1 Sekunde**. Die Commit-Titel dokumentieren die Absicht der Änderungen, nicht eine unabhängige Bestätigung, dass alle Schwachstellen behoben wurden. [W02-10–12](../WAVE02-EVIDENCE.md)

Verantwortung bedeutet, nicht nur zu fragen, wie schnell etwas entsteht, sondern welche Risiken bleiben. Die Herkunft von Code, die Rechte an Grafiken, die Integrität der Abhängigkeiten und der Nachweis tatsächlicher Tests sind Teil derselben Geschichte. Die erste Buchausgabe selbst wurde am 14. Dezember um 22:12:49 UTC gemergt. [W02-13](../WAVE02-EVIDENCE.md)

*Der Horizont ist größer geworden. Mit jeder neuen Welt wächst nicht nur die Möglichkeit, sondern auch die Pflicht, sie zu verstehen und zu erhalten.*

[Zurück zu Band I](DE.md) · [Quellen](../WAVE02-EVIDENCE.md)
