# OpenShutterButtonControl

[![Symcon PHP-Modul](https://img.shields.io/badge/Symcon-PHP--Modul-blue.svg)](https://www.symcon.de/)
[![Symcon 9.0+](https://img.shields.io/badge/Symcon-9.0+-green.svg)](#voraussetzungen)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Check Style](https://github.com/Burki24/OpenShutterButtonControl/actions/workflows/style.yml/badge.svg?branch=dev)](https://github.com/Burki24/OpenShutterButtonControl/actions/workflows/style.yml?query=branch%3Adev)
[![Tests](https://github.com/Burki24/OpenShutterButtonControl/actions/workflows/tests.yml/badge.svg?branch=dev)](https://github.com/Burki24/OpenShutterButtonControl/actions/workflows/tests.yml?query=branch%3Adev)
[![Release](https://img.shields.io/github/v/release/Burki24/OpenShutterButtonControl?sort=semver)](https://github.com/Burki24/OpenShutterButtonControl/releases)

Herstellerunabhängige Symcon-Bibliothek zur Steuerung von Rollläden, dimmbarem Licht und anderen numerischen Zielwerten über Taster.

[![PayPal.Me](https://img.shields.io/badge/PayPal-Me-lightblue.svg)](#spenden)

## Enthaltenes Modul

### OpenShutterButtonControl

Verknüpft je nach Betriebsart eine Tastervariable mit der Rollladensteuerung oder mit einer numerischen Zielvariable.

## Funktionen

- Unterscheidung zwischen kurzem und langem Tastendruck
- **Rollladen:** Kurzes Drücken fährt die konfigurierte Endposition an. Gedrückthalten startet `OPEN` oder `CLOSE`. Loslassen sendet `STOP`.
- **Wert ändern / Dimmen:** Kurzes Drücken setzt die obere oder untere Bereichsgrenze. Gedrückthalten ändert den Wert schrittweise bis zum Loslassen oder bis zur Bereichsgrenze.
- Unterstützung für Boolean-, 0/1- und gebräuchliche Textzustände
- Native Symcon-9-Darstellungen ohne eigene Variablenprofile
- Kernel-sichere Initialisierung erst ab `KR_READY`
- Prüfung von Variablentypen und ausführbaren Aktionen im Formular und zur Laufzeit
- Objektverweise für den Taster und die Variablen der gewählten Betriebsart
- Sicheres `STOP` auf der tatsächlich gestarteten Bewegungsvariable bei Loslassen, Konfigurationswechsel und Löschen
- Bereinigung alter Nachrichtenregistrierungen beim Wechsel der Tastervariable
- Anzeige der letzten Aktion und Druckdauer

## Voraussetzungen

- Symcon ab Version 9.0
- **Rollladen:** Bewegungsvariable vom Typ String mit einer Aktion für `OPEN`, `CLOSE` und `STOP` sowie eine numerische Positionsvariable mit einer Aktion für Werte von 0 bis 100.
- **Wert ändern / Dimmen:** Numerische Zielvariable (Integer oder Float) mit einer ausführbaren Aktion für die konfigurierten Werte.

## Statushinweise

Die Instanz zeigt ihren aktuellen Zustand direkt in der Symcon-Konsole an. Bei einem Fehler bleibt die Tastersteuerung deaktiviert, bis die Ursache behoben ist.

| Status | Bedeutung | Empfohlene Prüfung |
| --- | --- | --- |
| `102` | Instanz ist aktiv und betriebsbereit | Keine Maßnahme erforderlich |
| `104` | Initialisierung ist noch nicht möglich | Symcon-Kernel startet noch; nach `KR_READY` initialisiert sich das Modul automatisch |
| `201` | Tastervariable fehlt oder hat einen nicht unterstützten Typ | Boolean-, Integer-, Float- oder Stringvariable auswählen |
| `202` | Bewegungsvariable ist keine Stringvariable | Stringvariable für `OPEN`, `CLOSE` und `STOP` auswählen |
| `203` | Positionsvariable ist nicht numerisch | Integer- oder Floatvariable mit dem Wertebereich 0 bis 100 auswählen |
| `204` | Bewegungsvariable besitzt keine ausführbare Aktion | Standard- oder benutzerdefinierte Aktion der Bewegungsvariable prüfen |
| `205` | Positionsvariable besitzt keine ausführbare Aktion | Standard- oder benutzerdefinierte Aktion der Positionsvariable prüfen |
| `206` | Grenze für langen Tastendruck ist ungültig | Wert zwischen 100 und 5000 Millisekunden einstellen |
| `207` | Konfigurierte Richtung ist ungültig | Eine der Richtungen der gewählten Betriebsart auswählen |
| `208` | Konfigurierte Positionslogik ist ungültig | Eine der beiden angebotenen Zuordnungen für 0 und 100 auswählen |
| `209` | Konfiguration ist unvollständig | Tastervariable und die für die gewählte Betriebsart erforderlichen Variablen auswählen |
| `210` | Betriebsart ist ungültig | „Rollladen“ oder „Wert ändern / Dimmen“ auswählen |
| `211` | Zielvariable fehlt, ist nicht numerisch oder entspricht der Tastervariable | Eine eigene Integer- oder Floatvariable als Ziel auswählen |
| `212` | Zielvariable besitzt keine ausführbare Aktion | Standard- oder benutzerdefinierte Aktion der Zielvariable prüfen |
| `213` | Bereichsgrenzen sind ungültig | Untergrenze kleiner als Obergrenze wählen. Bei Integer-Variablen ganze Zahlen verwenden |
| `214` | Schrittweite ist ungültig | Positive Schrittweite wählen. Bei Integer-Variablen eine ganze Zahl verwenden |

## Installation

Die Repository-URL im Symcon Module Control hinzufügen:

```text
https://github.com/Burki24/OpenShutterButtonControl
```

Die Moduldetails stehen in der [Moduldokumentation](OpenShutterButtonControl/README.md).
Änderungen sind im [Changelog](CHANGELOG.md) dokumentiert.

## Entwicklung

Das Repository verwendet die zentralen Actions aus `Symcon_ModuleCI v1.0.0`.
Die einheitlichen Status-Checks heißen:

- `tests`
- `style`

Die offiziellen Symcon-Quellen werden als Git-Submodule eingebunden:

- `.style` → `symcon/StylePHP`
- `tests/stubs` → `symcon/SymconStubs`

Der lokale Test-Einstiegspunkt lautet:

```text
php tests/run.php
```

## Lizenz

Dieses Projekt steht unter der [MIT-Lizenz](LICENSE).

## Spenden

Mit einer freiwilligen Spende kannst du die Weiterentwicklung dieses Projekts unterstützen.

[![PayPal.Me](https://img.shields.io/badge/PayPal-Me-lightblue.svg)](https://www.paypal.me/BurkhardKneiseler)
