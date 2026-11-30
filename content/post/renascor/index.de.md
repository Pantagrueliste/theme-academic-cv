---
title: "Wie weit ist die Digitalisierung der Renaissance-Texte?"
subtitle: "362 Ressourcen, 71 Sprachen, 2,19 Milliarden Wörter: eine Bestandsaufnahme mit Renascor"

summary: >
  KI bringt die Produktionskette einer digitalen kritischen Edition in die Reichweite einzelner Forschender, und die Zahl der Projekte wird explodieren.
  Bevor diese Welle kommt, muss man wissen, was bereits existiert: in welchen Sprachen, unter welchen Lizenzen, in welchen Formaten.
  Renascor katalogisiert 362 Ressourcen und misst mit Zahlen, was noch fehlt.

date: "2026-11-30T00:00:00Z"
lastmod: "2026-11-30T00:00:00Z"

draft: false
featured: true
machine_translated: true

image:
  caption: 'Der Katalog [Renascor](https://pantagrueliste.github.io/renascor/), Version 1.6.0, Datenstand 29. November 2026.'
  focal_point: "Top"
  placement: 2
  preview_only: false

authors:
- clement

tags:
- Digital Humanities
- Digitale Editionen
- TEI
- KI
- Mehrsprachigkeit
- Datenvisualisierung

categories:
- Digital Humanities
---

Wie weit ist die Digitalisierung der Renaissance-Texte nach Jahrzehnten von Digital-Humanities-Projekten gekommen? Die Frage hat heute eine neue Dringlichkeit: KI macht die Herstellung einer digitalen kritischen Edition für Nicht-Programmierer zugänglich, zu vernachlässigbaren Kosten, und die Zahl der Projekte wird explodieren. Bevor diese Welle kommt, muss man wissen, was bereits existiert: in welchen Sprachen, unter welchen Lizenzen, in welchen Formaten. Das ist die Aufgabe von [Renascor](https://pantagrueliste.github.io/renascor/).

## Der Befund in Zahlen

Renascor ([v1.6.0](https://github.com/Pantagrueliste/renascor), Datenstand 29. November 2026, [DOI 10.5281/zenodo.23345610](https://doi.org/10.5281/zenodo.23345610)) katalogisiert 362 digitale Ressourcen in 71 Sprachen, für ein Korpus von 224.816 Texten und 2,19 Milliarden Wörtern. Der Katalog dokumentiert auch seine Ablehnungen: 85 ausgeschiedene Ressourcen, mit Begründung. Der Code steht unter MIT-Lizenz, die Daten unter CC0.

Drei Zahlen fassen die Lage zusammen:

- **53 %** der Ressourcen liegen in TEI/XML vor, dem maschinenlesbaren Editionsformat der Digital Humanities;
- **65 %** bieten eine API oder einen herunterladbaren Dump an;
- **63 %** haben keine offene Lizenz: die meisten stehen unter Copyright, sind „gemischt“ oder tragen gar keine Angabe.

Der [Atlas](https://pantagrueliste.github.io/renascor-atlas/) ergänzt den Katalog um eine Extraktionsschicht: 2,22 Millionen Erwähnungen von Personen und Orten, gewonnen aus den 80 TEI-Sammlungen des Korpus. Die Idee ist einfach: den kodierten Text selbst lesen, statt ihn nur aufzulisten.

## Digitalisiert heißt nicht gedruckt: der Vergleich mit dem USTC

Der [Universal Short Title Catalogue](https://www.ustc.ac.uk) gibt die Realität des europäischen Buchdrucks 1450–1700 wieder: 3,40 Millionen Ausgaben, davon 1,22 Millionen als digitalisiert gekennzeichnet. Kreuzt man seine Verteilung nach Sprachen mit der des Renascor-Korpus, treten zwei Verzerrungen zutage, und sie laufen in entgegengesetzte Richtungen.

Die erste ist eine massive anglophone Verzerrung:

| Sprache | Anteil am Druck (USTC) | Anteil an den digitalisierten Wörtern (Renascor) | Verhältnis |
| --- | --- | --- | --- |
| Englisch | 9,6 % | 63,6 % | 6,6× |
| Latein | 32,4 % | 8,8 % | 0,27× |
| Deutsch | 20,6 % | 3,6 % | 0,17× |

Das Englische wiegt das 6,6-Fache seines Anteils am Druck; das Lateinische kaum mehr als ein Viertel des seinen. Die großen offenen und kodierten englischen Sammlungen, allen voran [EEBO-TCP](https://www.textcreationpartnership.org/), fallen mechanisch sehr stark ins Gewicht.

Die zweite Verzerrung ist die interessantere: der sprachliche Long Tail ist stark überrepräsentiert. Das Arabische wiegt das 466-Fache seines gedruckten Anteils, das Slowenische das 120-Fache, das Irische das 73-Fache, das Walisische das 26-Fache.

Vor allem aber haben 47 Sprachen des Korpus im USTC keine einzige Ausgabe: 11.960 Texte und 15,7 Millionen Wörter, die in der Bilanz des Buchdrucks völlig unsichtbar sind. Darunter finden sich die indigenen Sprachen Amerikas (Nahuatl, Zapotekisch, Quechua, Guaraní, Tupi, Mapudungun, Kʼicheʼ, Yukatekisches Maya) und kleine europäische Sprachen: Scots (allein 8,9 Millionen Wörter), Kornisch, Okzitanisch, Sardisch, Normannisch, Friesisch.

Das Digitale spiegelt also nicht die Hierarchie des Buchdrucks wider: Es zeichnet sie an beiden Enden neu. Stark anglophon bei den großen Sprachen, ist es Pionier dort, wo der europäische Buchdruck nie hingekommen ist: bei kolonialen Handschriften und kleinen Sprachtraditionen, digitalisiert von eigens dafür gegründeten Projekten.

## Was fehlt, und worauf man sich konzentrieren sollte

Drei Engpässe, gemessen statt behauptet:

1. **Die Lizenzen.** 63 % der Ressourcen sind nicht offen.
2. **Der maschinelle Zugang.** Von 54 geprüften Ressourcen aus dem EMR-Verzeichnis ließen sich nur 15 massenhaft lesen. Die anderen blockieren mit HTTP 403, einer Anubis-Prüfung, Cloudflare Turnstile oder einer Authentifizierung: Mechanismen, einer nach dem anderen getestet und benannt.
3. **Das Format.** 47 % der Ressourcen liegen nur als HTML vor, ohne nutzbare Kodierung.

Hinzu kommt ein viertes Anliegen: die benannten Entitäten zusammenzuführen, die so viele Projekte bereits isoliert kodieren.

## Warum jetzt

Weil KI die technische Sperre sprengt. Was früher einen Informatiker, eine TEI-Werkstatt und ein Projektbudget erforderte, wird für eine einzelne Forscherin oder einen einzelnen Forscher erreichbar: nicht die kritische Edition selbst, die philologische Arbeit bleibt, sondern ihre Produktionskette. Der Einsatz verlagert sich daher auf Auffindbarkeit, Lizenz und Interoperabilität: genau das, was ein lebendiger Katalog liefert, der sich auf ein versioniertes Korpus stützt, mit einer Extraktionsschicht, die das TEI liest. Daher die Antwort auf die Eingangsfrage: 362 diagnostizierte Ressourcen, 2,19 Milliarden Wörter, 71 Sprachen und eine Karte dessen, was noch zu tun bleibt.

Katalog, Korpus und Atlas sind offen: [Renascor-Website](https://pantagrueliste.github.io/renascor/), [Daten auf Zenodo (CC0)](https://doi.org/10.5281/zenodo.23345610), [Code auf GitHub (MIT)](https://github.com/Pantagrueliste/renascor). Jede abgelehnte Ressource ist dokumentiert, und jede Korrektur ist willkommen.

**Quellen.** Renascor v1.6.0 (Website und `data.json`); GitHub-Repositorium (MIT); Zenodo (CC0, DOI 10.5281/zenodo.23345610); `ustc_banded_2026-07-16.csv` (USTC, 1450–1700); `corpus_master.2026-11-28.v2026.11b.sqlite`; Atlas-Build v2.5 (Cluster Hypatia, St Andrews).

**Bekannte Verzerrungen.** Der USTC zählt nur den europäischen Buchdruck, nach Titeln; das Renascor-Korpus zählt Wörter, Handschriften eingeschlossen; einige Lücken im USTC gehen auf die Sprachkodierung zurück (Alt-/Neugriechisch, Scots/Englisch).
