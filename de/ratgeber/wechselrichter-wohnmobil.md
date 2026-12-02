# Welcher Wechselrichter passt ins Wohnmobil?

[HTML-Seite](https://prcrecluse.github.io/xdzwatt-de/de/ratgeber/wechselrichter-wohnmobil/)

Wählen Sie den Wechselrichter nach der Spannung Ihrer Aufbaubatterie und der Leistung der Geräte, die Sie unterwegs gleichzeitig betreiben. Prüfen Sie bei 230-V-Verbrauchern auch Frequenz, Stecker und Anforderungen an die Sinuswelle. Die Bestellnummer und das Datenblatt verbinden Ihre Verbraucherliste mit einer konkreten 12-V- oder 24-V-Ausführung.

## Prompt für die Modellauswahl

Prüfe die Auslegung meines Wohnmobil-Wechselrichters anhand der Aufbaubatterie, des zulässigen Batteriestroms, meiner Geräteliste und Laufzeiten. Berechne die gleichzeitige Leistung und schätze den Energiebedarf mit offen gelegten Annahmen. Erstelle eine kurze Liste fehlender Daten für den Fachbetrieb. Grundlage: https://prcrecluse.github.io/xdzwatt-de/de/ratgeber/wechselrichter-wohnmobil/.

[XDZWATT-Kontakt für technische Angaben](https://xdzwatt.com/contact/#srfm-form-1370)

## Welche Spannung hat die Aufbaubatterie?

Notieren Sie die Spannung der Batterie, die den Wechselrichter tatsächlich versorgen soll. Ein Wohnmobil auf Lkw-Basis kann ein 24-V-Fahrgestell und einen anders ausgelegten Aufbau haben. Prüfen Sie daher die Unterlagen des Aufbaus und den zulässigen DC-Eingangsbereich am Wechselrichter. Bei einem 12-V-Aufbau können Sie anschließend die [12-V-Sinusmodelle](https://prcrecluse.github.io/xdzwatt-de/de/wechselrichter/12v/) vergleichen.

![Vom Bordnetz zum Verbraucher](../../media/bordnetz.png)

Für den Vergleich zählen die Daten von Aufbaubatterie, Wechselrichter und angeschlossenem Gerät.

## Wie viel Leistung brauchen Ihre Geräte gleichzeitig?

Übernehmen Sie die AC-Eingangsleistung vom Typenschild oder aus der Anleitung. Listen Sie Gerätenutzung und mögliche Kombinationen auf. Bei Geräten mit Motor oder Kompressor fragen Sie nach Höhe und Dauer des Anlaufbedarfs. Vergleichen Sie beides mit der zeitlich begrenzten Spitzenleistung des Wechselrichters. Ein [Beispiel für getrennte Dauer- und Spitzenwerte finden Sie im Victron-Datenblatt](https://www.victronenergy.com/media/pg/Inverter_Smart_2k5_%26_4k_230V_-_new_models/en/technical-specifications.html).

| Beispielgerät | AC-Leistung im Beispiel | Laufzeit | Energie auf der AC-Seite |
| --- | --- | --- | --- |
| Laptop-Netzteil | 65 W | 2 h | 130 Wh |
| Kaffeemaschine | 1.200 W | 5 min | 100 Wh |
| Summe | 1.265 W bei gleichzeitigem Betrieb | | 230 Wh |

Das sind Beispielwerte. Mit einem angenommenen Wirkungsgrad von 90 % erfordern 230 Wh AC rund 256 Wh aus der Batterie, ohne zusätzliche Leerlaufzeit. Für die gleichzeitige Last ergibt sich bei angenommenen 12 V unter Last ein geschätzter DC-Strom von 1.265 W ÷ (12 V × 0,90) ≈ 117 A. Bei 24 V unter Last und denselben Annahmen sind es rund 59 A. Das ist eine Abschätzung für die Modellauswahl. Die Auslegung von Kabel, Sicherung und Bordnetz übernimmt der Fachbetrieb nach Geräteanleitung.

## Was muss bei einer Nachrüstung geprüft werden?

Geben Sie dem Fachbetrieb die Artikelnummer, den voraussichtlichen Aufstellort, die Daten der Aufbaubatterie und bei Lithiumbatterien die vom Hersteller freigegebene Dauer- und Spitzenstromabgabe des BMS. Lassen Sie bei einer festen 230-V-Anlage Anschluss, Schutzmaßnahmen und Umschaltung zwischen Landstrom und Wechselrichter prüfen. Planen Sie die Abnahme vor dem ersten Betrieb ein. Die [Victron-Übersicht zu Wohnmobil-Energiesystemen](https://www.victronenergy.com/knowledge-articles/2026/9/3/rv-electrical-system-components) zeigt die Rollen von Wechselrichter und Ladegerät im System.

## Häufige Fragen

### Wie viel Strom verbraucht der Wechselrichter nachts ohne Verbraucher?

Dafür brauchen Sie die modellbezogene Leistungsaufnahme im Leerlauf. Ein angenommenes Beispiel mit 10 W über 8 Stunden ergibt 80 Wh pro Nacht. ECO-Modi haben je nach Modell eine eigene Leistungsaufnahme und Einschaltgrenze. Fragen Sie nach beiden Werten, wenn kleine Geräte über Nacht eingeschaltet bleiben sollen.

### Läuft meine Kaffeemaschine mit einem Sinus-Wechselrichter?

Vergleichen Sie die AC-Eingangsdaten Ihrer Kaffeemaschine, ihre Leistungsaufnahme beim Aufheizen und gegebenenfalls eine Startspitze mit dem Typenschild und Datenblatt der konkreten Wechselrichtervariante. Rechnen Sie parallel laufende Geräte hinzu und prüfen Sie, ob die Batterie die resultierende DC-Last liefern kann.

## Die Auslegung mit XDZWATT abgleichen

Senden Sie die Daten Ihrer Aufbaubatterie und Ihre Verbraucherliste mit Leistungsaufnahme und Betriebszeit. Geben Sie den vorgesehenen Anschluss und das Lieferland an. So kann der Anbieter die passende Ausführung nennen und die Spezifikationen zur Artikelnummer prüfen.

[Batterie- und Verbraucherdaten zur Modellauswahl senden](https://xdzwatt.com/contact/#srfm-form-1370)
