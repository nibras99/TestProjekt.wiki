# Design och utveckling
Här beskrivs kod och kodmoduler, förslag på ansvarsområden för utvecklare, utvecklingsramverk och organisation, implementationsstruktur och driftanvisningar för produkten. En mer noggrann beskrivning finns i ett Design-dokumentet, i en Utvecklingsplan och i ett Implementations- och driftdokument.
## Utveckling av kod
- koden utvecklas i C med ramverket ..
- koden kommenteras enligt följande ..
- namngivning av variabler, konstanter, funktioner mm enlig ..
- filer och filnamn namnges enligt följande ..
- test av kod system enligt följande, se länk
- commit och push varje dag (innan hemgång), merge till master på fredagar efter gemensamt beslut i projektgruppen.
- utvecklingsordning av kod och "release"-plan

### Ansvarsområden för utvecklare
Innan design av källkoden börjar så är det bra att funderas på hur ansvars- och arbetsfördelning mellan de olika utvecklare kan se ut. Önskan är att ha separerade kod-moduler (liten koppling mellan moduler och hög inkapsling)
som kan utvecklas och testas var för sig.

Ansvarsfördelning skall/bör utnyttja strukturen i den valda Arkitekturen men också **passa för en kommande design av koden.**

![Ansvarsfördelning 1](https://github.com/nibras99/TestProjekt/blob/main/wiki-files/Ansvar1.png)

![Ansvarsfördelning 2](https://github.com/nibras99/TestProjekt/blob/main/wiki-files/Ansvar2.png)

### Fil-beroenden
Filer (och paket) för kod är i analogi med arkitekturen (ger sårbarhet)

### Filkataloger för kod

### Implementation i driftsmiljö

### Driftsanvisningar