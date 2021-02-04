**3-rd line support**

Definition: Ärenden som ni behöver hjälp av utvecklingsteamet för att förstå, t ex avgöra om det är en bugg eller konfigfel (eller båda). Även riktigt jobbiga incidenter som ni inte kan hantera själva.

Hantering: Som tidigare, tilldela ticket till 3rd line-gruppen (ingen person, vi sätter det när vi tar tag i den). När vi tittat på den återlämnar vi den till 2nd line-gruppen (ingen person).

**Buggar, prestanda och säkerhet**

Definition: En problem tickets som tydligt beskriver ett case där produkten inte fungerar enligt förväntan (helst refererat till dokumentation/spec/tidigare version). Om det gäller prestanda, specificera gärna use case och vad användarens förväntan på rimlig prestanda är.

Hantering: Tilldela ticket till gruppen Dev (ingen person). CTO ansvarar för att hantera dessa och om devteamet avser lösa dem skapas en github issue. Om devteamet vill avvakta med dem (oavsett om github issue finns eller inte), så sätts Position till Pokedex. Devteamet stänger tickets när issues är lösta, givet att de inte ligger med på watchlist, isf får CS stänga ticketen.

**Features**

Definition: Alla tydligt beskrivna önskningar om hur produkten kan förbättras. Gärna med tydliga use case (Som XX så vill jag YY för att kunna ZZ.) Om önskemålet kommer från en kund/specifik person så ska detta anges tydligt.

Hantering: Dessa ska till Productboard som "Insights" och internt hanteras de lättast genom ett tydligt meddelande (obs, ett (1) meddelande, inte flera) här i Slack. Det går också att tagga en ticket i Zendesk med "product" så kommer den automatiskt in i Productboard. Tickets som har flaggats med "product" kan stängas om de inte ska hanteras vidare av CS.

**Oklara ärenden**
Om ni inte vet hur ni ska hantera en ticket och vill ha POs input på den så kan ni tilldela den till PO-gruppen i Zendesk. Detta bör dock vara undantag och de flesta case bör passa i något av ovanstående.