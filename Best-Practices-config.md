# VÄRDETYPER

**Namn på värdetyp som parameter**
* Appnamn.P.VärdetypsId
* Exempel Arbetsgivaravgift i app Personal: Personal.P.Arbavg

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

Ej hårdkoda data i beräkningar, detta ska finnas i värdetyper. Ex: Arb.avgift eller brytgränser för löner

# DIMENSIONER

**Dimension Year**
* Ska använda ID 1,2,3,4 osv där 1 är innevarande år, ex. Budget 2020 -> Year=1=2020

# ÖVRIGT

* Appar ska ha dokumentation i info-fliken
* Det ska finnas uppladdat dokument hur man skapar en ny planeringsprocess i plan description