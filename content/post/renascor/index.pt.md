---
title: "Em que ponto está a digitalização dos textos do Renascimento?"
subtitle: "362 recursos, 71 línguas, 2,19 mil milhões de palavras: o balanço de Renascor"

summary: >
  A IA põe a cadeia de produção de uma edição crítica digital ao alcance de um investigador sozinho, e o número de projetos vai explodir.
  Antes dessa vaga, é preciso saber o que já existe: em que línguas, sob que licenças, em que formatos.
  Renascor cataloga 362 recursos e mede, com números, o que ainda falta.

date: "2026-11-30T00:00:00Z"
lastmod: "2026-11-30T00:00:00Z"

draft: false
featured: true
machine_translated: true

image:
  caption: 'O catálogo [Renascor](https://pantagrueliste.github.io/renascor/), versão 1.6.0, dados a 29 de novembro de 2026.'
  focal_point: "Top"
  placement: 2
  preview_only: false

authors:
- clement

tags:
- Humanidades digitais
- Edições digitais
- TEI
- IA
- Multilinguismo
- Visualização de dados

categories:
- Humanidades digitais
---

Em que ponto está a digitalização dos textos do Renascimento, após décadas de projetos de humanidades digitais? A pergunta ganha hoje uma urgência inédita: a IA põe o fabrico de uma edição crítica digital ao alcance de quem não programa, por um custo irrisório, e o número de projetos vai explodir. Antes dessa vaga, é preciso saber o que já existe: em que línguas, sob que licenças, em que formatos. É esse o trabalho de [Renascor](https://pantagrueliste.github.io/renascor/).

## O balanço em números

Renascor ([v1.6.0](https://github.com/Pantagrueliste/renascor), dados a 29 de novembro de 2026, [DOI 10.5281/zenodo.23345610](https://doi.org/10.5281/zenodo.23345610)) cataloga 362 recursos digitais que cobrem 71 línguas, para um corpus de 224 816 textos e 2,19 mil milhões de palavras. O catálogo documenta também as suas recusas: 85 recursos postos de parte, com as razões. O código está sob licença MIT, os dados sob CC0.

Três números resumem o estado da questão:

- **53 %** dos recursos estão em TEI/XML, o formato de edição legível por máquina das humanidades digitais;
- **65 %** oferecem uma API ou um dump descarregável;
- **63 %** não têm qualquer licença aberta: a maioria está sob copyright, é «mista» ou não traz menção nenhuma.

O [Atlas](https://pantagrueliste.github.io/renascor-atlas/) completa o catálogo com uma camada de extração: 2,22 milhões de menções de pessoas e lugares, retiradas das 80 coleções TEI do corpus. A ideia é simples: ler o próprio texto codificado, em vez de se limitar a listá-lo.

## Digitalizado não quer dizer impresso: a comparação com o USTC

O [Universal Short Title Catalogue](https://www.ustc.ac.uk) dá a realidade do impresso europeu de 1450 a 1700: 3,40 milhões de edições, das quais 1,22 milhões assinaladas como digitalizadas. Cruzando a sua repartição por língua com a do corpus Renascor, surgem dois enviesamentos, e são opostos.

O primeiro é um enviesamento anglófono maciço:

| Língua | Parte do impresso (USTC) | Parte das palavras digitalizadas (Renascor) | Rácio |
| --- | --- | --- | --- |
| Inglês | 9,6 % | 63,6 % | 6,6× |
| Latim | 32,4 % | 8,8 % | 0,27× |
| Alemão | 20,6 % | 3,6 % | 0,17× |

O inglês pesa 6,6 vezes o seu peso no impresso; o latim, pouco mais de um quarto do seu. As grandes coleções inglesas abertas e codificadas, a começar pelo [EEBO-TCP](https://www.textcreationpartnership.org/), pesam mecanicamente muitíssimo.

O segundo enviesamento é o mais interessante: a longa cauda linguística está largamente sobrerrepresentada. O árabe pesa 466 vezes a sua parte impressa, o esloveno 120 vezes, o irlandês 73 vezes, o galês 26 vezes.

Sobretudo, 47 línguas do corpus não têm rigorosamente nenhuma edição no USTC: 11 960 textos e 15,7 milhões de palavras totalmente invisíveis no balanço do impresso. Encontram-se aí as línguas indígenas das Américas (náuatle, zapoteca, quíchua, guarani, tupi, mapudungun, kʼicheʼ, maia iucateque) e pequenas línguas europeias: o scots (8,9 milhões de palavras só ele), o córnico, o occitano, o sardo, o normando, o frísio.

O digital não reflete, portanto, a hierarquia do impresso: redesenha-a nas duas extremidades. Muito anglófono nas grandes línguas, é pioneiro onde o impresso europeu nunca chegou: os manuscritos coloniais e as pequenas tradições linguísticas, digitalizados por projetos dedicados.

## O que falta, onde concentrar

Três estrangulamentos, medidos em vez de afirmados:

1. **As licenças.** 63 % dos recursos não são abertos.
2. **O acesso por máquina.** De 54 recursos do diretório EMR passados a pente fino, apenas 15 eram legíveis em massa. Os outros bloqueiam por HTTP 403, desafio Anubis, Cloudflare Turnstile ou autenticação: mecanismos testados e nomeados um a um.
3. **O formato.** 47 % dos recursos permanecem apenas em HTML, sem codificação aproveitável.

Junta-se um quarto desafio: agregar as entidades nomeadas que tantos projetos já codificam isoladamente.

## Porquê agora

Porque a IA faz saltar o bloqueio técnico. O que exigia um informático, uma oficina TEI e um orçamento de projeto torna-se acessível a um investigador sozinho: não a edição crítica em si, que continua a ser um trabalho filológico, mas a sua cadeia de produção. O que está em jogo desloca-se, portanto, para a descoberta, a licença e a interoperabilidade: exatamente o que fornece um catálogo vivo apoiado num corpus versionado, com uma camada de extração que lê o TEI. Daí a resposta à pergunta inicial: 362 recursos diagnosticados, 2,19 mil milhões de palavras, 71 línguas e um mapa do que falta fazer.

O catálogo, o corpus e o Atlas são abertos: [sítio de Renascor](https://pantagrueliste.github.io/renascor/), [dados no Zenodo (CC0)](https://doi.org/10.5281/zenodo.23345610), [código no GitHub (MIT)](https://github.com/Pantagrueliste/renascor). Cada recurso recusado está documentado, e toda a correção é bem-vinda.

**Fontes.** Renascor v1.6.0 (sítio e `data.json`); repositório GitHub (MIT); Zenodo (CC0, DOI 10.5281/zenodo.23345610); `ustc_banded_2026-07-16.csv` (USTC, 1450-1700); `corpus_master.2026-11-28.v2026.11b.sqlite`; build Atlas v2.5 (cluster Hypatia, St Andrews).

**Enviesamentos assumidos.** O USTC só conta o impresso europeu, por títulos; o corpus Renascor conta palavras, manuscritos incluídos; algumas ausências do USTC devem-se à codificação das línguas (grego antigo/moderno, scots/inglês).
