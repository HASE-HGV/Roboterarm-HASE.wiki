# Hardware & safety

## Vor jedem Einschalten

- Verdrahtung anhand der [README-Hardwaredokumentation](https://github.com/HASE-HGV/Roboterarm-HASE#3-hardware) prüfen; Raspberry-Pi-GPIOs sind nicht 5-V-tolerant.
- Motorversorgung und Logikversorgung getrennt und korrekt dimensioniert betreiben; gemeinsame Masse und Treiberverdrahtung nach Schaltplan kontrollieren.
- Beim A4988 den VMOT-Pufferkondensator nahe am Treiber beachten und Strombegrenzung nach Datenblatt des konkreten Moduls einstellen. Clone-Boards können abweichen.
- Bewegungsbereich freihalten. Bei Tests zunächst Motoren entkoppeln oder mechanisch sichern und eine erreichbare Möglichkeit zum Abschalten der Motorversorgung vorsehen.

## Was die Software nicht absichert

Die CI kompiliert das hardware-Feature, führt aber keine physische Hardwareprüfung durch. Daraus folgt keine Garantie, dass ein Aufbau korrekt verdrahtet ist. Vor dem realen Betrieb Drehachsen, Schritt-/Richtungssignale und Stromlimits separat verifizieren.

Softwareseitige Grenzen, Homing/Positionsrückmeldung und Kollisionserkennung sind nicht als unabhängige Sicherheitsfunktionen vorauszusetzen. Stepper-Schrittzählung ist ohne Rückmeldung kein Nachweis der tatsächlichen Armposition.

## API-Netzwerkzugriff

Den Steuerungsserver nur in einem vertrauenswürdigen, abgeschotteten Netz verfügbar machen. Nicht direkt dem Internet aussetzen: Die API ist keine Authentifizierungs- oder Verschlüsselungsschicht. Im Zweifel Server stoppen und Motorversorgung separat abschalten.

## Referenzen

- [README: Hardware und Pin-Mapping](https://github.com/HASE-HGV/Roboterarm-HASE#3-hardware)
- [A4988-Datenblatt (Pololu)](https://www.pololu.com/file/0J450/A4988.pdf)
- [Getting Started](Getting-Started)
- [Home](Home)