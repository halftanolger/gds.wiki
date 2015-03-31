Det er fullt mulig å fortsatt bruke Jan-Erik's programm fra 1993. 

På mange måter mener jeg at man fortsatt bør gjøre det. Det har sin sjarm. 

DataEase koden kjører fint på en Windows XP -innstallasjon. Windows XP vil være tilgjengelig, i en eller annen form, i mange år fremover. Det er ganske sikkert.

Jeg skal nå dra deg gjennom en "tutorial", som forklarer hvordan dette kan gjøres.

## DEASE HOWTO

###Virtualisering

Stikkordet er 'virtualisering'. Virtualisering er en fin løsningen på en rekke utfordringer rundt det å drifte datasystemer. Også når det kommer til Jan-Erik's DataEase applikasjon fra 1993. 

Jeg vil basere min løsning på [Oracle VM VirtualBox](https://www.virtualbox.org/), installert på en Linux Ubuntu 14. Både VirtualBox og Linux er 'open source', og helt kurant å laste ned fra nettet. 

På min 'VirtualBox' installerer jeg Windows XP ServicePack 3, som kanskje er litt værre å få tak i, mer fortsatt fullt ut mulig for de aller fleste.

###Få tak i koden

Den neste utfordringen blir å flytte DataEase-programmet over på denne nye virtuelle datamaskinen.

Selve koden ligger i ei tar-fil på dette gds-git-hub-prosjektet: GDPLib/dease/dease.tar (etter avtale med Jan-Erik Nordahl :-))

Pakk ut dease.tar på en egnet plass, f.eks:

    cd GDPLib/dease/

    mkdir tmp

    cp dease.tar tmp/

    cd tmp

    tar -xvf dease.tar
 
Du vil nå ha fått opprettet en under-katalog som heter 'DEASE'. 
Denne katalogen skal kopieres over på den virtuelle XP -installasjonen.
Der skal den ligge på C:\DEASE 

