# Volume II – The World Behind the Code

[Home](../README.md) · [Deutsche Ausgabe](WAVE02-DE.md) · [Evidence](../WAVE02-EVIDENCE.md)

![Four layers of a software world: games, media, governance and security](../art/world-behind-code.svg)

*Narrative reconstruction from public Git events. Imagery is symbolic; no personal experiences or unmeasured working hours are asserted.*

## 7. The horizon moves

An aircraft at the edge of a screen, a camera following the horizon. Controls that feel natural on a desktop have to be reconsidered on a touchscreen. In a flight game, even a small decision about camera movement, collision rules or feedback becomes part of the player's experience.

On September 5, 2026, at 22:42:09 UTC, a Cryoplane commit describes a revised touch HUD and a static Pages build. On October 19 at 02:53:03, refinements to impact, camera and radar follow. The calendar dates are 44 days apart. That is not 44 days of continuous development. It illustrates how software continues changing after an initial visible milestone. [W02-01–02](../WAVE02-EVIDENCE.md)

The real challenge lies in the connections: input changes state; state changes rendering; rendering must remain intelligible to a person. A single commit may touch several such dependencies. Whether changes work across devices remains open without appropriate tests.

## 8. A world made of rules

A world need not be entirely drawn by hand to have an atmosphere of its own. Procedural systems generate images and sounds from rules. But those rules must work together. When rendering, audio and scene management are developed separately, their boundaries raise some of the hardest questions.

On November 18, 2026, AETHERWILD records a renderer commit at 14:52:21 UTC, an audio commit at 14:52:37, and a game-layer and scenes commit at 14:52:46. At 14:53:39, a commit with verification and documentation in its title follows. **78 seconds** separate the first and last of these selected events. [W02-03–06](../WAVE02-EVIDENCE.md)

The speed is notable as a publication sequence, not a measurement of the entire creative effort. Git records the arrival of changes here; design, preparation and runtime validation remain separate questions. A game can only be evaluated reliably when controls, scene transitions, frame rate, audio and failure paths have actually been tested.

## 9. Responsibility grows with the system

Before that November sequence, on November 10, 2026, public LunasFirstPromptpack commits reveal another side of development: material rights and provenance, browser accessibility, read-only CI and release governance. Another merge concerns draft controlled-use terms, not confirmed legal approval. [W02-07–09](../WAVE02-EVIDENCE.md)

On December 14 the Ruby lab shows a similar tension: a bootstrap commit at 21:08:46 UTC, a correction for Rack and locked dependencies at 21:15:45, and a merge with Puma security remediation in its title at 21:17:47. The selected interval is **9 minutes and 1 second**. Commit titles document the intended changes, not independent confirmation that every vulnerability was resolved. [W02-10–12](../WAVE02-EVIDENCE.md)

Responsibility means asking not only how quickly something is created, but what risks remain. Code provenance, artwork rights, dependency integrity and proof of actual testing belong to the same story. The first book edition itself was merged on December 14 at 22:12:49 UTC. [W02-13](../WAVE02-EVIDENCE.md)

*The horizon has grown. Every new world expands not only the possibilities, but also the duty to understand and maintain it.*

[Back to Volume I](EN.md) · [Evidence](../WAVE02-EVIDENCE.md)
