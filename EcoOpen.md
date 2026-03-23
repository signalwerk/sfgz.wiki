




## Import der Kurse aus EcoOpen
Aus dem EcoOpen wird jede Nacht ein Export aller Kurse für die Website aufbereitet und eine Datei erstellt. Diese Datei wird per FTP an die Website übermittelt und dort eingelesen. Die [Kurse](https://sfgz.ch/angebot/kurse/angebot) sind dann auf der Website ersichtlich.

Beispieldatei: [WB_Kurse.csv](https://github.com/signalwerk/sfgz/files/14972552/WB_Kurse.csv)

Der Job welcher dies Kurs-Daten per FTP-Server hochlädt (`/html/Data/API/import/ecoopen/WB_Kurse.csv`) läuft um 00:20 Uhr (nachts).
Neos importiert die Datei um 01:00 Uhr (nachts).

```
server: sfgz.ch
user: ecoopen-kurse@sfgz.ch
password: *** (bitte Stefan Huber fragen)
```

## Export von Anmeldungen an EcoOpen
Wenn sich jemand via Website anmeldet, so wird für jede Anmeldung eine XML-Datei geschrieben. Diese XML-Datei wird dann per FTP auf dem Webserver von EcoOpen abgeholt:

Beispieldatei: [ExportAusWebsite.xml](https://raw.githubusercontent.com/wiki/signalwerk/sfgz/eco-open/MBA_ZH_53_1707191553080.xml)

Die Anmeldung über die Website wird in EcoOpen importiert. Es wird jeweils um 08:00 via FTP auf den sfgz.ch-Web-Server zugegriffen.

```
server: sfgz.ch
user: ecoopen@sfgz.ch
password: *** (bitte Stefan Huber fragen)
```

Import-File – mögliche Felder (Example):
[test.test2.xml](./eco-open/test2.xml)

## Erzeugtes XML-File
[XML-File](./eco-open/MBA_ZH_53_1707191553080.xml)

## Import in Eco Office
![Eco Office](./eco-open/ecoopen.png)
