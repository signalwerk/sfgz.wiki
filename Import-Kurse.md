Die Kurse werden über ein Schnittstelle angeliefert: 
`http://intern.sfgz.ch/wbkurscms/getxml.aspx` das Datenmodell wird von dort übernommen.

## Kurs
Jeder Kurs hat mehrere Durchführungen. 

## Durchführung
Jede Durchführung kann einer der folgenden Status-Codes annehmen:
```
Geplante Durchführung = 0 (Anmeldung immer noch möglich)
Definitiv Durchführung = 1 (Anmeldung immer noch möglich)
Kurs abgesagt = 2 (Anmeldung möglich → Teilnehmer wird manuell auf nächsten Kurs verwiesen)
Durchführung ausgebucht = 3 (Anmeldung nicht mehr möglich)
```
Wenn eine Durchführung die Property `anmerkung` (`durchfuehrungen/durchfuehrung/anmerkung` im XML) hat, muss `end`, `von`, `bis`, `veranstaltungen`, `lektionen` nicht berücksichtigt werden, da in `anmerkung` die Angaben als Freitext stehen.

