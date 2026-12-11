# OpenShutterButtonControl

## 1. Funktionsumfang

Das Modul wertet eine Tastervariable aus. Die gewählte Betriebsart bestimmt, wie es einen kurzen Tastendruck und Gedrückthalten verarbeitet.

- **Rollladen:** Kurzes Drücken fährt die konfigurierte Endposition an. Gedrückthalten startet die Bewegung über `OPEN` oder `CLOSE`. Beim Loslassen sendet das Modul `STOP`.
- **Wert ändern / Dimmen:** Kurzes Drücken setzt den Wert auf die gewählte Bereichsgrenze. Gedrückthalten ändert den Wert schrittweise ab dem aktuellen Wert und hält beim Loslassen oder Erreichen der Grenze an.
- Die letzte erkannte Aktion und Druckdauer werden als Statusvariablen angezeigt.
- Die Anbindung ist herstellerunabhängig, sofern die verwendeten Variablen die dokumentierten Werte und Aktionen bereitstellen.
- Eine laufende Langfahrt wird bei Loslassen, Änderung der Instanzkonfiguration oder Löschen der Instanz mit `STOP` beendet.
- Die Initialisierung der Fremdvariablen erfolgt erst, wenn der Symcon-Kernel vollständig betriebsbereit ist.

## 2. Voraussetzungen

- Symcon ab Version 9.0
- Tastervariable als Boolean, Integer/Float mit 0 und 1 oder String mit gebräuchlichen Zuständen wie `pressed`/`released` beziehungsweise `on`/`off`
- **Rollladen:** Bewegungsvariable vom Typ String und Positionsvariable vom Typ Integer oder Float, jeweils mit einer ausführbaren Aktion
- **Wert ändern / Dimmen:** Separate Zielvariable vom Typ Integer oder Float mit einer ausführbaren Aktion für absolute Werte. Die Variable liefert beim Beginn des Dimmens den aktuellen Wert.

## 3. Software-Installation

Über das Module Control folgende Repository-URL hinzufügen:

```text
https://github.com/Burki24/OpenShutterButtonControl
```

## 4. Einrichten der Instanz

Unter **Instanz hinzufügen** das Modul **OpenShutterButtonControl** auswählen.

| Einstellung | Beschreibung |
| --- | --- |
| Betriebsart | „Rollladen“ (Standard, auch für bestehende Instanzen) oder „Wert ändern / Dimmen“ |
| Tastervariable | Liefert den gedrückten und losgelassenen Zustand |
| Grenze langer Tastendruck | Zeit bis zum Beginn der Bewegung oder des Dimmens. Einstellbar von 100 bis 5000 ms, Standard 1000 ms |

### Rollladensteuerung

| Einstellung | Beschreibung |
| --- | --- |
| Bewegungsvariable | Erwartet `OPEN`, `CLOSE` und `STOP` |
| Positionsvariable | Erwartet einen Zielwert zwischen 0 und 100 |
| Richtung | Bestimmt, ob der Taster öffnet (Standard) oder schließt |
| Positionslogik | Ordnet offen und geschlossen den Werten 0 und 100 zu. Standard ist 0 für offen |

### Wertsteuerung / Dimmen

| Einstellung | Beschreibung |
| --- | --- |
| Numerische Zielvariable | Zum Beispiel die Helligkeitsvariable des Dimmers, in deren eigener Skala |
| Richtung | „Wert erhöhen“ setzt bei kurzem Druck die Obergrenze. „Wert verringern“ setzt die Untergrenze |
| Untergrenze / Obergrenze | Bereich in der Skala der Zielvariable. Standard 0 bis 100 |
| Schrittweite | Positive Wertänderung pro Schritt, Standard 5. Nach der Langdruckgrenze erfolgt der erste Schritt sofort, danach alle 250 ms |

Für einen Dimmer mit einem Bereich von 0 bis 100 kannst du einen Taster auf „Wert erhöhen“ und einen zweiten Taster in einer eigenen Instanz auf „Wert verringern“ stellen. Beide Instanzen verwenden dieselbe Helligkeitsvariable. Für einen Bereich von 0 bis 1 eignen sich beispielsweise Grenzen von 0 und 1 und eine Schrittweite von 0,05, sofern die Zielvariable vom Typ Float ist. Bei Integer-Zielvariablen müssen Grenzen und Schrittweite ganzzahlig sein.

Das Modul prüft die Variablentypen und Aktionen und registriert den Taster sowie die Zielvariablen der gewählten Betriebsart als Symcon-Objektreferenzen.

## 5. Statusvariablen und Darstellungen

| Ident | Typ | Beschreibung |
| --- | --- | --- |
| `last_duration_ms` | Integer | Dauer des letzten vollständigen Tastendrucks in Millisekunden |
| `last_action` | String | Letzte Aktion: kurzer oder langer Tastendruck |

Das Modul erstellt keine eigenen Variablenprofile. Beide permanent benötigten Statusvariablen werden direkt in `Create()` registriert und verwenden native Symcon-Darstellungen aus dem zentralen `VariablePresentationHelper`.

## 6. Statushinweise

Die Instanz zeigt ihren aktuellen Zustand direkt in der Symcon-Konsole an. Bei einem Konfigurationsfehler wird die Tasterüberwachung nicht registriert beziehungsweise sicher beendet, bis wieder eine gültige Konfiguration vorliegt.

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

## 7. Visualisierung

Die Statusvariablen können bei Bedarf in der Symcon-Visualisierung angezeigt werden. Die Bedienung erfolgt über den angebundenen physischen oder virtuellen Taster. Bei einer unvollständigen oder ungültigen Konfiguration zeigt die Instanz einen konkreten Statushinweis für die betroffene Variable oder Eigenschaft an.

## 8. PHP-Befehlsreferenz

Das Modul besitzt keine zusätzliche öffentliche PHP-API. Die Verarbeitung erfolgt automatisch über die konfigurierte Tastervariable.

## Spenden

In der Instanzkonfiguration öffnet das PayPal-Logo unter **Spenden / Schenkung** die PayPal.Me-Seite des Autors.
