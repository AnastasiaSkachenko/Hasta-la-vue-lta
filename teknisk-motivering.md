# Teknisk motivering: AI-granskning

## 1. Vad är beslutet, i en mening som går att säga emot?

Vi låter AI-granskningen enbart varna på PR:er och aldrig blockera en merge.

Det innebär att utvecklaren behåller kontrollen och kan ignorera en kommentar om den inte håller med granskningen. Beslutet bygger på att AI-granskningen oftast kan upptäcka sådant som annars fångas först av en mänsklig granskare, men att vi ännu inte vill ge AI:n befogenhet att stoppa kod.

## 2. Vilket alternativ valde ni bort, och hade någon i teamet faktiskt kunnat välja det?

Vi valde bort att låta Claude vara automatisk kodgranskare och kräva att dess kontroll blev godkänd innan en PR fick mergas.

Ja, det hade varit ett realistiskt alternativ för teamet. En GitHub Action kan posta granskningskommentarer automatiskt, och en administratör kan göra en sådan kontroll obligatorisk genom branch protection. Hinder var därför inte den tekniska genomförbarheten, utan vår osäkerhet kring AI:ns kvalitet och vilka konsekvenser ett felaktigt stopp skulle få.

## 3. Vad kostar valet?

- **Väntetid:** En granskningskommentar läggs på PR:en ungefär 20 minuter efter en ändring.
- **Falsklarm:** Ett falsklarm tar ungefär en timme av vårt arbete, eftersom en utvecklare behöver granska och avfärda det.
- **Underhåll:** Vi behöver följa uppdateringar från Claude och hålla versioner och konfiguration uppdaterade. Modellerna utvecklas snabbt, och det kan kräva löpande arbete för att granskningen inte ska missa kända problem.
- **Pengar:** Vår konfiguration begränsar storleken på input och output. En granskningskommentar kostar cirka 0,20 USD.
- **Risk i vårt val:** Eftersom granskningen bara varnar kan en viktig varning ignoreras eller missas innan PR:en mergas. Det är priset för att behålla det mänskliga beslutet.

## 4. Var syns det att det fungerar?

Ett exempel finns i [PR #206](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/206). Där syns kommentarer som varnar för dålig kontrast på en av sidorna. Vi valde att agera på varningen och förbättra kontrasten efteråt. Det visar att granskningen kan ge användbar återkoppling utan att själv blockera PR:en.

## 5. Vad hade fått er att byta?

Vi skulle överväga att låta AI-granskningen blockera PR:er om den under en månad visar sig ge pålitliga kommentarer på flera olika typer av PR:er, inte bara enkla chores eller fixar.

Vi behöver också statistik över hur ofta granskningen ger bra respektive dåliga kommentarer samt hur mycket tid den sparar eller kostar. Om nyttan visar sig vara värd kostnaderna kan vi eskalera till blockerande granskning. Om kvaliteten eller nyttan inte räcker till kan vi i stället ta bort AI-granskningen helt.

## 6. Vad säger dokumentationen, och vad säger den inte?

**GitHub Actions – lägga till skript:** [Dokumentationen](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/add-scripts) förklarar hur skript läggs till och körs i ett workflow. Den säger däremot inte om AI-granskning bör få blockera en PR, eller vilken kvalitet granskningen ger.

**Anthropic – TypeScript SDK:** [Dokumentationen](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/typescript) beskriver hur API-anrop görs, hur system- och användarinnehåll skickas samt hur svaret läses. Den säger däremot inte om kommentarerna är tillräckligt träffsäkra för att styra merge, eller hur stora falsklarms- och underhållskostnaderna blir i vår miljö.

Båda sidorna lästes 4 december. De gav teknisk vägledning för implementationen, men de kunde inte ensamma avgöra vår riskvilja eller hur mycket förtroende vi ska ge AI-granskningen.

## Underskrift

Anastasiia, 11.12.2026

Jag har skrivit den här texten själv och kan försvara den muntligt.
