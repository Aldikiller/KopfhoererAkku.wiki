# Installation und Bedienung

[[Startseite|Home]] · [[Problemlösung|Problemloesung]] · [[English|English]]

## Neu in 1.6.1: Direktwahl im Widget

Ein Klick auf Symbol, Namen oder Prozentwert im Desktop-Widget wählt diesen Kopfhörer als Audioausgabe. Das grüne Häkchen zeigt die aktive Ausgabe, auch ohne Gerätesymbole. Ziehen verschiebt das Widget ohne Audio-Wechsel; Doppelklick öffnet nur die Einstellungen. Die Auswahl funktioniert auch bei gesperrter Position. Es gelten dieselben Zuordnungen und derselbe Schalter **Audio-Schnellauswahl** wie im Infobereich.


## Installieren und Geräte auswählen

1. Auf der [Downloadseite](https://github.com/Aldikiller/KopfhoererAkku/releases/latest) den Installer oder die portable ZIP laden.
2. Den Installer starten oder die ZIP vollständig in einen eigenen Ordner entpacken und das Tool starten.
3. Kopfhörer einschalten und mit Windows verbinden.
4. Im Tool bis zu zwei Geräte auswählen und **Übernehmen** anklicken. Taucht ein Gerät mehrfach auf, den Eintrag mit Akkustand nehmen.
5. Fehlen die Symbole neben der Uhr, im ausgeblendeten Infobereich unter **^** nachsehen und die Symbole herausziehen.

Der Installer hat den Autostart vorausgewählt. Er lässt sich später im Rechtsklick-Menü ein- und ausschalten.

![Geräte und Einstellungen](https://raw.githubusercontent.com/Aldikiller/KopfhoererAkku/main/docs/Einstellungen.png)

## Neu in 1.6.0: Audio-Direktwahl

Ein Klick auf das Akkusymbol wechselt die normale Windows-Audioausgabe zu diesem Kopfhörer. Der grüne Kreis mit weißem Häkchen zeigt die aktive Ausgabe. Eindeutige Geräte werden automatisch zugeordnet. Falls das nicht möglich ist: Rechtsklick → **Audio-Schnellauswahl**, Ausgang je Kopfhörer wählen und speichern. Eigene Zuordnungen bleiben erhalten. Dort lässt sich die Direktwahl auch ausschalten; dann öffnet ein Klick wieder die Übersicht.

Doppelklick öffnet die Einstellungen. Die Geräteübersicht ist per Rechtsklick erreichbar. Mikrofon und separates Kommunikationsgerät bleiben unverändert; Apps mit eigener fester Ausgabe können diese behalten.

Akkuabfrage standardmäßig alle 30 Sekunden, einstellbar 30–300 Sekunden. Keine schnellen Zusatzabfragen oder Routine-Fortschrittsmeldungen. Windows kann Akkuwerte zwischenspeichern; die Abfragezeit bestätigt keine neue Messung am Kopfhörer.

## Symbole einstellen

Ein Doppelklick auf ein Symbol öffnet die Einstellungen. Beim Darüberfahren mit der Maus werden Gerätename, Akkustand und Abfragealter angezeigt. Ein Rechtsklick öffnet das Menü.

Die Einstellungen starten in der einfachen Ansicht. Für die folgenden Detailregler oben **Erweiterte Einstellungen** aktivieren. Noch nicht gespeicherte Änderungen bleiben beim Umschalten erhalten.

Unter **Namen & Anzeige** kannst du die beiden Kopfhörer benennen und Farbe und Zeichen wählen. Zur Wahl stehen unter anderem Kopfhörer, Musiknote, Lautsprecher oder ein eigener Buchstabe. Der Name in Windows bleibt dabei unverändert. Als Anzeige gibt es eine Batterie mit Zahl oder nur eine Zahl mit Zeichen.

Unter **Schrift & Batterie** lassen sich Schriftart, Schriftgröße, Schriftfarbe, Batterierundung, Rahmenstärke, Breite und Höhe ändern. Die äußere Größe der Symbole neben der Uhr legt Windows fest.

Die Livevorschau zeigt Änderungen auf hellem und dunklem Hintergrund. Du kannst echte Akkuwerte oder einen Beispielwert verwenden. **Speichern** übernimmt die Änderungen.

![Livevorschau](https://raw.githubusercontent.com/Aldikiller/KopfhoererAkku/main/docs/Livevorschau.png)

## Desktop-Widget

Unter **Anzeige & Widget** wählst du Infobereich, Widget oder beides. Weitere Optionen erreichst du durch Scrollen.

Größe, Position, Gesamtdeckkraft, Hintergrunddeckkraft, Farben, Schriftgrößen, Rahmen, Rundung, Abstände und Anordnung lassen sich anpassen. Namen, Status und Zeichen können einzeln ausgeblendet werden.

Für einen transparenten Hintergrund **Hintergrund-Deckkraft auf 0** und **Rahmenstärke auf 0** setzen. Die Gesamtdeckkraft wirkt auch auf Schrift und Symbole.

Mit gedrückter linker Maustaste verschieben. Die Position wird gespeichert. Doppelklick öffnet die Einstellungen, Rechtsklick das Menü. Bei Bedarf die Position sperren oder **Immer im Vordergrund** ausschalten.

![Widget-Einstellungen](https://raw.githubusercontent.com/Aldikiller/KopfhoererAkku/main/docs/Widget-Einstellungen.png)

## Warnungen, Sprache und Updates

Unter **Allgemein** stellst du Akkuwarnung und Abfrageintervall ein. **Test** probiert die Windows-Benachrichtigung aus. Warnungen erscheinen nur bei bestätigter Verbindung; Windows kann sie bei „Nicht stören“ unterdrücken.

Die Sprache wechselst du unter **Allgemein → Sprache / Language**. **Deutsch, English, Español, Français oder Українська** wählen und **Speichern** anklicken. Die Auswahl bleibt erhalten.

Unter **Updates** kannst du nach Versionen suchen. Die automatische Prüfung beim Programmstart ist freiwillig und zunächst ausgeschaltet. Updates werden nicht automatisch installiert. Bei einer Prüfung erhält GitHub die IP-Adresse und Programmversion, aber keine Gerätenamen oder Akkuwerte.

## Deinstallieren

Die installierte Version unter **Windows-Einstellungen → Apps** entfernen. Einstellungen bleiben in `%LOCALAPPDATA%\KopfhoererAkku` erhalten.

Bei der portablen Version zuerst den Autostart ausschalten, das Programm beenden und dann den entpackten Ordner löschen.