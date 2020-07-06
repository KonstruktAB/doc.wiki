**Värdetyp som parameter**
* Appnamn.P.VärdetypsId
* Exempel: Arbetsgivaravgift i app personal, id: Arbavg, namn: Personal.P.Arbavg

**Värdetyp ej som paramenter**
* Appnamn.VärdetypsId - innehåller ej beräknade värden
* Appnamn.c.VärdetypsId - innehåller beräknade värden
* Appnamn.r.VärdetypsId - innehåller referensvärden
* Appnamn.VärdetypsId.Kommentar - en kommentarvärdetyp

Om Appnamn är långt används förkortning på appnamnet, ex appnamn "Cost Allocation Within Country Internal" = CAWCI

**Beräkning i beräkningskedja**
* -Namn beräkningskedja | ordning i beräkningskedjan | "beskrivande namn på beräkning" -> ID destinationsvärdetyp
* Exempel: -Allocation from department | 2 | "Total allocated summarized per department" -> Allocated
* precalc: -Namn beräkningskedja | ordning i beräkningskedjan | "beskrivande namn på beräkning" 

**Beräkning ej i beräkningskedja**
* "beskrivande namn på beräkning" -> ID destinationsvärdetyp
* Exempel: "Social fee Acount 7510" -> Kontobelopp

**Dokumentation appar**
* Appar ska ha dokumentation i info-fliken