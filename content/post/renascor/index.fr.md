---
title: "Où en est la numérisation des textes de la Renaissance ?"
subtitle: "362 ressources, 71 langues, 2,19 milliards de mots : l'état des lieux de Renascor"

summary: >
  L'IA met la chaîne de fabrication d'une édition critique numérique à la portée d'un chercheur seul, et le nombre de projets va exploser.
  Avant cette vague, il faut savoir ce qui existe déjà : dans quelles langues, sous quelles licences, dans quels formats.
  Renascor catalogue 362 ressources et mesure, chiffres à l'appui, ce qui manque encore.

date: "2026-11-30T00:00:00Z"
lastmod: "2026-11-30T00:00:00Z"

draft: false
featured: true

image:
  caption: 'Le catalogue [Renascor](https://pantagrueliste.github.io/renascor/), version 1.6.0, données au 29 novembre 2026.'
  focal_point: "Top"
  placement: 2
  preview_only: false

authors:
- clement

tags:
- Humanités numériques
- Éditions numériques
- TEI
- IA
- Multilinguisme
- Visualisation de données

categories:
- Humanités numériques
---

Où en est la numérisation des textes de la Renaissance, après des décennies de projets d'humanités numériques ? La question prend aujourd'hui une urgence inédite : l'IA rend la fabrication d'une édition critique numérique accessible à des non-codeurs, pour un coût dérisoire, et le nombre de projets va exploser. Avant cette vague, il faut savoir ce qui existe déjà : dans quelles langues, sous quelles licences, dans quels formats. C'est le travail de [Renascor](https://pantagrueliste.github.io/renascor/).

## Le constat chiffré

Renascor ([v1.6.0](https://github.com/Pantagrueliste/renascor), données au 29 novembre 2026, [DOI 10.5281/zenodo.23345610](https://doi.org/10.5281/zenodo.23345610)) catalogue 362 ressources numériques couvrant 71 langues, pour un corpus de 224 816 textes et 2,19 milliards de mots. Le catalogue documente aussi ses refus : 85 ressources écartées, avec les raisons. Le code est sous licence MIT, les données sous CC0.

Trois chiffres résument l'état des lieux :

- **53 %** des ressources sont en TEI/XML, le format d'édition lisible par machine des humanités numériques ;
- **65 %** offrent une API ou un dump téléchargeable ;
- **63 %** n'ont aucune licence ouverte : la plupart sont sous copyright, « mixtes », ou sans mention du tout.

L'[Atlas](https://pantagrueliste.github.io/renascor-atlas/) complète le catalogue par une couche d'extraction : 2,22 millions de mentions de personnes et de lieux, tirées des 80 collections TEI du corpus. L'idée est simple : lire le texte encodé lui-même, au lieu de se contenter de le lister.

## Numérisé ne veut pas dire imprimé : la comparaison avec l'USTC

L'[Universal Short Title Catalogue](https://www.ustc.ac.uk) donne la réalité de l'imprimé européen 1450-1700 : 3,40 millions d'éditions, dont 1,22 million signalées comme numérisées. En croisant sa répartition par langue avec celle du corpus Renascor, deux biais apparaissent, et ils sont opposés.

Le premier est un biais anglophone massif :

| Langue | Part de l'imprimé (USTC) | Part des mots numérisés (Renascor) | Ratio |
| --- | --- | --- | --- |
| Anglais | 9,6 % | 63,6 % | 6,6× |
| Latin | 32,4 % | 8,8 % | 0,27× |
| Allemand | 20,6 % | 3,6 % | 0,17× |

L'anglais pèse 6,6 fois son poids dans l'imprimé ; le latin, à peine plus du quart du sien. Les grandes collections anglaises ouvertes et encodées, à commencer par [EEBO-TCP](https://www.textcreationpartnership.org/), pèsent mécaniquement très lourd.

Le second biais est le plus intéressant : la longue traîne linguistique est largement sur-représentée. L'arabe pèse 466 fois sa part imprimée, le slovène 120 fois, l'irlandais 73 fois, le gallois 26 fois.

Surtout, 47 langues du corpus n'ont strictement aucune édition dans l'USTC : 11 960 textes, 15,7 millions de mots, totalement invisibles dans le bilan de l'imprimé. On y trouve les langues amérindiennes (nahuatl, zapotèque, quechua, guaraní, tupi, mapudungun, kʼicheʼ, maya yucatèque) et des petites langues européennes : le scots (8,9 millions de mots à lui seul), le cornique, l'occitan, le sarde, le normand, le frison.

Le numérique ne reflète donc pas la hiérarchie de l'imprimé : il la redessine aux deux extrémités. Très anglophone sur les grosses langues, il est pionnier là où l'imprimé européen n'est jamais allé : les manuscrits coloniaux et les petites traditions linguistiques, numérisés par des projets dédiés.

## Ce qui manque, où concentrer

Trois goulots d'étranglement, mesurés plutôt qu'affirmés :

1. **Les licences.** 63 % des ressources ne sont pas ouvertes.
2. **L'accès machine.** Sur 54 ressources de l'annuaire EMR passées au crible, 15 seulement étaient lisibles en masse. Les autres bloquent par HTTP 403, défi Anubis, Cloudflare Turnstile ou authentification : mécanismes testés et nommés un par un.
3. **Le format.** 47 % des ressources restent en HTML seul, sans encodage exploitable.

S'y ajoute un quatrième enjeu : agréger les entités nommées que tant de projets encodent déjà isolément.

## Pourquoi maintenant

Parce que l'IA fait sauter le verrou technique. Ce qui exigeait un informaticien, un atelier TEI et un budget de projet devient accessible à un chercheur seul : non pas l'édition critique elle-même, qui reste un travail philologique, mais sa chaîne de fabrication. L'enjeu se déplace donc vers la découverte, la licence et l'interopérabilité : exactement ce que fournit un catalogue vivant adossé à un corpus versionné, avec une couche d'extraction qui lit le TEI. D'où la réponse à la question d'ouverture : 362 ressources diagnostiquées, 2,19 milliards de mots, 71 langues, et une carte de ce qui reste à faire.

Le catalogue, le corpus et l'Atlas sont ouverts : [site Renascor](https://pantagrueliste.github.io/renascor/), [données sur Zenodo (CC0)](https://doi.org/10.5281/zenodo.23345610), [code sur GitHub (MIT)](https://github.com/Pantagrueliste/renascor). Chaque ressource refusée est documentée, et toute correction est bienvenue.

**Sources.** Renascor v1.6.0 (site et `data.json`) ; dépôt GitHub (MIT) ; Zenodo (CC0, DOI 10.5281/zenodo.23345610) ; `ustc_banded_2026-07-16.csv` (USTC, 1450-1700) ; `corpus_master.2026-11-28.v2026.11b.sqlite` ; build Atlas v2.5 (cluster Hypatia, St Andrews).

**Biais assumés.** L'USTC ne compte que l'imprimé européen, par titres ; le corpus Renascor compte des mots, y compris des manuscrits ; quelques absences de l'USTC relèvent du codage des langues (grec ancien/moderne, scots/anglais).
