---
title: "Hur långt har digitaliseringen av renässansens texter kommit?"
subtitle: "362 resurser, 71 språk, 2,19 miljarder ord: en lägesbild med Renascor"

summary: >
  AI gör produktionskedjan för en digital kritisk utgåva nåbar för en enskild forskare, och antalet projekt kommer att explodera.
  Innan den vågen kommer måste vi veta vad som redan finns: på vilka språk, under vilka licenser, i vilka format.
  Renascor katalogiserar 362 resurser och mäter, med siffror, vad som fortfarande saknas.

date: "2026-11-30T00:00:00Z"
lastmod: "2026-11-30T00:00:00Z"

draft: false
featured: true
machine_translated: true

image:
  caption: 'Katalogen [Renascor](https://pantagrueliste.github.io/renascor/), version 1.6.0, data per den 29 november 2026.'
  focal_point: "Top"
  placement: 2
  preview_only: false

authors:
- clement

tags:
- Digital humaniora
- Digitala utgåvor
- TEI
- AI
- Flerspråkighet
- Datavisualisering

categories:
- Digital humaniora
---

Hur långt har digitaliseringen av renässansens texter kommit, efter decennier av projekt inom digital humaniora? Frågan har i dag fått en ny brådska: AI gör det möjligt för icke-programmerare att ta fram en digital kritisk utgåva, till en försumbar kostnad, och antalet projekt kommer att explodera. Innan den vågen kommer måste vi veta vad som redan finns: på vilka språk, under vilka licenser, i vilka format. Det är [Renascors](https://pantagrueliste.github.io/renascor/) uppgift.

## Läget i siffror

Renascor ([v1.6.0](https://github.com/Pantagrueliste/renascor), data per den 29 november 2026, [DOI 10.5281/zenodo.23345610](https://doi.org/10.5281/zenodo.23345610)) katalogiserar 362 digitala resurser på 71 språk, för en korpus på 224 816 texter och 2,19 miljarder ord. Katalogen dokumenterar också sina avslag: 85 bortsorterade resurser, med skälen. Koden är licensierad under MIT, data under CC0.

Tre siffror sammanfattar läget:

- **53 %** av resurserna är i TEI/XML, den digitala humaniorans maskinläsbara utgivningsformat;
- **65 %** erbjuder ett API eller en nedladdningsbar dump;
- **63 %** saknar helt öppen licens: de flesta är upphovsrättsskyddade, ”blandade” eller saknar uppgift helt och hållet.

[Atlasen](https://pantagrueliste.github.io/renascor-atlas/) kompletterar katalogen med ett extraktionslager: 2,22 miljoner omnämnanden av personer och platser, hämtade ur korpusens 80 TEI-samlingar. Idén är enkel: att läsa själva den kodade texten i stället för att bara förteckna den.

## Digitaliserat betyder inte tryckt: jämförelsen med USTC

[Universal Short Title Catalogue](https://www.ustc.ac.uk) ger bilden av det europeiska trycket 1450–1700: 3,40 miljoner utgåvor, varav 1,22 miljoner markerade som digitaliserade. Korsar man dess fördelning per språk med Renascor-korpusens framträder två snedvridningar, och de drar åt motsatta håll.

Den första är en massiv engelskspråkig snedvridning:

| Språk | Andel av trycket (USTC) | Andel av de digitaliserade orden (Renascor) | Kvot |
| --- | --- | --- | --- |
| Engelska | 9,6 % | 63,6 % | 6,6× |
| Latin | 32,4 % | 8,8 % | 0,27× |
| Tyska | 20,6 % | 3,6 % | 0,17× |

Engelskan väger 6,6 gånger sin andel av trycket; latinet knappt mer än en fjärdedel av sin. De stora öppna och kodade engelska samlingarna, med [EEBO-TCP](https://www.textcreationpartnership.org/) i spetsen, väger mekaniskt mycket tungt.

Den andra snedvridningen är den intressantaste: den språkliga långa svansen är kraftigt överrepresenterad. Arabiskan väger 466 gånger sin tryckta andel, slovenskan 120 gånger, iriskan 73 gånger, walesiskan 26 gånger.

Framför allt har 47 av korpusens språk inte en enda utgåva i USTC: 11 960 texter och 15,7 miljoner ord som är helt osynliga i tryckets bokslut. Här finns Amerikas urfolksspråk (nahuatl, zapotekiska, quechua, guaraní, tupi, mapudungun, kʼicheʼ, yucatekisk maya) och små europeiska språk: skotska (8,9 miljoner ord på egen hand), korniska, occitanska, sardiska, normandiska, frisiska.

Det digitala speglar alltså inte tryckets hierarki: det ritar om den i båda ändarna. Starkt engelskspråkigt bland de stora språken är det en pionjär där det europeiska trycket aldrig nådde: de koloniala handskrifterna och de små språktraditionerna, digitaliserade av dedikerade projekt.

## Vad som saknas, och var insatserna bör läggas

Tre flaskhalsar, uppmätta snarare än påstådda:

1. **Licenserna.** 63 % av resurserna är inte öppna.
2. **Maskinåtkomsten.** Av 54 granskade resurser ur EMR-katalogen kunde bara 15 läsas i stor skala. De övriga blockerar med HTTP 403, Anubis-utmaning, Cloudflare Turnstile eller autentisering: mekanismer som testats och namngetts en i taget.
3. **Formatet.** 47 % av resurserna förblir enbart HTML, utan användbar kodning.

Till detta kommer en fjärde fråga: att aggregera de namngivna entiteter som så många projekt redan kodar var för sig.

## Varför nu

Därför att AI spränger det tekniska låset. Det som förut krävde en programmerare, en TEI-verkstad och en projektbudget blir nåbart för en enskild forskare: inte den kritiska utgåvan själv, som förblir ett filologiskt arbete, utan kedjan som framställer den. Det som står på spel förskjuts därför mot upptäckbarhet, licens och interoperabilitet: precis vad en levande katalog erbjuder när den vilar på en versionshanterad korpus, med ett extraktionslager som läser TEI. Därav svaret på inledningsfrågan: 362 diagnostiserade resurser, 2,19 miljarder ord, 71 språk och en karta över vad som återstår att göra.

Katalogen, korpusen och Atlasen är öppna: [Renascors webbplats](https://pantagrueliste.github.io/renascor/), [data på Zenodo (CC0)](https://doi.org/10.5281/zenodo.23345610), [kod på GitHub (MIT)](https://github.com/Pantagrueliste/renascor). Varje avvisad resurs är dokumenterad, och alla rättelser är välkomna.

**Källor.** Renascor v1.6.0 (webbplats och `data.json`); GitHub-arkiv (MIT); Zenodo (CC0, DOI 10.5281/zenodo.23345610); `ustc_banded_2026-07-16.csv` (USTC, 1450–1700); `corpus_master.2026-11-28.v2026.11b.sqlite`; Atlas-bygge v2.5 (klustret Hypatia, St Andrews).

**Medvetna snedvridningar.** USTC räknar enbart europeiskt tryck, per titel; Renascor-korpusen räknar ord, handskrifter inräknade; några luckor i USTC beror på språkkodningen (klassisk/nygrekiska, skotska/engelska).
