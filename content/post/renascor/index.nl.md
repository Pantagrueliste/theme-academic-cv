---
title: "Hoe ver staat de digitalisering van renaissanceteksten?"
subtitle: "362 bronnen, 71 talen, 2,19 miljard woorden: de stand van zaken volgens Renascor"

summary: >
  AI brengt de productieketen van een digitale kritische editie binnen bereik van één onderzoeker, en het aantal projecten gaat exploderen.
  Vóór die golf moeten we weten wat er al bestaat: in welke talen, onder welke licenties, in welke formaten.
  Renascor catalogiseert 362 bronnen en meet, met cijfers, wat er nog ontbreekt.

date: "2026-11-30T00:00:00Z"
lastmod: "2026-11-30T00:00:00Z"

draft: false
featured: true
machine_translated: true

image:
  caption: 'De catalogus [Renascor](https://pantagrueliste.github.io/renascor/), versie 1.6.0, gegevens per 29 november 2026.'
  focal_point: "Top"
  placement: 2
  preview_only: false

authors:
- clement

tags:
- Digital humanities
- Digitale edities
- TEI
- AI
- Meertaligheid
- Datavisualisatie

categories:
- Digital humanities
---

Hoe ver staat de digitalisering van renaissanceteksten, na decennia van digital-humanitiesprojecten? De vraag heeft vandaag een nieuwe urgentie gekregen: AI brengt het maken van een digitale kritische editie binnen het bereik van niet-programmeurs, tegen een verwaarloosbare prijs, en het aantal projecten zal exploderen. Vóór die golf moeten we weten wat er al bestaat: in welke talen, onder welke licenties, in welke formaten. Dat is het werk van [Renascor](https://pantagrueliste.github.io/renascor/).

## De cijfers

Renascor ([v1.6.0](https://github.com/Pantagrueliste/renascor), gegevens per 29 november 2026, [DOI 10.5281/zenodo.23345610](https://doi.org/10.5281/zenodo.23345610)) catalogiseert 362 digitale bronnen in 71 talen, voor een corpus van 224.816 teksten en 2,19 miljard woorden. De catalogus documenteert ook zijn afwijzingen: 85 terzijde gelegde bronnen, met de redenen. De code valt onder de MIT-licentie, de gegevens onder CC0.

Drie cijfers vatten de stand van zaken samen:

- **53 %** van de bronnen is in TEI/XML, het machineleesbare editieformaat van de digital humanities;
- **65 %** biedt een API of een downloadbare dump aan;
- **63 %** heeft geen enkele open licentie: de meeste vallen onder copyright, zijn „gemengd” of dragen helemaal geen vermelding.

De [Atlas](https://pantagrueliste.github.io/renascor-atlas/) vult de catalogus aan met een extractielaag: 2,22 miljoen vermeldingen van personen en plaatsen, gehaald uit de 80 TEI-collecties van het corpus. Het idee is eenvoudig: de gecodeerde tekst zelf lezen, in plaats van hem alleen op te sommen.

## Gedigitaliseerd betekent niet gedrukt: de vergelijking met de USTC

De [Universal Short Title Catalogue](https://www.ustc.ac.uk) geeft de werkelijkheid van de Europese drukpers 1450-1700 weer: 3,40 miljoen edities, waarvan 1,22 miljoen als gedigitaliseerd gemarkeerd. Wie de verdeling per taal kruist met die van het Renascor-corpus, ziet twee vertekeningen verschijnen, en ze werken in tegengestelde richting.

De eerste is een massale Engelstalige vertekening:

| Taal | Aandeel in het drukwerk (USTC) | Aandeel in de gedigitaliseerde woorden (Renascor) | Verhouding |
| --- | --- | --- | --- |
| Engels | 9,6 % | 63,6 % | 6,6× |
| Latijn | 32,4 % | 8,8 % | 0,27× |
| Duits | 20,6 % | 3,6 % | 0,17× |

Het Engels weegt 6,6 keer zijn gewicht in het drukwerk; het Latijn amper meer dan een kwart van het zijne. De grote open en gecodeerde Engelse collecties, te beginnen met [EEBO-TCP](https://www.textcreationpartnership.org/), wegen mechanisch heel zwaar door.

De tweede vertekening is de interessantste: de linguïstische lange staart is sterk oververtegenwoordigd. Het Arabisch weegt 466 keer zijn gedrukte aandeel, het Sloveens 120 keer, het Iers 73 keer, het Welsh 26 keer.

Vooral: 47 talen van het corpus hebben helemaal geen enkele editie in de USTC: 11.960 teksten en 15,7 miljoen woorden die volledig onzichtbaar zijn in de balans van het drukwerk. Daaronder vallen de inheemse talen van de Amerika's (Nahuatl, Zapoteeks, Quechua, Guaraní, Tupi, Mapudungun, Kʼicheʼ, Yucateeks Maya) en kleine Europese talen: het Schots (alleen al 8,9 miljoen woorden), het Cornisch, het Occitaans, het Sardisch, het Normandisch, het Fries.

Het digitale weerspiegelt dus niet de hiërarchie van het drukwerk: het hertekent die aan beide uiteinden. Sterk Engelstalig bij de grote talen, is het een pionier waar de Europese drukpers nooit is gekomen: de koloniale handschriften en de kleine taaltradities, gedigitaliseerd door toegewijde projecten.

## Wat ontbreekt, waar te concentreren

Drie knelpunten, gemeten in plaats van beweerd:

1. **De licenties.** 63 % van de bronnen is niet open.
2. **De machinetoegang.** Van 54 doorgelichte bronnen uit de EMR-directory waren er slechts 15 in bulk leesbaar. De andere blokkeren met HTTP 403, een Anubis-uitdaging, Cloudflare Turnstile of authenticatie: mechanismen die één voor één getest en benoemd zijn.
3. **Het formaat.** 47 % van de bronnen blijft alleen in HTML, zonder bruikbare codering.

Daar komt een vierde uitdaging bij: het samenbrengen van de benoemde entiteiten die zoveel projecten al afzonderlijk coderen.

## Waarom nu

Omdat AI het technische slot openbreekt. Wat vroeger een programmeur, een TEI-werkplaats en een projectbudget vergde, komt binnen bereik van één onderzoeker: niet de kritische editie zelf, die filologisch werk blijft, maar de keten die haar voortbrengt. De inzet verschuift daarom naar vindbaarheid, licentie en interoperabiliteit: precies wat een levende catalogus biedt, gesteund door een geversioneerd corpus, met een extractielaag die de TEI leest. Vandaar het antwoord op de openingsvraag: 362 gediagnosticeerde bronnen, 2,19 miljard woorden, 71 talen en een kaart van wat er nog te doen staat.

De catalogus, het corpus en de Atlas zijn open: [Renascor-website](https://pantagrueliste.github.io/renascor/), [gegevens op Zenodo (CC0)](https://doi.org/10.5281/zenodo.23345610), [code op GitHub (MIT)](https://github.com/Pantagrueliste/renascor). Elke afgewezen bron is gedocumenteerd, en elke correctie is welkom.

**Bronnen.** Renascor v1.6.0 (website en `data.json`); GitHub-repository (MIT); Zenodo (CC0, DOI 10.5281/zenodo.23345610); `ustc_banded_2026-07-16.csv` (USTC, 1450-1700); `corpus_master.2026-11-28.v2026.11b.sqlite`; Atlas-build v2.5 (Hypatia-cluster, St Andrews).

**Erkende vertekeningen.** De USTC telt alleen Europees drukwerk, per titel; het Renascor-corpus telt woorden, handschriften inbegrepen; enkele lacunes in de USTC zijn te wijten aan de taalcodering (Oud-/Nieuwgrieks, Schots/Engels).
