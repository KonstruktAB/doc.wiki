# Konstrukt 
Det här dokumentet beskriver hur en användare navigerar i Konstrukt och är tänkt att fungera som en användarguide för nya användare. Strukturen av det här dokumentet kommer baseras på ett användarperspektiv där användaren utgår från översiktssidan med tillhörande menyer och funktioner, för att sedan navigera inuti en app.

Översiktssidan är den första sidan som en användare möter efter att ha loggat in och kan se olika ut från användare till användare, huvudsakligen beroende på vilka appar användaren har tillgång till. I figuren nedan presenteras ett exempel på en översiktssida med olika komponenter markerade och namngivna. Headern med Navigationsmeny, Aviseringar, Inställningar och "Logga ut" visas alltid, oavsett vilken sida som användaren besöker. 


**BILD 1**

## 1. Navigationsmeny
Genom att klicka på ikonen för navigationsmenyn visas en "minivy" av översiktssidan, se figur nedan. Då den här menyn alltid är tillgänglig ger den användaren möjlighet att navigera mellan planer och appar utan att behöva återvända till översiktssidan. 


**BILD 2**

## 2. Aviseringar 
En användare får en ny avisering vid händelser som angår användaren, exempel på sådana händelser skulle kunna vara ett nytt chattmeddelande, en ny kommentar inuti en app, en underliggande användare har skickat in en app etc. Ikonen för aviseringar, ringklockan, är ifylld när det finns en ny avisering och vid sidan av ringklockan visas ett nummer som presenterar antalet nya aviseringar. När användaren klickar på ringklockan visas aviseringshistoriken, där de nya aviseringarna är markerade med blåa punkter. När användaren klickar på en avisering skickas skickas användaren till sidan med den aktuella händelsen. 

**BILD 3**

## 3. Inställningar
I menyn för inställningar är det möjligt att ställa in språk, vidare har användare med administrationsrättigheter en knapp som leder dem till administrationsvyn. I figuren nedan finns det också en knapp för "Hjälp", men den funktionen är inte implementerad i den här versionen av Konstrukt.

**BILD 4**

## 4. Logga ut
I det övre högra hörnet på översiktssidan finns namnet på den inloggade användaren presenterat. Ett klick på namnet gör att en ruta dyker upp med möjligheten att logga ut, se figur nedan. Användare som är administratörer kan i denna ruta även välja att emulera som en annan användare. 

**BILD 5**

## 5. Lista över planer
En användare kan ha tillgång till flertalet planer innehållande olika applikationer. Listan över planer gör det möjligt för användaren att navigera mellan de olika planerna, se figuren nedan.

**BILD 6**

## 6. App
Samtliga användare har åtminstone en app som visas på deras översiktssida. Appar är, beroende på deras status, märkta med en av följande etiketter: Ej påbörjad, Pågående, Inskickad, Godkänd eller Underkänd. Alla appar förutom de med etikett Godkänd är grupperade under sektionen "Mina pågående appar" på översiktssidan, medan de applikationer med etikett Godkänd är placerade under "Mina klara appar". Etiketterna har följande innebörd:

* Ej påbörjad - Ingen data har matats in eller ändrats i appen av användaren. 
* Pågående - Data har matats in av användaren och arbetet i appen är pågående.
* Inskickad - Appen har skickats in av användaren till sin godkännare och väntar nu på respons från denne. I det här läget är data är endast läsbart för användaren medan godkännaren har möjlighet att editera. 
* Godkänd - Appen har skickats in av användaren och blivit godkänd av godkännaren. I det här läget är data är endast läsbart för användaren medan godkännaren har möjlighet att editera. 
* Underkänd - Appen har skickats in av användaren och blivit underkänd av godkännaren. I det här läget är data återigen editerbart för användaren medan godkännaren endast har läsrättigheter. Efter att användaren har editerat data kommer appen byta etikett från Underkänd till Pågående. 

Klickar användaren på en app kommer den appen öppnas. Ett exempel på hur en app kan se ut med tillhörande data och funktioner presenteras i figuren nedan.

**BILD 7**

### 6.1 Ångra
Knappen Ångra gör så att användaren kan ångra sina nyligen gjorda ändringar i datacellerna, men endast fram till sidan senast uppdaterades eller senaste publicering/återställning av data gjordes (Publicering och Återställa kommer förklaras i sektion 6.2-6.3). Ångra-knappen är inte tillgänglig när användaren öppnar en app men blir det så fort en ändring i en datacell har gjorts.

### 6.2 Publicera
Publicera data är något som en användare gör när han eller hon vill dela med sig av uppdaterad data med sin godkännare. En godkännare har alltid möjlighet att se, inte editera, data som tillhör en underliggande användare (detta förklaras i sektion 6.13), men datan som godkännaren har möjlighet att se är inte kontinuerligt uppdaterad med de senaste ändringarna gjorda av den underliggande användaren. En ändring gjord av en användare är endast synlig för den användaren fram till det att han eller hon bestämmer sig för att publicera sin data, ändringen i datan blir då synlig för godkännaren. 

Situationen kan också vara omvänd om appen är inskickad. Eftersom godkännaren har möjlighet att göra ändringar i underliggande användares data när appen är inskickad, så kan godkännaren publicera dessa ändringar för att göra dem synliga för den underliggande användaren. 

Publicering av data tar generellt några sekunder att färdigställa efter att användaren har klickat på knappen, under den här tiden är knapparna för publicering och återställning otillgängliga. Genom att föra muspekaren över publiceringsknappen kan användaren se om publiceringsprocessen är klar eller inte.

### 6.3 Återställa
Ett klick på knappen Återställa gör att datan återställs till den senast publicerade. Knappen är otillgänglig om inga ändringar har gjorts sedan senaste publiceringen, den är också otillgänglig under publiceringsprocessen. 





