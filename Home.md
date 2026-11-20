# Roboterarm HASE Wiki

Willkommen im ergänzenden Wiki zum [Roboterarm-HASE-Repository](https://github.com/HASE-HGV/Roboterarm-HASE). Die [README](https://github.com/HASE-HGV/Roboterarm-HASE/blob/main/README.md) bleibt die ausführliche technische Referenz; hier stehen kurze, praktische Einstiege.

## Schnellnavigation

- [Getting started](Getting-Started) — lokal bauen, testen und starten
- [Hardware & Sicherheit](Hardware-and-Safety) — GPIO-Build, Stromversorgung und Grenzen
- [Software & API](Software-and-API) — Architektur und Einstiegspunkte
- [Actions](https://github.com/HASE-HGV/Roboterarm-HASE/actions) — aktuelle CI-/Security-Läufe
- [Projektaufgaben](https://github.com/orgs/HASE-HGV/projects/3/views/2) — Status und Planung

## Projekt in Kürze

Der Arm hat drei aktive Bewegungsachsen. rustctl berechnet Zielbewegungen und kann ohne Hardware auf einem Entwicklungsrechner gebaut und getestet werden. GPIO-Unterstützung wird gezielt mit dem Feature hardware aktiviert.

## Dokumentationskonvention

- README: ausführliche, versionierte Grundlagen und Referenz
- Wiki: fokussierte How-tos, Sicherheitshinweise und teamübergreifende Orientierung
- Actions: automatisierte Build-, Test-, Hardware-Feature-Kompilier- und CodeQL-Prüfungen
- Issues/Projektboard: offene Arbeit und deren Status

Bitte konkrete Änderungen an Code und versionierter Referenz in Pull Requests pflegen. Das Wiki ersetzt keine Prüfung am echten Raspberry Pi oder Roboterarm.Welcome to the Roboterarm-HASE wiki!
