## Import der Kurse aus EcoOpen
Aus dem EcoOpen wird jede Nacht ein Export aller Kurse für die Website aufbereitet und eine Datei erstellt. Diese Datei wird per FTP an die Website übermittelt und dort eingelesen. Die [Kurse](https://sfgz.ch/angebot/kurse/angebot) sind dann auf der Website ersichtlich.

Beispieldatei: [WB_Kurse.csv](https://github.com/signalwerk/sfgz/files/14972552/WB_Kurse.csv)


## Export von Anmeldungen an EcoOpen
Wenn sich jemand via Website anmeldet, so wird für jede Anmeldung eine XML-Datei geschrieben. Diese XML-Datei wird dann per FTP auf dem Webserver von EcoOpen abgeholt:

Beispieldatei: [ExportAusWebsite.xml](https://raw.githubusercontent.com/wiki/signalwerk/sfgz/eco-open/MBA_ZH_53_1707191553080.xml)
