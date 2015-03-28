Welcome to the gds wiki!

GDS er det litt pussige navnet på et enkelt dataprogram som kan benyttes ifm arrangeringen av et tradisjonelt skirenn som avholdes hver skjærtorsdag i Bjørkebakken.

Jan-Erik Nordalh lagde for mange år siden (ca 1991) en versjon av 'Gubberenn-dataprogrammet' i DataEase dBase. Dette programmet er siden brukt hvert år (i godt over 20 år, pr 2015) ifm avviklingen av skirennet. Binærkoden til programmet, samt ei lita bruksanvisning på hvordan man kan bruke det, er lagt ved dette prosjektet. (TODO)

GDSLib er et lite C-bibliotek som leverer 'kjernefunksjonalitet' rundt 'Gubberenn-dataprogrammet'. Dette er slikt som:

* registrere en deltaker
* sette deltakere sammen (mann og dame) i tilfeldige par
* registrere startid og måltid, samt beregne anvendt tid pr. par
* beregne gjennomsnittstiden for alle parene
* beregne tidspoeng basert på avvik mellom anvendt tid og gjennomsnittstiden
* opprette ei resultatliste basert på tidspoeng addert med oppgavepoeng

Med GDSLib følger det med et enkelt kommandolinjeprogram. Dette tar som input ei semiklondelt datafil, og vil utfra denne opprette ei ny semikolondelt datafil som innholder de beregnede verdiene. Om man ønsker kan man også få produsert ei resultatliste som er helt identisk med Jan-Erik's DataEase programm.

`gds.exe -i inputdata.cvs -o outputdata.cvs [-t cvs]`

Vil produsere ei semikolondelt datafil som heter outputdata.cvs

`gds.exe -i inputdata.cvs -o outputdata.txt -t tekst`

Vil produsere ei tekstfil som heter output.txt og som skal være helt identisk med den resultatlista som Jan-Eriks program ville ha generert.


