# VÄRDETYPER

**Namn på värdetyp som parameter**
* Appnamn.P.VärdetypsId
* Exempel Arbetsgivaravgift i app Personal: Personal.P.Arbavg

Olika variabler/inställningar i Konstrukt: Ex sociala avgifter, pensioner, basbelopp och brytgränser

Syfte: undvika hårdkodade värden i beräkningar/appconfigs

**Namn på värdetyp ej som paramenter**
* Appnamn.VärdetypsId - innehåller ej beräknade värden
* Appnamn.c.VärdetypsId - innehåller beräknade värden
* Appnamn.r.VärdetypsId - innehåller referensvärden
* Appnamn.VärdetypsId.Kommentar - en kommentarvärdetyp

Om Appnamn är långt används förkortning på appnamnet, ex appnamn "Cost Allocation Within Country Internal" = CAWCI

Om värdetyp ej finns i app skriv "NA" istället för Appnamn enligt ovan

# BERÄKNINGAR

**Namn på beräkning i beräkningskedja**
* -Namn beräkningskedja | ordning i beräkningskedjan | "beskrivande namn på beräkning" -> ID destinationsvärdetyp
* Exempel: -Allocation from department | 2 | "Total allocated summarized per department" -> Allocated
* precalc: -Namn beräkningskedja | ordning i beräkningskedjan | "beskrivande namn på beräkning" 

**Namn på beräkning ej i beräkningskedja**
* "beskrivande namn på beräkning" -> ID destinationsvärdetyp
* Exempel: "Social fee Acount 7510" -> Kontobelopp

**Övrigt**
* Ej hårdkoda data i beräkningar, detta ska finnas i värdetyper. Ex: Arb.avgift eller brytgränser för löner
* Alla beräkningar ska vara anpassade till taggning på Period med utfallsperioder oavsett Budget/Prognos. Det ska vara möjligt att kopiera en Budget till nästa Prognos utan att behöva göra några ändringar i beräkningar

# DIMENSIONER

**Dimension Year**
* Ska använda ID 1,2,3,4 osv där 1 är innevarande år, ex. Budget 2020 -> Year=1=2020

# APPAR
* Appar ska ha dokumentation i info-fliken
* Resultatappar ska använda taggning på period för att låsa perioder (för alla planer). Det ska vara möjligt att kopiera en Budget till nästa Prognos utan att behöva göra några ändringar i appar

# ÖVRIGT


* Det ska finnas uppladdat dokument hur man skapar en ny planeringsprocess i plan description