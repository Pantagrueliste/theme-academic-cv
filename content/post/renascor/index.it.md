---
title: "A che punto è la digitalizzazione dei testi del Rinascimento?"
subtitle: "362 risorse, 71 lingue, 2,19 miliardi di parole: lo stato dell'arte secondo Renascor"

summary: >
  L'IA mette la catena di produzione di un'edizione critica digitale alla portata di un ricercatore solo, e il numero di progetti esploderà.
  Prima di quest'ondata, bisogna sapere che cosa esiste già: in quali lingue, con quali licenze, in quali formati.
  Renascor cataloga 362 risorse e misura, cifre alla mano, ciò che ancora manca.

date: "2026-11-30T00:00:00Z"
lastmod: "2026-11-30T00:00:00Z"

draft: false
featured: true
machine_translated: true

image:
  caption: 'Il catalogo [Renascor](https://pantagrueliste.github.io/renascor/), versione 1.6.0, dati al 29 novembre 2026.'
  focal_point: "Top"
  placement: 2
  preview_only: false

authors:
- clement

tags:
- Umanistica digitale
- Edizioni digitali
- TEI
- IA
- Multilinguismo
- Visualizzazione dei dati

categories:
- Umanistica digitale
---

A che punto è la digitalizzazione dei testi del Rinascimento, dopo decenni di progetti di umanistica digitale? La domanda assume oggi un'urgenza inedita: l'IA rende la fabbricazione di un'edizione critica digitale accessibile a chi non programma, a un costo irrisorio, e il numero di progetti è destinato a esplodere. Prima di quest'ondata, bisogna sapere che cosa esiste già: in quali lingue, con quali licenze, in quali formati. È il lavoro di [Renascor](https://pantagrueliste.github.io/renascor/).

## Il bilancio in cifre

Renascor ([v1.6.0](https://github.com/Pantagrueliste/renascor), dati al 29 novembre 2026, [DOI 10.5281/zenodo.23345610](https://doi.org/10.5281/zenodo.23345610)) cataloga 362 risorse digitali che coprono 71 lingue, per un corpus di 224.816 testi e 2,19 miliardi di parole. Il catalogo documenta anche i suoi rifiuti: 85 risorse scartate, con le ragioni. Il codice è sotto licenza MIT, i dati sotto CC0.

Tre cifre riassumono lo stato dell'arte:

- il **53 %** delle risorse è in TEI/XML, il formato di edizione leggibile dalla macchina dell'umanistica digitale;
- il **65 %** offre un'API o un dump scaricabile;
- il **63 %** non ha alcuna licenza aperta: la maggior parte è sotto copyright, «mista» o priva di qualsiasi indicazione.

L'[Atlas](https://pantagrueliste.github.io/renascor-atlas/) completa il catalogo con uno strato di estrazione: 2,22 milioni di menzioni di persone e luoghi, tratte dalle 80 collezioni TEI del corpus. L'idea è semplice: leggere il testo codificato stesso, invece di limitarsi a elencarlo.

## Digitalizzato non vuol dire stampato: il confronto con l'USTC

L'[Universal Short Title Catalogue](https://www.ustc.ac.uk) restituisce la realtà della stampa europea 1450-1700: 3,40 milioni di edizioni, di cui 1,22 milioni segnalate come digitalizzate. Incrociando la sua ripartizione per lingua con quella del corpus Renascor emergono due distorsioni, e sono opposte.

La prima è una massiccia distorsione anglofona:

| Lingua | Quota della stampa (USTC) | Quota delle parole digitalizzate (Renascor) | Rapporto |
| --- | --- | --- | --- |
| Inglese | 9,6 % | 63,6 % | 6,6× |
| Latino | 32,4 % | 8,8 % | 0,27× |
| Tedesco | 20,6 % | 3,6 % | 0,17× |

L'inglese pesa 6,6 volte il suo peso nella stampa; il latino, appena più di un quarto del proprio. Le grandi collezioni inglesi aperte e codificate, a cominciare da [EEBO-TCP](https://www.textcreationpartnership.org/), pesano meccanicamente moltissimo.

La seconda distorsione è la più interessante: la lunga coda linguistica è largamente sovrarappresentata. L'arabo pesa 466 volte la sua quota a stampa, lo sloveno 120 volte, l'irlandese 73 volte, il gallese 26 volte.

Soprattutto, 47 lingue del corpus non hanno nessuna edizione nell'USTC: 11.960 testi e 15,7 milioni di parole del tutto invisibili nel bilancio della stampa. Vi si trovano le lingue indigene delle Americhe (nahuatl, zapoteco, quechua, guaraní, tupi, mapudungun, kʼicheʼ, maya yucateco) e piccole lingue europee: lo scots (8,9 milioni di parole da solo), il cornico, l'occitano, il sardo, il normanno, il frisone.

Il digitale non riflette dunque la gerarchia della stampa: la ridisegna alle due estremità. Molto anglofono sulle grandi lingue, è pioniere là dove la stampa europea non è mai arrivata: i manoscritti coloniali e le piccole tradizioni linguistiche, digitalizzati da progetti dedicati.

## Che cosa manca, dove concentrarsi

Tre colli di bottiglia, misurati anziché affermati:

1. **Le licenze.** Il 63 % delle risorse non è aperto.
2. **L'accesso automatico.** Su 54 risorse della directory EMR passate al vaglio, solo 15 erano leggibili in massa. Le altre bloccano con HTTP 403, sfida Anubis, Cloudflare Turnstile o autenticazione: meccanismi testati e nominati uno per uno.
3. **Il formato.** Il 47 % delle risorse resta in solo HTML, senza codifica utilizzabile.

Vi si aggiunge una quarta sfida: aggregare le entità nominate che tanti progetti codificano già in modo isolato.

## Perché adesso

Perché l'IA fa saltare il blocco tecnico. Ciò che richiedeva un informatico, un laboratorio TEI e un budget di progetto diventa accessibile a un ricercatore solo: non l'edizione critica in sé, che resta un lavoro filologico, ma la sua catena di produzione. La posta in gioco si sposta dunque verso la scoperta, la licenza e l'interoperabilità: esattamente ciò che fornisce un catalogo vivo appoggiato a un corpus versionato, con uno strato di estrazione che legge il TEI. Da qui la risposta alla domanda iniziale: 362 risorse diagnosticate, 2,19 miliardi di parole, 71 lingue e una mappa di ciò che resta da fare.

Il catalogo, il corpus e l'Atlas sono aperti: [sito Renascor](https://pantagrueliste.github.io/renascor/), [dati su Zenodo (CC0)](https://doi.org/10.5281/zenodo.23345610), [codice su GitHub (MIT)](https://github.com/Pantagrueliste/renascor). Ogni risorsa rifiutata è documentata, e ogni correzione è benvenuta.

**Fonti.** Renascor v1.6.0 (sito e `data.json`); repository GitHub (MIT); Zenodo (CC0, DOI 10.5281/zenodo.23345610); `ustc_banded_2026-07-16.csv` (USTC, 1450-1700); `corpus_master.2026-11-28.v2026.11b.sqlite`; build Atlas v2.5 (cluster Hypatia, St Andrews).

**Distorsioni dichiarate.** L'USTC conta solo la stampa europea, per titoli; il corpus Renascor conta parole, manoscritti compresi; alcune assenze dell'USTC dipendono dalla codifica delle lingue (greco antico/moderno, scots/inglese).
