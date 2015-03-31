Det er fullt mulig å bruke Jan-Erik's programm fra 1993. 

På mange måter mener jeg at man fortsatt skal gjøre det, siden det har sin sjarm. 

DataEase koden kjører fint på en Windows XP innstallasjon, og XP vil være tilgjengelig i en eller anne form i mange år fremover. Det er ganske sikkert (våren 2015). 

Jeg skal nå dra deg gjennom en "tutorial", som forklarer deg hvordan du gjøre dette.

###Virtualisering

Stikkordet er 'virtualisering'. Dette har etterhvert blir løsning på en rekke utfordringer rundt det å drifte datasystemer. Også Jan-Erik's DataEase applikasjon fra 1993. Jeg vil basere min løsning på [Oracle VM VirtualBox](https://www.virtualbox.org/) , som jeg installerer på en Linux Ubuntu 14.04 box. 

På denne installerer jeg Windows XP ServicePack 3. Den første versjonen av XP og den siste, er to forskjellige ting, derfor; Windows XP ServicePack 3. Intet mindre!

###Få tak i koden

Den neste utfordringen blir å flytte DataEase-programmet til Jan-Erik, over på denne nye virtuelle datamaskinen.

Selve koden ligger i ei tar-fil på dette gds-git-hub-prosjektet: GDPLib/dease/dease.tar

Pakk ut denne tar-fila på en egnet plass, f.eks:

    cd GDPLib/dease/

    mkdir tmp

    cp dease.tar tmp/

    cd tmp

    tar -xvf dease.tar
 
Du vil nå få opprettet en katalog som heter 'DEASE'. 

Denne katalogen skal nå kopieres over på den virtuelle XP -installasjonen.

Der skal den ligge på C:\DEASE 

