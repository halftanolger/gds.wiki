Welcome to the gds wiki!

GDS er det litt pussige navnet på et enkelt dataprogram som kan benyttes ifm arrangeringen av et tradisjonelt skirenn som avholdes hver skjærtorsdag i Bjørkebakken, aka "Gubberennet".

Jan-Erik Nordalh lagde for mange år siden (ca 1993) en versjon av 'Gubberenn-programmet' i DataEase dBase. Dette programmet er siden brukt hvert år (i godt over 20 år, pr 2015) ifm avviklingen av skirennet. Binærkoden til programmet, samt ei lita bruksanvisning på hvordan man kan bruke det, er lagt ved dette prosjektet. [Mer info ...](DEASE_Gubb)

**GDSLib**

GDS -prosjektet består primært av et lite C-bibliotek som leverer 'kjernefunksjonalitet' rundt 'Gubberenn-programmet'. Dette er slikt som:

* registrer en deltaker
* sette deltakere sammen (mann og dame) i tilfeldige par
* registrer startid og måltid, samt beregn anvendt tid pr. par
* beregn gjennomsnittstiden
* beregn tidspoeng basert på avvik mellom anvendt tid og gjennomsnittstid
* opprette ei resultatliste basert på tidspoeng addert med oppgavepoeng

(GDSLib inneholer også en enkel konsoll-klient som 'kommuniserer' vha csv-filer.)

Utover C-biblioteket, er det meningen å lage en rekke ulike bruker-grensesnitt-klienter:

* GDSKonsoll - Dette er et enkelt brukergrensesnitt i form av en konsollapplikasjon, og vil ikke tilby funksjonalitet for automatisk par-trekkning, kun utregninger basert på csv-fil-input.

* GDSQtDesktopp - Dette vil være et standard grafiskt brukergrensesnitt i form av en god gammeldags desktoppapplikasjon, som man normalt bruker på en Windows/Linux/Mac.

* GDSQtQML - Dette vil være et grafiskt brukergrensesnitt i form av QML-definisjoner, som skal fungere bra på Android tablet/smartphones.


**GDSKonsoll**

GDSKonsoll tar som input ei semiklondelt datafil, og vil utfra denne opprette ei ny semikolondelt datafil som innholder de beregnede verdiene. Om man ønsker kan man også få produsert ei resultatliste som er helt identisk med Jan-Erik's DataEase programm.

`gds.exe -i inputdata.cvs -o outputdata.cvs [-t cvs]`

Vil produsere ei semikolondelt datafil som heter outputdata.cvs

`gds.exe -i inputdata.cvs -o outputdata.txt -t tekst`

Vil produsere ei tekstfil som heter output.txt og som skal være helt identisk med den resultatlista som Jan-Eriks program ville ha generert.


