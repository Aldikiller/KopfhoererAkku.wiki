# BleAirDock 1.8.0

![BleAirDock](https://raw.githubusercontent.com/Aldikiller/KopfhoererAkku/v1.7.0/assets/logo.svg)

Bisher Kopfhörer-Akku: neuer Name, neues Logo, gleiche Funktionen. Einstellungen und Gerätezuordnungen bleiben beim Installer-Update erhalten. Die bisherige Repository-Adresse bleibt für Updates gültig.

# BleAirDock

**Aktuelle Version: 1.8.0**

## Neu in 1.8.0

Kompaktes Rechtsklickmenü: Audioausgabe, Widget anzeigen/ausblenden, Einstellungen, Weitere Aktionen und Beenden. Unter Einstellungen → Bedienung liegen Audio-Schnellauswahl, Tastenkürzel, Lautstärke und Autostart. Optional: Mausrad über dem Gerätesymbol ändert dessen Lautstärke um 2 % pro Schritt. Optional: Widget bei Vollbild auf seinem Bildschirm ausblenden und danach wiederherstellen. Beide Optionen sind zunächst aus. Die vollständige Dokumentation bleibt enthalten.

## Neu in 1.7.1

Neustart ist im Rechtsklickmenü von Infobereich und Widget verfügbar. Über BleAirDock und die Update-Suche befinden sich in den Einstellungen. Beide Windows-Bluetooth-Quellen werden bei der regulären Abfrage berücksichtigt; Widget und Infobereich verwenden denselben Anzeigestand. Die kleinen Kopfhörer- und Musiknotensymbole sind klarer gestaltet. Das eingestellte Abfrageintervall bleibt erhalten.

## Neu in 1.7.0

- Standard- und Tiny-Widget: zwei anklickbare Symbole, Größe, Anordnung, Schriften, Farben und Transparenz einstellbar. Tiny zeigt Gerätenamen und Status per Mouseover; optionales Einrasten am Bildschirmrand. Widget ausblenden / anzeigen ist im Menü erreichbar; beim Ausblenden bleibt ein Tray-Symbol verfügbar.

- Warnungen je Kopfhörer mit eigener Schwelle und Pulsfarbe. Leuchtwarnung: 1–90 %, Pulsdauer 1–10 Sekunden, Stärke 10–100 % oder Dauerleuchten. Der 30-Sekunden-Test zeigt das echte Tray-Symbol. Warnpause für 30, 60 oder 120 Minuten; keine zusätzlichen Bluetooth-Abfragen.

- Drei frei definierbare Tastenkürzel: Wechseln, Kopfhörer 1 aktivieren, Kopfhörer 2 aktivieren. Strg, Alt, Umschalt und Win mit A–Z kombinierbar. Zunächst ausgeschaltet; belegte Kombinationen werden gemeldet.

- Lautstärke je Kopfhörer ist freiwillig: ersten Zielwert festlegen, danach merkt sich die App beim Verlassen eines Geräts dessen Lautstärke und stellt sie bei der Audio-Direktwahl wieder her. Stummschaltung und Mikrofon bleiben unverändert.

- Eigene PNG-/ICO-Symbole unter Namen & Anzeige → Symbol wählen. Fünf Vorlagen als SVG und PNG liegen unter docs/symbols. SVG dient als bearbeitbare Vorlage; importiert wird PNG/ICO. Tiny kann nur das Bildsymbol zeigen. Tray-Symbole werden für kleine Größen kontrastreicher dargestellt; das Widget behält die Originalfarben.

- Statusmeldungen unterscheiden Nicht verbunden, Verbindung unbekannt, Windows liefert keinen Akkustand und Abfrage fehlgeschlagen. Gespeicherte Werte werden nicht als aktuelle Messung ausgegeben.


[Aktuelle Anleitung](https://github.com/Aldikiller/KopfhoererAkku/blob/main/docs/README.de.md)

<img src="https://raw.githubusercontent.com/Aldikiller/KopfhoererAkku/main/docs/logo.png" width="96" height="96" alt="BleAirDock Logo">

Ein kleines Windows-Tool von **Aldikiller**. Es zeigt den Akkustand von bis zu zwei Bluetooth-Kopfhörern neben der Uhr, als Desktop-Widget oder in beiden Ansichten. Kostenlos, ohne Werbung und Open Source.

## Seit 1.6.1: Direktwahl im Widget

Ein Klick auf Symbol, Namen oder Prozentwert im Desktop-Widget wählt diesen Kopfhörer als Audioausgabe. Das grüne Häkchen zeigt die aktive Ausgabe, auch ohne Gerätesymbole. Ziehen verschiebt das Widget ohne Audio-Wechsel; Doppelklick öffnet nur die Einstellungen. Die Auswahl funktioniert auch bei gesperrter Position. Es gelten dieselben Zuordnungen und derselbe Schalter **Audio-Schnellauswahl** wie im Infobereich.

## Audioausgabe mit einem Klick (seit 1.6.0)

Ein Klick auf das Akkusymbol wechselt die normale Windows-Audioausgabe zu diesem Kopfhörer. Ein grüner Kreis mit weißem Häkchen zeigt die aktive Ausgabe. Eindeutig passende Geräte werden automatisch zugeordnet; sonst unter **Einstellungen → Bedienung → Audio-Schnellauswahl** auswählen. Doppelklick öffnet die Einstellungen, die Geräteübersicht bleibt per Rechtsklick erreichbar. Mikrofon und separates Kommunikationsgerät bleiben unverändert.

Akkuabfrage standardmäßig alle 30 Sekunden, einstellbar von 30 bis 300 Sekunden. Keine schnellen Zusatzabfragen oder Routine-Fortschrittsbanner. Update-Prüfung nur manuell oder optional beim Programmstart.

[Anleitung zur Direktwahl](https://github.com/Aldikiller/KopfhoererAkku/blob/main/docs/AUDIO-QUICKSTART.md)

## Download

**[Aktuelle Version herunterladen](https://github.com/Aldikiller/KopfhoererAkku/releases/latest)** – dort findest du den Installer und die portable ZIP.

Du brauchst Windows 10 ab Version 2004 (Build 19041) oder Windows 11, jeweils in 64 Bit, und .NET Framework 4.8. Die Downloads sind derzeit nicht digital signiert; Windows kann einen Warnhinweis anzeigen.

![Desktop-Widget](https://raw.githubusercontent.com/Aldikiller/KopfhoererAkku/main/docs/Widget.png)

## Sprachen

Deutsch bleibt die Standardsprache. Seit Version 1.3.0 enthält derselbe Download außerdem English, Español, Français und Українська. Unter **Einstellungen → Allgemein → Sprache / Language** wählen und speichern.

[Español – Anleitung](https://github.com/Aldikiller/KopfhoererAkku/blob/main/docs/README.es.md) · [Français – Guide](https://github.com/Aldikiller/KopfhoererAkku/blob/main/docs/README.fr.md) · [Українська – Посібник](https://github.com/Aldikiller/KopfhoererAkku/blob/main/docs/README.uk.md)

## Hilfe

- [[Installation und Bedienung|Anleitung]] – erste Schritte, Symbole und Widget einstellen.
- [[Probleme und getestete Kopfhörer|Problemloesung]] – fehlende Akkuwerte, Verbindungen und Rückmeldungen.
- [[English guide|English]] – installation, settings and troubleshooting.

## Was das Tool kann

Eigene Gerätenamen, Farben, Zeichen, Schriftarten und Batterieformen; eine Livevorschau, Akkuwarnungen und optionaler Autostart. Das Widget lässt sich in Größe, Position, Transparenz und Anordnung anpassen. Eine freiwillige Update-Prüfung führt zur GitHub-Downloadseite und ist zunächst ausgeschaltet.

Die Akkuwerte kommen von Windows. Nicht jedes Kopfhörermodell liefert passende Daten. Bisher wurden JBL Live 770NC und JLab Rewind 2 getestet.

[Fehler melden oder eine Idee vorschlagen](https://github.com/Aldikiller/KopfhoererAkku/issues) · [Quellcode](https://github.com/Aldikiller/KopfhoererAkku) · [Datenschutz](https://github.com/Aldikiller/KopfhoererAkku/blob/main/PRIVACY.md)

Es steht unter der [MIT-Lizenz](https://github.com/Aldikiller/KopfhoererAkku/blob/main/LICENSE). Gewährleistung und Haftung sind soweit gesetzlich zulässig ausgeschlossen; Einzelheiten stehen in den [Haftungshinweisen](https://github.com/Aldikiller/KopfhoererAkku/blob/main/DISCLAIMER.de.md).