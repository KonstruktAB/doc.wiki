**Värdetyp som parameter**
* Appnamn.Param.VärdetypsId
* Exempel: Arbetsgivaravgift i app personal, id: Arbavg, namn: Personal.Param.Arbavg

**Värdetyp ej som paramenter**
* Appnamn.VärdetypsId - innehåller ej beräknade värden
* Appnamn.c.VärdetypsId - innehåller beräknade värden
* Appnamn.r.VärdetypsId - innehåller referensvärden
* Appnamn.VärdetypsId.Kommentar - en kommentarvärdetyp

**Beräkning i beräkningskedja**
* -Namn beräkningskedja | ordning i beräkningskedjan | "beskrivande namn på beräkning" -> ID destinationsvärdetyp
* Exempel: -Allocation from department | 2 | "Total allocated summarized per department" -> Allocated
* precalc: -Namn beräkningskedja | ordning i beräkningskedjan | "beskrivande namn på beräkning" 

**Beräkning ej i beräkningskedja**
* "beskrivande namn på beräkning" -> ID destinationsvärdetyp
* Exempel: "Social fee Acount 7510" -> Kontobelopp

**Dokumentation appar**
* Appar ska ha dokumentation i info-fliken