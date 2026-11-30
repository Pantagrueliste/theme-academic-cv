---
title: "How Far Has the Digitisation of Renaissance Texts Come?"
subtitle: "362 resources, 71 languages, 2.19 billion words: a stocktaking with Renascor"

summary: >
  AI is putting the production chain of a digital critical edition within reach of a single researcher, and the number of projects is about to explode. Before that wave arrives,
  we need to know what already exists: in which languages, under which licences, in which formats.
  Renascor catalogues 362 resources and measures, with figures, what is still missing.

date: "2026-11-30T00:00:00Z"
lastmod: "2026-11-30T00:00:00Z"

draft: false
featured: true

image:
  caption: 'The [Renascor](https://pantagrueliste.github.io/renascor/) catalogue, version 1.6.0, data as of 29 November 2026.'
  focal_point: "Top"
  placement: 2
  preview_only: false

authors:
- clement

tags:
- Digital Humanities
- Digital Editions
- TEI
- AI
- Multilingualism
- Data Visualization

categories:
- Digital Humanities
---

How far has the digitisation of Renaissance texts come, after decades of digital humanities projects? The question has acquired a new urgency: AI is putting the making of a digital critical edition within reach of non-coders, at negligible cost, and the number of projects is about to explode. Before that wave arrives, we need to know what already exists: in which languages, under which licences, in which formats. That is the job of [Renascor](https://pantagrueliste.github.io/renascor/).

## The figures

Renascor ([v1.6.0](https://github.com/Pantagrueliste/renascor), data as of 29 November 2026, [DOI 10.5281/zenodo.23345610](https://doi.org/10.5281/zenodo.23345610)) catalogues 362 digital resources covering 71 languages, for a corpus of 224,816 texts and 2.19 billion words. The catalogue also records its rejections: 85 resources set aside, with the reasons. The code is released under the MIT licence, the data under CC0.

Three figures sum up the state of play:

- **53%** of the resources are in TEI/XML, the machine-readable editorial format of the digital humanities;
- **65%** offer an API or a downloadable dump;
- **63%** have no open licence: most are under copyright, ‘mixed’, or carry no statement at all.

The [Atlas](https://pantagrueliste.github.io/renascor-atlas/) adds an extraction layer to the catalogue: 2.22 million mentions of persons and places, drawn from the corpus’s 80 TEI collections. The idea is simple: read the encoded text itself, instead of merely listing it.

## Digitised does not mean printed: the comparison with the USTC

The [Universal Short Title Catalogue](https://www.ustc.ac.uk) gives the reality of European print, 1450–1700: 3.40 million editions, of which 1.22 million are flagged as digitised. Cross its distribution by language with that of the Renascor corpus and two biases appear, pulling in opposite directions.

The first is a massive anglophone bias:

| Language | Share of print (USTC) | Share of digitised words (Renascor) | Ratio |
| --- | --- | --- | --- |
| English | 9.6% | 63.6% | 6.6× |
| Latin | 32.4% | 8.8% | 0.27× |
| German | 20.6% | 3.6% | 0.17× |

English weighs 6.6 times its share of print; Latin, barely more than a quarter of its own. The large open, encoded English collections, starting with [EEBO-TCP](https://www.textcreationpartnership.org/), mechanically carry enormous weight.

The second bias is the more interesting one: the linguistic long tail is heavily over-represented. Arabic weighs 466 times its printed share, Slovene 120 times, Irish 73 times, Welsh 26 times.

Above all, 47 languages in the corpus have no edition whatsoever in the USTC: 11,960 texts and 15.7 million words that are entirely invisible in the balance sheet of print. Among them are the Indigenous languages of the Americas (Nahuatl, Zapotec, Quechua, Guaraní, Tupi, Mapudungun, Kʼicheʼ, Yucatec Maya) and the small languages of Europe: Scots (8.9 million words on its own), Cornish, Occitan, Sardinian, Norman, Frisian.

Digitisation therefore does not mirror the hierarchy of print: it redraws it at both ends. Heavily anglophone among the major languages, it is a pioneer where European print never went: colonial manuscripts and small linguistic traditions, digitised by dedicated projects.

## What is missing, and where to concentrate

Three bottlenecks, measured rather than asserted:

1. **Licences.** 63% of the resources are not open.
2. **Machine access.** Of 54 resources from the EMR directory put to the test, only 15 could be read in bulk. The others block with HTTP 403, an Anubis challenge, Cloudflare Turnstile or authentication: mechanisms tested and named one by one.
3. **Format.** 47% of the resources remain HTML only, with no usable encoding.

To these a fourth issue is added: aggregating the named entities that so many projects already encode in isolation.

## Why now

Because AI is breaking the technical lock. What used to require a programmer, a TEI workshop and a project budget is now within reach of a single researcher: not the critical edition itself, which remains philological work, but the chain that produces it. The stakes therefore shift to discovery, licensing and interoperability: exactly what a living catalogue provides when backed by a versioned corpus and an extraction layer that reads the TEI. Hence the answer to the opening question: 362 resources diagnosed, 2.19 billion words, 71 languages, and a map of what remains to be done.

The catalogue, the corpus and the Atlas are open: [Renascor site](https://pantagrueliste.github.io/renascor/), [data on Zenodo (CC0)](https://doi.org/10.5281/zenodo.23345610), [code on GitHub (MIT)](https://github.com/Pantagrueliste/renascor). Every rejected resource is documented, and corrections are welcome.

**Sources.** Renascor v1.6.0 (site and `data.json`); GitHub repository (MIT); Zenodo (CC0, DOI 10.5281/zenodo.23345610); `ustc_banded_2026-07-16.csv` (USTC, 1450–1700); `corpus_master.2026-11-28.v2026.11b.sqlite`; Atlas build v2.5 (Hypatia cluster, St Andrews).

**Known biases.** The USTC counts European print only, by title; the Renascor corpus counts words, manuscripts included; a few absences from the USTC come down to language coding (Ancient/Modern Greek, Scots/English).
