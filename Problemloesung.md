> BleAirDock hieß bisher Kopfhörer-Akku. Version 1.7.0 bringt den neuen Namen und das freigegebene Logo; Einstellungen, Zuordnungen und Update-Adressen bleiben kompatibel.

# Probleme und getestete Kopfhörer

**Aktuelle Version: 1.8.0**

## Bedienung ab 1.8.0

Audiozuordnung, Tastenkürzel, Lautstärke und Autostart liegen unter Einstellungen → Bedienung. Die Geräteübersicht und Neustart findest du unter Rechtsklick → Weitere Aktionen. Mausrad-Lautstärke und Vollbild-Ausblenden des Widgets sind optional und zunächst aus. Für die Mausradsteuerung muss dem Kopfhörer ein aktiver Windows-Audioausgang zugeordnet sein. Das Widget wird nur bei Vollbild auf seinem Bildschirm ausgeblendet; manuelles Ausblenden bleibt erhalten.

## Neu in 1.7.0

- Standard- und Tiny-Widget: zwei anklickbare Symbole, Größe, Anordnung, Schriften, Farben und Transparenz einstellbar. Tiny zeigt Gerätenamen und Status per Mouseover; optionales Einrasten am Bildschirmrand. Widget ausblenden / anzeigen ist im Menü erreichbar; beim Ausblenden bleibt ein Tray-Symbol verfügbar.

- Warnungen je Kopfhörer mit eigener Schwelle und Pulsfarbe. Leuchtwarnung: 1–90 %, Pulsdauer 1–10 Sekunden, Stärke 10–100 % oder Dauerleuchten. Der 30-Sekunden-Test zeigt das echte Tray-Symbol. Warnpause für 30, 60 oder 120 Minuten; keine zusätzlichen Bluetooth-Abfragen.

- Drei frei definierbare Tastenkürzel: Wechseln, Kopfhörer 1 aktivieren, Kopfhörer 2 aktivieren. Strg, Alt, Umschalt und Win mit A–Z kombinierbar. Zunächst ausgeschaltet; belegte Kombinationen werden gemeldet.

- Lautstärke je Kopfhörer ist freiwillig: ersten Zielwert festlegen, danach merkt sich die App beim Verlassen eines Geräts dessen Lautstärke und stellt sie bei der Audio-Direktwahl wieder her. Stummschaltung und Mikrofon bleiben unverändert.

- Eigene PNG-/ICO-Symbole unter Namen & Anzeige → Symbol wählen. Fünf Vorlagen als SVG und PNG liegen unter docs/symbols. SVG dient als bearbeitbare Vorlage; importiert wird PNG/ICO. Tiny kann nur das Bildsymbol zeigen. Tray-Symbole werden für kleine Größen kontrastreicher dargestellt; das Widget behält die Originalfarben.

- Statusmeldungen unterscheiden Nicht verbunden, Verbindung unbekannt, Windows liefert keinen Akkustand und Abfrage fehlgeschlagen. Gespeicherte Werte werden nicht als aktuelle Messung ausgegeben.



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