# VÄRDETYPER

Värdetyper ska ha beskrivningar

**Namn på värdetyp ej som parameter**
* Appnamn.Beskrivande namn - innehåller ej beräknade värden
* Appnamn.C.Beskrivande namn - innehåller beräknade värden
* Appnamn.R.Beskrivande namn - innehåller referensvärden, referens inläst i plandata
* Appnamn.CMNT.Beskrivande namn - en kommentarvärdetyp
* Appnamn.Beskrivande namn (S) - en värdetyp som synkas
* NA.Beskrivande namn - Om värdetyp ej finns i app skriv "NA" istället för Appnamn

Om Appnamn är långt används förkortning på appnamnet, ex appnamn "Cost Allocation Within Country Internal" = CAWCI

**Namn på värdetyp som parameter**
* Appnamn.P.Beskrivande namn
* Exempel Arbetsgivaravgift i app Personal: Personal.P.Arbavg

Olika variabler/inställningar i Konstrukt: Ex sociala avgifter, pensioner, basbelopp och brytgränser

Syfte: undvika hårdkodade värden i beräkningar/appconfigs

# BERÄKNINGAR

**Namn på beräkning i beräkningskedja**
* -Namn beräkningskedja | ordning i beräkningskedjan | beskrivande namn på beräkning -> ID destinationsvärdetyp
* Exempel: -Allocation from department | 2 | Total allocated summarized per department -> Allocated
* precalc: -Namn beräkningskedja | ordning i beräkningskedjan | beskrivande namn på beräkning

Använd bindestreck (-) för att kunna söka fram beräkningar i en beräkningskedja utan att få med övriga beräkningar

**Namn på beräkning ej i beräkningskedja**
* beskrivande namn på beräkning -> ID destinationsvärdetyp
* Exempel: Social fee Acount 7510 -> Kontobelopp

**Övrigt**
* Ej hårdkoda data i beräkningar, detta ska finnas i värdetyper. Ex: Arb.avgift eller brytgränser för löner
* Alla beräkningar ska vara anpassade till taggning på Period med utfallsperioder oavsett Budget/Prognos. Det ska vara möjligt att kopiera en Budget till nästa Prognos utan att behöva göra några ändringar i beräkningar
* Beräkningar ska __INTE__ behöva konfigureras om mellan planer (Ex. på grund av Tidsdimensioner)

# DIMENSIONER

Dimensioner ska ha beskrivning om det inte är tydligt vad det återspeglar, om de inte ingår i standarddimensioner

* Standarddimensioner: 
1. Account/Konto
2. Period (Inom aktuellt år eller YearMonth - används vid löpande planering ex rullande prognos som går över kalenderår, utred om Year/Period eller YearMonth är bäst)
2. Employee/Anstalld
3. Year/Ar (Ska använda ID 1,2,3,4 osv där 1 är innevarande år, ex. Budget 2020 -> Year=1=2020, 0 är föregående år. Alla referenser läses in med Year=1 oavsett vilket år de avser. Det måste gå att kopiera planer utan att behöva konfigurera om Year dimensionen i appar/beräkningar)
4. CostCenter/Kst
5. Project/Projekt

Kan bortse för att matcha kundens interna språk/domän

Att utreda: Hur göra med dimensioner när det inte finns en tydlig access-struktur. Tex anställda och anställda och vilket bolag de jobbar på. Finns ingen annan tydlig kst-dimension så kanske inte tag lämpar sig pga att det blir svårt att styra access på anställd enbart. 

# DIMTAG
* När använda dimtag istället för dimension: 
1. Inte varierar över tid (Ex konto byter inte kontogrupp senare del av året, eller konto behöver inte uppdatera kontogrupp flera ggr under processen)
2. Tydlig tillhörighet (Ex: Konto har ALLTID en viss kontogrupp, en aktivitet har ALLTID samma kategori etc)
3. Undvika redundans i data (Relaterar till punkt 2)
4. Minimerar underhåll

Notera att redundans kan behövas för att underlätta access om det inte finns någon tydlig access-styrande entitet förutom "taggen".

# APPAR
* Appar ska ha dokumentation i info-fliken
* Resultatappar ska använda taggning på period för att låsa perioder (för alla planer). Det ska vara möjligt att kopiera en Budget till nästa Prognos utan att behöva göra några ändringar i appar

# ANLÄGGNINGSAPPAR
- Anskaffningsdatum som dimension
- Gruppering på anl.id med dimtag AvskrKonto och Ek.livslängd
- Summeringsflik för avskrivningar sist i appen (Befintligt register + Nya investeringar + Samman
ställning avskrivningar)
- Utgå från planmässig avskrivning med slutdatum
        - Lösning med kontroll av restvärde blir ett tillägg


# ÖVRIGT


* Det ska finnas uppladdat dokument hur man skapar en ny planeringsprocess i plan description