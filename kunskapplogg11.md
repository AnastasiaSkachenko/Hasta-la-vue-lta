## Vecka 48 – Snabb

**Kursmål:** Fullstack 6 (rendering och prestanda i valt ramverk) · Fullstack 7 (struktur och skalbarhet i moderna JS-ramverk) · Cloud 11 (automatiserade tester i CI/CD) · Fullstack 20 (motivera val av routing, state, struktur, skalbarhet och prestanda)

### Vad jag förstått

**Fullstack 6:** Rendering påverkar när innehållet blir synligt. I en CSR-app måste JavaScript laddas och köras innan vyn renderas, medan SSR skickar färdig HTML från servern. Prestanda måste mätas på den byggda appen med LCP, CLS, JavaScript och bildvikt. Jag har framför allt lärt mig att en liten JavaScript-bundle inte räcker om bilderna dominerar sidans vikt.

**Fullstack 7:** En skalbar JavaScript-app behöver tydliga gränser mellan routes, globalt state, serverdata och återanvändbara komponenter. Vue Router hanterar navigering, Pinia ansvarar för globalt användartillstånd och urql för serverdata och cache. Strukturen gör att dessa delar kan ändras utan att hela appen påverkas.

**Cloud 11:** Automatiserade tester skyddar bara när de körs på varje PR och blir en gemensam kvalitetsgrind. Prestanda kan testas som andra krav genom att Lighthouse jämför mätningen med en budget. Gröna tester ger samma kontroll oberoende av vem som skapar PR:en.

**Fullstack 20:** Val av routing, state och rendering är avvägningar, inte självklara teknikval. Lazy-laddade routes minskar initial JavaScript-mängd, Pinia passar globalt state och urql passar cachad serverdata. Nuxt-spiken gör det möjligt att jämföra CSR, SSR och SSG mot samma API innan vi motiverar ett renderingsval.

### Var det syns i mitt arbete

-
