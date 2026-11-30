---
title: "¿Dónde está la digitalización de los textos del Renacimiento?"
subtitle: "362 recursos, 71 lenguas, 2190 millones de palabras: el balance de Renascor"

summary: >
  La IA pone la cadena de fabricación de una edición crítica digital al alcance de un investigador solo, y el número de proyectos va a explotar.
  Antes de esa ola, hay que saber qué existe ya: en qué lenguas, bajo qué licencias, en qué formatos.
  Renascor cataloga 362 recursos y mide, con cifras, lo que todavía falta.

date: "2026-11-30T00:00:00Z"
lastmod: "2026-11-30T00:00:00Z"

draft: false
featured: true
machine_translated: true

image:
  caption: 'El catálogo [Renascor](https://pantagrueliste.github.io/renascor/), versión 1.6.0, datos a 29 de noviembre de 2026.'
  focal_point: "Top"
  placement: 2
  preview_only: false

authors:
- clement

tags:
- Humanidades digitales
- Ediciones digitales
- TEI
- IA
- Multilingüismo
- Visualización de datos

categories:
- Humanidades digitales
---

¿Dónde está la digitalización de los textos del Renacimiento, tras décadas de proyectos de humanidades digitales? La pregunta adquiere hoy una urgencia inédita: la IA pone la fabricación de una edición crítica digital al alcance de quienes no programan, por un coste irrisorio, y el número de proyectos va a dispararse. Antes de esa ola, hay que saber qué existe ya: en qué lenguas, bajo qué licencias, en qué formatos. Ese es el trabajo de [Renascor](https://pantagrueliste.github.io/renascor/).

## El balance en cifras

Renascor ([v1.6.0](https://github.com/Pantagrueliste/renascor), datos a 29 de noviembre de 2026, [DOI 10.5281/zenodo.23345610](https://doi.org/10.5281/zenodo.23345610)) cataloga 362 recursos digitales que cubren 71 lenguas, para un corpus de 224 816 textos y 2190 millones de palabras. El catálogo documenta también sus rechazos: 85 recursos descartados, con las razones. El código está bajo licencia MIT; los datos, bajo CC0.

Tres cifras resumen el estado de la cuestión:

- el **53 %** de los recursos está en TEI/XML, el formato de edición legible por máquina de las humanidades digitales;
- el **65 %** ofrece una API o un volcado descargable;
- el **63 %** no tiene ninguna licencia abierta: la mayoría está bajo copyright, es «mixta» o no lleva mención alguna.

El [Atlas](https://pantagrueliste.github.io/renascor-atlas/) completa el catálogo con una capa de extracción: 2,22 millones de menciones de personas y lugares, extraídas de las 80 colecciones TEI del corpus. La idea es simple: leer el propio texto codificado, en lugar de limitarse a listarlo.

## Digitalizado no significa impreso: la comparación con el USTC

El [Universal Short Title Catalogue](https://www.ustc.ac.uk) refleja la realidad de la imprenta europea de 1450 a 1700: 3,40 millones de ediciones, de las cuales 1,22 millones figuran como digitalizadas. Al cruzar su distribución por lenguas con la del corpus Renascor aparecen dos sesgos, y son opuestos.

El primero es un sesgo anglófono masivo:

| Lengua | Parte de lo impreso (USTC) | Parte de las palabras digitalizadas (Renascor) | Ratio |
| --- | --- | --- | --- |
| Inglés | 9,6 % | 63,6 % | 6,6× |
| Latín | 32,4 % | 8,8 % | 0,27× |
| Alemán | 20,6 % | 3,6 % | 0,17× |

El inglés pesa 6,6 veces su peso en lo impreso; el latín, apenas algo más de la cuarta parte del suyo. Las grandes colecciones inglesas abiertas y codificadas, empezando por [EEBO-TCP](https://www.textcreationpartnership.org/), pesan mecánicamente muchísimo.

El segundo sesgo es el más interesante: la larga cola lingüística está ampliamente sobrerrepresentada. El árabe pesa 466 veces su parte impresa; el esloveno, 120 veces; el irlandés, 73 veces; el galés, 26 veces.

Sobre todo, 47 lenguas del corpus no tienen estrictamente ninguna edición en el USTC: 11 960 textos y 15,7 millones de palabras totalmente invisibles en el balance de lo impreso. Entre ellas están las lenguas indígenas de América (náhuatl, zapoteco, quechua, guaraní, tupí, mapudungun, kʼicheʼ, maya yucateco) y pequeñas lenguas europeas: el escocés (8,9 millones de palabras él solo), el córnico, el occitano, el sardo, el normando, el frisón.

Lo digital no refleja, pues, la jerarquía de lo impreso: la redibuja en ambos extremos. Muy anglófono en las grandes lenguas, es pionero allí donde la imprenta europea nunca llegó: los manuscritos coloniales y las pequeñas tradiciones lingüísticas, digitalizados por proyectos dedicados.

## Lo que falta, dónde concentrarse

Tres cuellos de botella, medidos en lugar de afirmados:

1. **Las licencias.** El 63 % de los recursos no es abierto.
2. **El acceso automático.** De 54 recursos del directorio EMR pasados por la criba, solo 15 eran legibles de forma masiva. Los demás bloquean mediante HTTP 403, desafío Anubis, Cloudflare Turnstile o autenticación: mecanismos probados y nombrados uno por uno.
3. **El formato.** El 47 % de los recursos sigue en HTML solo, sin codificación aprovechable.

A ello se añade un cuarto reto: agregar las entidades nombradas que tantos proyectos ya codifican de forma aislada.

## Por qué ahora

Porque la IA hace saltar el cerrojo técnico. Lo que exigía un informático, un taller TEI y un presupuesto de proyecto se vuelve accesible a un investigador solo: no la edición crítica en sí, que sigue siendo un trabajo filológico, sino su cadena de fabricación. Lo que está en juego se desplaza, por tanto, hacia el descubrimiento, la licencia y la interoperabilidad: exactamente lo que proporciona un catálogo vivo apoyado en un corpus versionado, con una capa de extracción que lee el TEI. De ahí la respuesta a la pregunta inicial: 362 recursos diagnosticados, 2190 millones de palabras, 71 lenguas y un mapa de lo que queda por hacer.

El catálogo, el corpus y el Atlas son abiertos: [sitio de Renascor](https://pantagrueliste.github.io/renascor/), [datos en Zenodo (CC0)](https://doi.org/10.5281/zenodo.23345610), [código en GitHub (MIT)](https://github.com/Pantagrueliste/renascor). Cada recurso rechazado está documentado, y toda corrección es bienvenida.

**Fuentes.** Renascor v1.6.0 (sitio y `data.json`); repositorio GitHub (MIT); Zenodo (CC0, DOI 10.5281/zenodo.23345610); `ustc_banded_2026-07-16.csv` (USTC, 1450-1700); `corpus_master.2026-11-28.v2026.11b.sqlite`; build Atlas v2.5 (clúster Hypatia, St Andrews).

**Sesgos asumidos.** El USTC solo cuenta la imprenta europea, por títulos; el corpus Renascor cuenta palabras, manuscritos incluidos; algunas ausencias del USTC se deben a la codificación de las lenguas (griego antiguo/moderno, escocés/inglés).
