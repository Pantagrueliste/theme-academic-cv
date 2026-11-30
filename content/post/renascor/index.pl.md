---
title: "Na jakim etapie jest cyfryzacja tekstów renesansowych?"
subtitle: "362 zasoby, 71 języków, 2,19 miliarda słów: bilans Renascor"

summary: >
  Sztuczna inteligencja oddaje łańcuch wytwarzania cyfrowej edycji krytycznej w ręce pojedynczego badacza, a liczba projektów zaraz eksploduje.
  Zanim nadejdzie ta fala, trzeba wiedzieć, co już istnieje: w jakich językach, na jakich licencjach, w jakich formatach.
  Renascor kataloguje 362 zasoby i mierzy, w liczbach, czego wciąż brakuje.

date: "2026-11-30T00:00:00Z"
lastmod: "2026-11-30T00:00:00Z"

draft: false
featured: true
machine_translated: true

image:
  caption: 'Katalog [Renascor](https://pantagrueliste.github.io/renascor/), wersja 1.6.0, dane na 29 listopada 2026.'
  focal_point: "Top"
  placement: 2
  preview_only: false

authors:
- clement

tags:
- Humanistyka cyfrowa
- Edycje cyfrowe
- TEI
- AI
- Wielojęzyczność
- Wizualizacja danych

categories:
- Humanistyka cyfrowa
---

Na jakim etapie jest cyfryzacja tekstów renesansowych po dziesięcioleciach projektów z zakresu humanistyki cyfrowej? Pytanie nabiera dziś niespotykanej pilności: AI sprawia, że przygotowanie cyfrowej edycji krytycznej staje się dostępne dla osób nieprogramujących, za śmieszne pieniądze, a liczba projektów lada moment eksploduje. Zanim nadejdzie ta fala, trzeba wiedzieć, co już istnieje: w jakich językach, na jakich licencjach, w jakich formatach. To właśnie zadanie [Renascor](https://pantagrueliste.github.io/renascor/).

## Bilans w liczbach

Renascor ([v1.6.0](https://github.com/Pantagrueliste/renascor), dane na 29 listopada 2026, [DOI 10.5281/zenodo.23345610](https://doi.org/10.5281/zenodo.23345610)) kataloguje 362 zasoby cyfrowe obejmujące 71 języków, składające się na korpus 224 816 tekstów i 2,19 miliarda słów. Katalog dokumentuje także swoje odmowy: 85 odrzuconych zasobów, wraz z uzasadnieniem. Kod jest na licencji MIT, dane na CC0.

Trzy liczby podsumowują stan rzeczy:

- **53 %** zasobów jest w TEI/XML, czytelnym maszynowo formacie edytorskim humanistyki cyfrowej;
- **65 %** oferuje API lub zrzut do pobrania;
- **63 %** nie ma żadnej otwartej licencji: większość jest objęta prawem autorskim, „mieszana” albo pozbawiona jakiejkolwiek informacji.

[Atlas](https://pantagrueliste.github.io/renascor-atlas/) uzupełnia katalog o warstwę ekstrakcji: 2,22 miliona wzmianek o osobach i miejscach, wydobytych z 80 kolekcji TEI korpusu. Pomysł jest prosty: czytać sam zakodowany tekst, zamiast poprzestawać na jego wyliczeniu.

## Zdigitalizowane nie znaczy wydrukowane: porównanie z USTC

[Universal Short Title Catalogue](https://www.ustc.ac.uk) oddaje rzeczywistość europejskiego druku z lat 1450–1700: 3,40 miliona wydań, z których 1,22 miliona oznaczono jako zdigitalizowane. Gdy skrzyżować jego rozkład według języków z rozkładem korpusu Renascor, ujawniają się dwa przekłamania, i to przeciwstawne.

Pierwsze to ogromne przekłamanie anglojęzyczne:

| Język | Udział w druku (USTC) | Udział w zdigitalizowanych słowach (Renascor) | Stosunek |
| --- | --- | --- | --- |
| Angielski | 9,6 % | 63,6 % | 6,6× |
| Łacina | 32,4 % | 8,8 % | 0,27× |
| Niemiecki | 20,6 % | 3,6 % | 0,17× |

Angielski waży 6,6 raza więcej niż jego udział w druku; łacina ledwie nieco ponad ćwierć swojego. Wielkie otwarte i zakodowane kolekcje angielskie, poczynając od [EEBO-TCP](https://www.textcreationpartnership.org/), siłą rzeczy ważą bardzo dużo.

Drugie przekłamanie jest ciekawsze: językowy długi ogon jest wyraźnie nadreprezentowany. Arabski waży 466 razy więcej niż jego udział w druku, słoweński 120 razy, irlandzki 73 razy, walijski 26 razy.

Przede wszystkim 47 języków korpusu nie ma w USTC dosłownie ani jednego wydania: 11 960 tekstów i 15,7 miliona słów, całkowicie niewidocznych w bilansie druku. Są wśród nich rdzenne języki Ameryk (nahuatl, zapotecki, keczua, guarani, tupi, mapudungun, kʼicheʼ, maja jukatecki) oraz małe języki europejskie: scots (samodzielnie 8,9 miliona słów), kornijski, oksytański, sardyński, normandzki, fryzyjski.

Cyfrowość nie odzwierciedla więc hierarchii druku: przerysowuje ją na obu krańcach. Bardzo anglojęzyczna w przypadku wielkich języków, jest pionierem tam, dokąd europejski druk nigdy nie dotarł: w rękopisach kolonialnych i małych tradycjach językowych, digitalizowanych przez wyspecjalizowane projekty.

## Czego brakuje, na czym się skupić

Trzy wąskie gardła, zmierzone, a nie tylko stwierdzone:

1. **Licencje.** 63 % zasobów nie jest otwartych.
2. **Dostęp maszynowy.** Spośród 54 prześwietlonych zasobów z katalogu EMR tylko 15 dało się odczytać masowo. Pozostałe blokują przez HTTP 403, wyzwanie Anubis, Cloudflare Turnstile lub uwierzytelnianie: mechanizmy przetestowane i nazwane jeden po drugim.
3. **Format.** 47 % zasobów pozostaje wyłącznie w HTML, bez użytecznego kodowania.

Dochodzi do tego czwarte wyzwanie: zagregowanie nazwanych encji, które tak wiele projektów koduje już w izolacji.

## Dlaczego teraz

Bo AI rozsadza techniczną blokadę. To, co wymagało informatyka, warsztatu TEI i budżetu projektowego, staje się dostępne dla pojedynczego badacza: nie sama edycja krytyczna, która pozostaje pracą filologiczną, lecz łańcuch jej wytwarzania. Stawka przesuwa się zatem ku odkrywalności, licencjom i interoperacyjności: dokładnie temu, co zapewnia żywy katalog oparty na wersjonowanym korpusie, z warstwą ekstrakcji czytającą TEI. Stąd odpowiedź na pytanie postawione na wstępie: 362 zdiagnozowane zasoby, 2,19 miliarda słów, 71 języków i mapa tego, co pozostaje do zrobienia.

Katalog, korpus i Atlas są otwarte: [strona Renascor](https://pantagrueliste.github.io/renascor/), [dane na Zenodo (CC0)](https://doi.org/10.5281/zenodo.23345610), [kod na GitHubie (MIT)](https://github.com/Pantagrueliste/renascor). Każdy odrzucony zasób jest udokumentowany, a wszelkie poprawki są mile widziane.

**Źródła.** Renascor v1.6.0 (strona i `data.json`); repozytorium GitHub (MIT); Zenodo (CC0, DOI 10.5281/zenodo.23345610); `ustc_banded_2026-07-16.csv` (USTC, 1450–1700); `corpus_master.2026-11-28.v2026.11b.sqlite`; build Atlasu v2.5 (klaster Hypatia, St Andrews).

**Przyjęte przekłamania.** USTC liczy wyłącznie druk europejski, według tytułów; korpus Renascor liczy słowa, w tym rękopisy; kilka braków w USTC wynika z kodowania języków (greka starożytna/nowożytna, scots/angielski).
