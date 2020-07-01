**Om värdetyp är parameter**
* Appnamn.Param.VärdetypsId
* Exempel: Arbetsgivaravgift i app personal, id: Arbavg, namn: Personal.Param.Arbavg

**Om värdetyp inte är paramenter**
* Appnamn.VärdetypsId - innehåller ej beräknade värden
* Appnamn.c.VärdetypsId - innehåller beräknade värden
* Appnamn.r.VärdetypsId - innehåller referensvärden
* Appnamn.VärdetypsId.Kommentar - en kommentarvärdetyp
* NoApp.VärdetypsId - VT finns inte i app

**Beräkningar**
* -Namn beräkningskedja | ordning i beräkningskedjan | "beskrivande namn på beräkning" -> ID destinationsvärdetyp
* Exempel: -Allocation from department | 2 | "Total allocated summarized per department" -> Allocated
* precalc: -Namn beräkningskedja | ordning i beräkningskedjan | "beskrivande namn på beräkning" 

**Beräkning ej i beräkningskedja**
* "beskrivande namn på beräkning" -> ID destinationsvärdetyp
* Exempel: "Social fee" -> SocialaKostnader