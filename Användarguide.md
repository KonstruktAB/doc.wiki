# Konstrukt 
Det här dokumentet beskriver hur en användare navigerar i Konstrukt och är tänkt att fungera som en användarguide för nya användare. Strukturen av det här dokumentet kommer baseras på ett användarperspektiv där användaren utgår från översiktssidan med tillhörande menyer och funktioner, för att sedan navigera inuti en app.

Översiktssidan är den första sidan som en användare möter efter att ha loggat in och den kan se olika ut från användare till användare, huvudsakligen beroende på vilka appar användaren har tillgång till. I figuren nedan presenteras ett exempel på en översiktssida med olika komponenter markerade och namngivna. Headern med Navigationsmeny, Aviseringar, Inställningar och "Logga ut" visas alltid, oavsett vilken sida som användaren besöker. 


![Översiktssida](https://cloud.githubusercontent.com/assets/12063200/21003713/2bc366d2-bd2d-11e6-9fa1-2f65650e9546.png)

## 1. Navigationsmeny
Genom att klicka på ikonen för navigationsmenyn visas en "minivy" av översiktssidan, se figur nedan. Då den här menyn alltid är tillgänglig ger den användaren möjlighet att navigera mellan planer och appar utan att behöva återvända till översiktssidan. 


![Navigationsmeny](https://cloud.githubusercontent.com/assets/12063200/21004295/d75523b2-bd2f-11e6-98d4-6e39ed1e1cab.png)

## 2. Notifiering 
En användare får en ny notifiering vid händelser som angår användaren, exempel på sådana händelser skulle kunna vara ett nytt chattmeddelande, en ny kommentar inuti en app, en underliggande användare har skickat in en app etc. Ikonen för notifieringar, ringklockan, är ifylld när det finns en ny notifiering och vid sidan av ringklockan visas en siffra som presenterar antalet nya notifieringar. När användaren klickar på ringklockan visas notifieringshistoriken, där de nya notifieringarna är markerade med blåa punkter. När användaren klickar på en notifiering dirigeras användaren till sidan med den aktuella händelsen. 

![Aviseringar](https://cloud.githubusercontent.com/assets/12063200/21004337/0dd1c1de-bd30-11e6-8154-aa31aa4d0726.png)

## 3. Inställningar
I menyn för inställningar är det möjligt att ställa in språk, vidare har användare med administrationsrättigheter en knapp som leder dem till administrationsvyn. I figuren nedan finns det också en knapp för "Hjälp", men den funktionen är inte implementerad i den här versionen av Konstrukt.

![Inställningar](https://cloud.githubusercontent.com/assets/12063200/21005273/6b579aa0-bd34-11e6-9205-5adcc7d292d7.png)

## 4. Logga ut
I det övre högra hörnet på översiktssidan finns namnet på den inloggade användaren presenterat. Ett klick på namnet gör att en ruta dyker upp med möjligheten att logga ut, se figur nedan. Användare som är administratörer kan i denna ruta även välja att emulera som en annan användare. 

![Logga ut](https://cloud.githubusercontent.com/assets/12063200/21004468/c8537fac-bd30-11e6-873a-1869ee4fa9eb.png)

## 5. Lista över planer
En användare kan ha tillgång till flertalet planer innehållande olika applikationer. Listan över planer gör det möjligt för användaren att navigera mellan de olika planerna, se figuren nedan.

![Lista över planer](https://cloud.githubusercontent.com/assets/12063200/21004471/cc9e0d3e-bd30-11e6-91ed-0accccc2aeba.png)

## 6. App
Samtliga användare har åtminstone en app som visas på deras översiktssida. Appar är, beroende på deras status, märkta med en av följande etiketter: Ej påbörjad, Pågående, Inskickad, Godkänd eller Underkänd. Alla appar förutom de med etikett Godkänd är grupperade under sektionen "Mina pågående appar" på översiktssidan, medan de applikationer med etikett Godkänd är placerade under "Mina klara appar". Etiketterna har följande innebörd:

* Ej påbörjad - Ingen data har matats in eller ändrats i appen av användaren. 
* Pågående - Data har matats in av användaren och arbetet i appen är pågående.
* Inskickad - Appen har skickats in av användaren till sin godkännare och väntar nu på respons från denne. I det här läget är data är endast läsbart för användaren medan godkännaren har möjlighet att editera. 
* Godkänd - Appen har skickats in av användaren och blivit godkänd av godkännaren. I det här läget är data är endast läsbart för användaren medan godkännaren har möjlighet att editera. 
* Underkänd - Appen har skickats in av användaren och blivit underkänd av godkännaren. I det här läget är data återigen editerbart för användaren medan godkännaren endast har läsrättigheter. Efter att användaren har editerat data kommer appen byta etikett från Underkänd till Pågående. 

Klickar användaren på en app kommer den appen öppnas. Ett exempel på hur en app kan se ut med tillhörande data och funktioner presenteras i figuren nedan.

![App](https://cloud.githubusercontent.com/assets/12063200/21004481/d9b52340-bd30-11e6-9615-98885c5f45c9.png)

### 6.1 Ångra
Knappen Ångra gör så att användaren kan ångra sina nyligen gjorda ändringar i datacellerna, men endast fram till sidan senast uppdaterades eller senaste publicering/återställning av data gjordes (Publicering och Återställa kommer förklaras i sektion 6.2-6.3). Ångra-knappen är inte tillgänglig när användaren öppnar en app men blir det så fort en ändring i en datacell har gjorts.

### 6.2 Publicera
Publicera data är något som en användare gör när han eller hon vill dela med sig av uppdaterad data med sin godkännare. En godkännare har alltid möjlighet att se, inte editera, data som tillhör en underliggande användare (detta förklaras i sektion 6.13), men datan som godkännaren har möjlighet att se är inte kontinuerligt uppdaterad med de senaste ändringarna gjorda av den underliggande användaren. En ändring gjord av en användare är endast synlig för den användaren fram till det att han eller hon bestämmer sig för att publicera sin data, ändringen i datan blir då synlig för godkännaren. 

Situationen kan också vara omvänd om appen är inskickad. Eftersom godkännaren har möjlighet att göra ändringar i underliggande användares data när appen är inskickad, så kan godkännaren publicera dessa ändringar för att göra dem synliga för den underliggande användaren. 

Publicering av data tar generellt några sekunder att färdigställa efter att användaren har klickat på knappen, under den här tiden är knapparna för publicering och återställning otillgängliga. Genom att föra muspekaren över publiceringsknappen kan användaren se om publiceringsprocessen är klar eller inte.

### 6.3 Återställa
Ett klick på knappen Återställa gör att datan återställs till den senast publicerade. Knappen är otillgänglig om inga ändringar har gjorts sedan senaste publiceringen, den är också otillgänglig under publiceringsprocessen. 

### 6.4 Ladda om
Syftet med Ladda om är att en godkännare som tittar på underliggandes data alltid ska kunna se den data som senast är publicerad. Knappen Ladda om blir tillgänglig för godkännare när en underliggande användare publicerar data, det indikerar att datan som presenteras är inte den senast uppdaterade. Klickar godkännaren på Ladda om -knappen kommer den presenterade datan uppdateras enligt ändringar publicerade av den underliggande användaren. Den här Ladda om -funktionen görs automatiskt om en publicering görs när godkännaren inte är i appen, med andra ord är underliggande användares data alltid uppdaterad (enligt senaste publicering) när en godkännare öppnar en app.

### 6.5 Dimension
Uttrycket dimension kan referera till nästan vad som helst beroende på vad appen innehåller, exempel kan vara Anställd, Butik, Skola etc. Den här menyn tillåter en användare att exempelvis lägga till en ny anställd i en app för personalbudgetering, en ny butik i en app för försäljning etc. Förutom att lägga till finns det också möjlighet att flytta eller ta bort, see figur nedan. Flytta skulle kunna innebära att flytta en anställd mellan två verksamheter. 

![Dimension](https://cloud.githubusercontent.com/assets/12063200/21004660/cf2c88fe-bd31-11e6-9494-af211f779e39.png)

### 6.6 Referens
När en användare arbetar med data i en app kan det vara önskvärt att ha referensdata presenterat intill, som föregående års data eller liknande. I meny Referens finns det möjlighet att välja vilket referensdata som ska presenteras, som "Budget 2016" eller "Utfall 2016".

### 6.7 Visa referens per månad
Visa referens per månad är inte användbar i alla appar, det krävs att datan som presenteras är fördelad över månader. Syftet med den här knappen är att välja om referens för varje månad ska visas eller ej.

### 6.8 Filter
Ett klick på Filter-knappen resulterar i att en eller flera listor relaterade till datan i appen visas. Listorna presenterar dimensioner och värden som det är möjligt att filtrera datan på. Ett exempel på en dimension att filtrera data på kan vara verksamhet verksamhet, där en användare i en app för personalbudgetering exempelvis vill se anställda i en specifik verksamhet. 

Som det går att se i figuren nedan finns det vita såväl som grå rader i listorna. Med antagandet att inget filter har applicerats och att inga underliggandes data visas så representerar de vita raderna data som tillhör användaren, medan de gråa raderna representerar data som tillhör underliggande användare. I figuren nedan skulle det innebära att användaren är ansvarig för verksamhet "1311 - Central administration" och "13112 - Serviceprojektet", medan övriga listade verksamheter tillhör underliggande användare. Mer generellt så representerar de vita raderna data som visas i appen just nu, medan de gråa raderna representerar data som är tillgänglig att se men som inte visas just nu. 

Det är möjligt att välja vita såväl som gråa rader vid filtrering. Valet av filter bekräftas genom att klicka på den gröna bocken som dyker upp nedanför listan eller genom att klicka på det skuggade området vid sidan av listorna. 

![Filter](https://cloud.githubusercontent.com/assets/12063200/21004809/88532fb8-bd32-11e6-99b1-262d1546445e.png)

### 6.9 Rensa filter
Knappen Rensa filter tar bort valda filter men behåller underliggande användares data (om någon), vilket innebär att underliggande användares data kan fortfarande visas. 
 
### 6.10 Information
Status, Godkännare, Senast ändrad, Senast publicerad och Komponenter är presenterade i informationsfliken, se figur nedan. Möjlig status för app är Ej påbörjad, Pågående, Inskickad, Godkänd och Underkänd (mer information om olika status finns i introduktionen av sektion 6). Godkännare syftar på den användare som godkänner appen, Senast ändrad och Senast publicerad refererar till tidpunkter som appen senast var ändrad respektive publicerad. Komponenter är i det här avseendet olika vyer i en app, till exempel i en app för personalbudgetering kan det finnas en komponent (vy) där användaren ska mata in månadslöner och en annan vy där semesterersättningar ska budgeteras. 

![Information](https://cloud.githubusercontent.com/assets/12063200/21004876/de069d64-bd32-11e6-9fd1-380beaa21ec7.png)

### 6.11 Kommentarer
Användare har möjlighet att skriva en kommentar inuti en app som samtliga användare med tillgång till den appen kan se, det kan göras i kommentarsfliken som visas i figuren nedan. En kommentar kan gälla en generell fråga som berör samtliga användare i appen, exempelvis vad en specifik kostnadspost är tänkt att innehålla. När en ny kommentar har skrivits får samtliga användare med tillgång till appen en avisering, förutom den användare som skrev kommentaren. Det är möjligt att svara direkt under en kommentar genom att "kommentera på kommentaren", vidare går det också radera sin egen kommentar så länge ingen annan har svarat på kommentaren. 

![Kommentarer](https://cloud.githubusercontent.com/assets/12063200/21004881/e423c0c8-bd32-11e6-9b65-7f1c09b154ed.png)

### 6.12 Min process
I fliken för Min process kan användaren kommunicera med sin godkännare, det finns chatt och möjlighet att skicka in app för godkännande. En användare skickar in sin app när han eller hon är klar och vill ha den godkänd av överliggande användare (godkännare). När appen skickas in sker även en publicering för att se till att det är den senaste datan som skickas in. Användaren skickar in appen genom att klicka på bocken ovanför chatten i fliken för Min process, efter det dyker en ruta upp där användaren får bekräfta att appen ska skickas in samt möjlighet att skicka med ett meddelande till godkännaren. Direkt efter att inskicket har gjorts guidas användaren till översiktssidan och appen kommer vara otillgänglig tills inskicket har processats, vilket kan ta upp till en minut. För att skicka in en app krävs det att underliggande användares data är inskickat och godkänt. Se fliken för Min process i figuren nedan.

![Min process](https://cloud.githubusercontent.com/assets/12063200/21004887/e90ce740-bd32-11e6-80ae-5b17e2c8912e.png)

### 6.13 Underliggande
I fliken för Underliggande användare finns tre huvudfunktioner: chatta med underliggande användare, godkänna/underkänna inskickade appar och bestämma vems data som ska visas. För att komma åt chattfunktionen klickar användaren på namnet på den underliggande användaren som ämnas att skriva till. Godkänna en app görs genom att klicka på bocken och underkänna en app görs genom att klicka på krysset, båda är placerade ovanför chatten som går att se i figuren nedan.

Vid sidan av namnen på de underliggande användarna finns boxar där det går att välja vems data som ska visas i rutnätet (gridet). Underliggande användares data går endast att se, inte editera, givet att den underliggande användaren inte har skickat in appen. Det går också att välja att inte se sin egen data genom att bocka ur Visa mina siffror.

![Underliggande](https://cloud.githubusercontent.com/assets/12063200/21004891/ee72e0ae-bd32-11e6-967d-a8a12b3c6056.png)

### 6.14 Lista över komponenter
En app kan ha flera komponenter (vyer) med separata rutnät (grid), exempelvis kan en app för personalbudgetering a komponenter som lön, semesterdagar, pensionskostnader etc. I komponentlistan är det möjligt att navigera mellan olika komponenter i appen.

### 6.15 Rutnät (grid)
Rutnätet är området där data presenteras och där användaren förväntas mata in data. En blå linje i toppen på en kolumn indikerar att användaren förväntas mata in data i den kolumnen, de cellerna är vita. Grå celler å andra sidan går inte att mata in data i, de kan innehålla referensvärden eller värden som räknats fram utifrån värden i andra celler. Utöver färgen på cellerna är även värdena i cellerna färgsatta i en av följande tre färger: blå, svart eller orange. Blåa värden indikerar att värdet endast är ett förslagsvärde som inte har editerats av användaren, medan svarta värden har blivit editerade av användaren. Orangea värden indikerar att värdet är ett resultat av en beräkning och är därför ej editerbar. 

Vissa celler kan innehålla en aggregering av andra celler i rutnätet, men i kontrast till beräknade celler kan aggregerade celler vara editerbara. Ett exempel på en kolumn med aggregerade värden kan vara en kolumn som presenterar värden för ett helt år, vilket är en aggregering av kolumnerna för varje månad. Om användaren ändrar i en aggregerad cell kommer underliggande celler påverkas, hur de påverkas beror på inställningar men ett sätt kan vara att de följer existerande distribution av värden. 

Beroende på inställningar kan det också vara möjligt att lämna en kommentar på specifika celler, men dessa celler kan inte vara aggregerade eller beräknade. Celler som det är möjligt att kommentera på är gråa i det övre högre hörnet, och när en sådan cell markeras visas en blå kommentarsikon bredvid cellen. Genom att klicka på kommentarsikonen kan användaren läsa, ändra eller skapa en kommentar. Cellkommentarer inkluderas när användaren publicerar data, så godkännaren kan då se dessa kommentarer. 

Rutnätet har support för följande kortkommandon:

![Short Commands](https://cloud.githubusercontent.com/assets/12063200/21005047/95a1aef0-bd33-11e6-9c54-f6826b9a4807.png)

## 7. Inspektera
Funktionen Inspektera tillåter användaren att följa upp och inspektera data i tillhörande QlikView-app.

## 8. Uppdatera
Funktionen Uppdatera uppdaterar översiktssidan med aktuell information.
 
## 9. Sortera
Funktionen Sortera möjliggör sortering i alfabetisk ordning, antingen från A-Z eller Z-A.

## 10. Sök
Sökfältet på översiktssidan gör det möjligt för användaren att söka efter specifika appar genom att skriva en del av appens namn, endast appar som uppfyller sökkriteriet kommer då visas på översiktssidan.





