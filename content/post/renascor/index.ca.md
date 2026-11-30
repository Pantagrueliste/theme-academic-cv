---
title: "On és la digitalització dels textos del Renaixement?"
subtitle: "362 recursos, 71 llengües, 2.190 milions de paraules: el balanç de Renascor"

summary: >
  La IA posa la cadena de fabricació d'una edició crítica digital a l'abast d'un investigador sol, i el nombre de projectes explotarà.
  Abans d'aquesta onada, cal saber què existeix ja: en quines llengües, sota quines llicències, en quins formats.
  Renascor cataloga 362 recursos i mesura, amb xifres, el que encara falta.

date: "2026-11-30T00:00:00Z"
lastmod: "2026-11-30T00:00:00Z"

draft: false
featured: true
machine_translated: true

image:
  caption: 'El catàleg [Renascor](https://pantagrueliste.github.io/renascor/), versió 1.6.0, dades a 29 de novembre de 2026.'
  focal_point: "Top"
  placement: 2
  preview_only: false

authors:
- clement

tags:
- Humanitats digitals
- Edicions digitals
- TEI
- IA
- Multilingüisme
- Visualització de dades

categories:
- Humanitats digitals
---

On és la digitalització dels textos del Renaixement, després de dècades de projectes d'humanitats digitals? La pregunta pren avui una urgència inèdita: la IA posa la fabricació d'una edició crítica digital a l'abast de qui no programa, per un cost irrisori, i el nombre de projectes es dispararà. Abans d'aquesta onada, cal saber què existeix ja: en quines llengües, sota quines llicències, en quins formats. Aquesta és la feina de [Renascor](https://pantagrueliste.github.io/renascor/).

## El balanç en xifres

Renascor ([v1.6.0](https://github.com/Pantagrueliste/renascor), dades a 29 de novembre de 2026, [DOI 10.5281/zenodo.23345610](https://doi.org/10.5281/zenodo.23345610)) cataloga 362 recursos digitals que cobreixen 71 llengües, per a un corpus de 224.816 textos i 2.190 milions de paraules. El catàleg documenta també els seus rebutjos: 85 recursos descartats, amb les raons. El codi és sota llicència MIT; les dades, sota CC0.

Tres xifres resumeixen l'estat de la qüestió:

- el **53 %** dels recursos són en TEI/XML, el format d'edició llegible per màquina de les humanitats digitals;
- el **65 %** ofereixen una API o un bolcat descarregable;
- el **63 %** no tenen cap llicència oberta: la majoria són sota copyright, «mixtes» o sense cap menció.

L'[Atlas](https://pantagrueliste.github.io/renascor-atlas/) completa el catàleg amb una capa d'extracció: 2,22 milions de mencions de persones i llocs, extretes de les 80 col·leccions TEI del corpus. La idea és simple: llegir el text codificat mateix, en lloc de limitar-se a llistar-lo.

## Digitalitzat no vol dir imprès: la comparació amb l'USTC

L'[Universal Short Title Catalogue](https://www.ustc.ac.uk) dona la realitat de la impremta europea de 1450 a 1700: 3,40 milions d'edicions, de les quals 1,22 milions consten com a digitalitzades. En creuar la seva distribució per llengües amb la del corpus Renascor apareixen dos biaixos, i són oposats.

El primer és un biaix anglòfon massiu:

| Llengua | Part de l'imprès (USTC) | Part de les paraules digitalitzades (Renascor) | Ràtio |
| --- | --- | --- | --- |
| Anglès | 9,6 % | 63,6 % | 6,6× |
| Llatí | 32,4 % | 8,8 % | 0,27× |
| Alemany | 20,6 % | 3,6 % | 0,17× |

L'anglès pesa 6,6 vegades el seu pes en l'imprès; el llatí, a penes una mica més d'una quarta part del seu. Les grans col·leccions angleses obertes i codificades, començant per [EEBO-TCP](https://www.textcreationpartnership.org/), pesen mecànicament moltíssim.

El segon biaix és el més interessant: la llarga cua lingüística hi és àmpliament sobrerepresentada. L'àrab pesa 466 vegades la seva part impresa; l'eslovè, 120 vegades; l'irlandès, 73 vegades; el gal·lès, 26 vegades.

Sobretot, 47 llengües del corpus no tenen estrictament cap edició a l'USTC: 11.960 textos i 15,7 milions de paraules totalment invisibles en el balanç de l'imprès. Hi trobem les llengües indígenes d'Amèrica (nàhuatl, zapoteca, quítxua, guaraní, tupí, mapudungun, kʼicheʼ, maia iucatec) i petites llengües europees: l'escocès (8,9 milions de paraules ell sol), el còrnic, l'occità, el sard, el normand, el frisó.

El digital no reflecteix, doncs, la jerarquia de l'imprès: la redibuixa als dos extrems. Molt anglòfon en les grans llengües, és pioner allà on la impremta europea no va arribar mai: els manuscrits colonials i les petites tradicions lingüístiques, digitalitzats per projectes dedicats.

## Què falta, on concentrar-se

Tres colls d'ampolla, mesurats en lloc d'afirmats:

1. **Les llicències.** El 63 % dels recursos no són oberts.
2. **L'accés automàtic.** De 54 recursos del directori EMR passats pel sedàs, només 15 eren llegibles en massa. Els altres bloquegen amb HTTP 403, repte Anubis, Cloudflare Turnstile o autenticació: mecanismes provats i anomenats un per un.
3. **El format.** El 47 % dels recursos continuen en HTML sol, sense codificació aprofitable.

S'hi afegeix un quart repte: agregar les entitats nomenades que tants projectes ja codifiquen de manera aïllada.

## Per què ara

Perquè la IA fa saltar el pany tècnic. El que exigia un informàtic, un taller TEI i un pressupost de projecte esdevé accessible a un investigador sol: no pas l'edició crítica en si, que continua sent una feina filològica, sinó la seva cadena de fabricació. El que està en joc es desplaça, doncs, cap a la descoberta, la llicència i la interoperabilitat: exactament el que proporciona un catàleg viu recolzat en un corpus versionat, amb una capa d'extracció que llegeix el TEI. D'aquí la resposta a la pregunta inicial: 362 recursos diagnosticats, 2.190 milions de paraules, 71 llengües i un mapa del que queda per fer.

El catàleg, el corpus i l'Atlas són oberts: [lloc web de Renascor](https://pantagrueliste.github.io/renascor/), [dades a Zenodo (CC0)](https://doi.org/10.5281/zenodo.23345610), [codi a GitHub (MIT)](https://github.com/Pantagrueliste/renascor). Cada recurs rebutjat està documentat, i tota correcció és benvinguda.

**Fonts.** Renascor v1.6.0 (lloc web i `data.json`); repositori GitHub (MIT); Zenodo (CC0, DOI 10.5281/zenodo.23345610); `ustc_banded_2026-07-16.csv` (USTC, 1450-1700); `corpus_master.2026-11-28.v2026.11b.sqlite`; build Atlas v2.5 (clúster Hypatia, St Andrews).

**Biaixos assumits.** L'USTC només compta la impremta europea, per títols; el corpus Renascor compta paraules, manuscrits inclosos; algunes absències de l'USTC es deuen a la codificació de les llengües (grec antic/modern, escocès/anglès).
