En gang for lenge siden ble det laget et annet 'Gubberenn Dataprogram'. Vi 
snakker om 1993, eller der omkring. Det var Jan-Erik Nordahl som programmerte 
dette som en DataEase DBase-applikasjon. 

DataEase er et såkalt 4. generasjons database-vertøy. Disse verktøyene var 
ganske populære på slutten av 1980- og starten av 1990-tallet. DataEase er
dog 'in business' forsatt (hvor fortsatt = våren 2015). 
 
Dette 'ur-Gubberenn-Dataprogrammet' kan følgelig altså forsatt benyttes, 
derfor legger jeg, i samråd med Jan-Erik, binærkodefilene ved her som ei 
tar-fil. 

DataEase koden kjører fint på en Windows XP -innstallasjon. Windows XP vil være tilgjengelig, i en eller annen form, i mange år fremover. Det er ganske sikkert.

Jeg skal nå dra deg gjennom en "tutorial", som forklarer hvordan du fortsatt kan bruke DEASE Gubb -programmet, på en 'moderne' plattform ala Linux, Mac, Windows 7, 8 , 9 , 10 ...  etc etc.

## DEASE HOWTO

###Virtualisering

Stikkordet er 'virtualisering'. Virtualisering er en fin løsningen på en rekke utfordringer rundt det å drifte datasystemer. Også når det kommer til Jan-Erik's DataEase applikasjon fra 1993. 

Jeg vil basere min løsning på [Oracle VM VirtualBox](https://www.virtualbox.org/), installert på en Linux Ubuntu 14. Både VirtualBox og Linux er 'open source', og helt kurant å laste ned fra nettet. 

På min 'VirtualBox' installerer jeg Windows XP ServicePack 3, som kanskje er litt værre å få tak i, men fortsatt fullt ut mulig for de aller fleste.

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

(VirtualBox har noe tjafs som gjør det mulig å 'mappe' opp en katalog på host-os'et. Dette vil være den enkle løsninga. Subsidiært kan du f.eks installere en eller annen git-klient og klone gds-prosjektet.)

###Konfigurer DEASE Gubb
Selve Gubb-applikasjonen ligger i C:\DEASE\GUBB derfor må du gjøre følgende:
* høyreklikk på fila C:\DEASE\DE16M.exe
* velg 'Egenskaper'
* velg flippen som heter 'Program'
* skriv 'C:\DEASE\GUBB' i feltet som heter 'Gjeldende' (Det vil typisk kun stå 'C:\DEASE' der fra før.)

Om alle gode krefter er med deg, vil du nå kunne starte applikasjonen ved å dobbelklikke på fila de16m.exe