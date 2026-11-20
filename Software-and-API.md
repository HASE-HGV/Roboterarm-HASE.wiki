# Software & API

## Komponenten

- rustctl ist das zentrale Rust-Steuerprogramm für CLI/Shell, Bewegungsplanung und optionalen HTTP-Modus.
- Inverse Kinematik wandelt kartesische Zielkoordinaten in Gelenkwinkel um; die Bewegungssteuerung setzt Winkel in Motorschritte um.
- Der Standard-Build unterstützt Entwicklung ohne GPIO. Das Cargo-Feature hardware aktiviert den Raspberry-Pi-GPIO-Pfad.
- Die Weboberfläche wird durch den Site-Modus bereitgestellt.

Details zu Modulen und mathematischem Modell stehen in der [README-Architektur](https://github.com/HASE-HGV/Roboterarm-HASE#4-software-architecture) und [Inverse Kinematics](https://github.com/HASE-HGV/Roboterarm-HASE#5-inverse-kinematics).

## HTTP-Modus

Die README beschreibt CLI-Aufruf, Ports, Payloads und Fehlercodes vollständig. Die Kernrouten sind:

| Methode | Pfad | Zweck |
|---|---|---|
| GET | /status | Fähigkeiten und Status abfragen |
| POST | /args | Kartesisches Bewegungsziel über IK |
| POST | /raw | Gelenkwinkel direkt angeben |
| POST | /api | Operation über command-Feld auswählen |
| POST | /quit | HTTP-Server beenden |

Der Webserver ist keine Sicherheitsgrenze: API-Zugriff nur in einem kontrollierten vertrauenswürdigen Netz erlauben. Besonders /raw kann Bewegungsgrenzen umgehen, die ein aufrufender Client sonst prüfen sollte. Keine vertraulichen oder untrusted Netze exponieren.

## Tests und Automatisierung

GitHub Actions baut und testet rustctl, prüft die Kompilierung des hardware-Features und führt CodeQL-Analysen aus. Ein erfolgreicher CI-Lauf belegt keinen realen GPIO- oder Motortest.

- [Rust-Workflow](https://github.com/HASE-HGV/Roboterarm-HASE/actions/workflows/rust.yml)
- [CodeQL](https://github.com/HASE-HGV/Roboterarm-HASE/actions/workflows/codeql.yml)
- [README: API-Implementierung](https://github.com/HASE-HGV/Roboterarm-HASE#74-api-implementation-guide)
- [Getting Started](Getting-Started)
- [Hardware & Safety](Hardware-and-Safety)
- [Home](Home)