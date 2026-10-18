# Probleme und getestete Kopfhörer

[[Startseite|Home]] · [[Anleitung|Anleitung]] · [[English|English]]

## Kein Akkustand oder nur ein Kopfhörer

1. Prüfen, ob beide Kopfhörer eingeschaltet und in Windows verbunden sind.
2. In den Einstellungen des Tools beide Geräte einzeln auswählen und **Übernehmen** anklicken. Bei mehreren Einträgen den mit Akkuwert verwenden.
3. Nach Standby oder einer Verbindungsänderung das eingestellte Abfrageintervall abwarten (standardmäßig 30 Sekunden). Falls weiterhin Werte fehlen, in der Geräteübersicht **Jetzt aktualisieren** wählen und bei Bedarf die Kopfhörer erneut verbinden.
4. Im ausgeblendeten Windows-Infobereich unter **^** nachsehen. Möglicherweise ist das zweite Symbol dort. Prüfe auch, ob als Anzeige nur das Widget gewählt ist.

Das Tool liest Werte, die Windows und der Bluetooth-Treiber liefern. Es kann fehlende Akkuwerte nicht selbst messen. Auch bei funktionierender Audioverbindung muss deshalb kein Akkuwert verfügbar sein. Werte können gerundet oder verzögert sein.

## Audio-Direktwahl ab 1.6.0

Ein Klick auf das Akkusymbol wählt die normale Audioausgabe. Ein grüner Kreis mit weißem Häkchen zeigt die aktive Ausgabe. Falls die automatische Zuordnung nicht eindeutig ist, per Rechtsklick **Audio-Schnellauswahl** öffnen, die Ausgänge auswählen und speichern. **Neu laden** liest die Liste erneut ein; **Diagnose** zeigt mögliche Lesefehler. Nur verbundene aktive Ausgänge lassen sich verwenden. Eigene Zuordnungen werden nicht überschrieben.

Die Übersicht erreichst du per Rechtsklick, Einstellungen per Doppelklick. Mikrofon und separates Kommunikationsgerät bleiben unverändert. Apps mit eigener fester Ausgabe können diese behalten.

Akkuabfrage alle 30–300 Sekunden, ohne schnelle Zusatzabfragen. Windows kann Werte zwischenspeichern; Abfragezeiten sind keine bestätigten Messzeiten am Kopfhörer.

## Was die Anzeige bedeutet

| Anzeige | Bedeutung |
| --- | --- |
| Grüner Kreis mit weißem Häkchen | Aktive Windows-Audioausgabe |
| Gewählte Farbe | Kopfhörer verbunden |
| Rot | Verbunden und höchstens 20 % Akku |
| Grau mit × | Getrennt |
| Gelb | Verbindung derzeit unklar; eine Zahl kann ein gespeicherter Wert sein |
| ? oder – | Status oder Akkuwert fehlen |

Fahre mit der Maus über das Symbol, um Gerätename, Akkustand und Abfragealter zu sehen. Die Übersicht mit Verbindungsstatus und zuletzt gelesenem Windows-Wert öffnest du per Rechtsklick.

## Keine Akkuwarnung

Unter **Allgemein** die Warnung aktivieren und mit **Test** ausprobieren. In Windows prüfen, ob Benachrichtigungen zugelassen sind und „Nicht stören“ ausgeschaltet ist. Echte Akkuwarnungen gibt es nur bei bestätigter Verbindung und einem verfügbaren Akkuwert.

## Schrift zu klein oder Widget schlecht lesbar

Zuerst **Erweiterte Einstellungen** aktivieren. Schrift und Batterie unter **Schrift & Batterie** anpassen. Das Desktop-Widget hat unter **Anzeige & Widget** zusätzliche Größen- und Deckkraftoptionen. Für deutliche Schrift die Gesamtdeckkraft hoch lassen und nur die Hintergrunddeckkraft reduzieren. Windows bestimmt die äußere Größe der Symbole im Infobereich.

## Bisher getestete Kopfhörer

| Modell | Bisherige Erfahrung |
| --- | --- |
| JBL Live 770NC | Akkuwert unter Windows ausgelesen |
| JLab Rewind 2 | Akkuwert unter Windows ausgelesen |

Die Ergebnisse beziehen sich auf die bisher getestete Umgebung. Andere Windows-Versionen und Treiber können sich anders verhalten. Weitere Modelle sind noch nicht bestätigt.

## Rückmeldung geben

Bitte ein [GitHub-Issue](https://github.com/Aldikiller/KopfhoererAkku/issues) öffnen und möglichst Folgendes angeben:

- Kopfhörermodell und Version des Tools
- Windows-Version
- Was du erwartet hast und was tatsächlich passiert
- Ob Windows selbst einen Akkuwert zeigt
- Schritte zum Nachstellen und bei Bedarf einen bereinigten Screenshot

Bitte keine persönlichen Gerätekennungen, Bluetooth-Adressen oder unbereinigten Diagnoseprotokolle veröffentlichen. Auch Rückmeldungen zu funktionierenden Modellen helfen.