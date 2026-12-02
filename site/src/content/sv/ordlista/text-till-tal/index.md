---
term: "Text till tal"
former: ["text-till-tal", "talsyntes", "talsyntesen", "TTS"]
title: "Vad är text till tal? Så fungerar talsyntes med AI"
description: "Text till tal gör om skriven text till en syntetisk röst. Så fungerar talsyntes, vad den används till i ett företag och vad som gäller för klonade röster."
h1: "Vad är text till tal?"
definition: "Text till tal är teknik som omvandlar skriven text till syntetiskt tal. Den kallas också talsyntes eller TTS och används i röstassistenter, uppläsningsfunktioner och talböcker."
group: ai-teknik
guide: ai-assistent
related: [taligenkanning, rostassistent, deepfake]
publishedAt: 2026-12-02
---

## Hur fungerar text till tal?

Text till tal räknar ut hur en text ska låta och skapar sedan ljudet. Först tolkas texten. Siffror, förkortningar och datum skrivs ut som ord, och systemet avgör uttal och betoning. Därefter skapar en modell själva ljudvågen. Tekniken kallas också talsyntes, och på engelska text-to-speech eller TTS.

Äldre talsyntes klippte ihop inspelade ljudbitar eller räknade fram ljudet med enklare modeller. Dagens röster skapas av neurala nätverk som har tränats på inspelat tal. Ett tidigt exempel är [WaveNet](https://arxiv.org/abs/1609.03499) från 2016, som bygger upp ljudvågen en mätpunkt i taget. I forskarnas lyssnartester bedömdes rösten som betydligt mer naturlig än de bästa äldre systemen.

Text till tal är motsatsen till taligenkänning, som gör om tal till text.

## Vad används talsyntes till?

- **Uppläsning.** Artiklar, dokument och hemsidor läses upp för den som har svårt att läsa eller hellre lyssnar.
- **Telefoni.** En röstassistent använder talsyntes för att läsa upp sina svar.
- **Utbildning och film.** En instruktionsfilm får berättarröst utan studio, och rösten kan göras om när manuset ändras.
- **Talböcker.** Myndigheten för tillgängliga medier, MTM, gör [fler än 1 000 talböcker med talsyntes](https://www.mtm.se/produkter-och-tjanster/for-talboksproducenter/talbocker-gors-med-manskliga-roster-eller-talsyntes/) varje år. Sedan våren 2025 använder myndigheten neurala talsyntesröster för vissa av dem.

## När är text till tal relevant för ett litet företag?

Tekniken är relevant när information ska nå människor som lyssnar i stället för att läsa. Det kan vara kunder i telefon, medarbetare som får instruktioner i bilen eller besökare som behöver få en text uppläst. Tre saker är bra att tänka på.

Den första är uttalet. Kontrollera att rösten finns på svenska, och testa egennamn, produktnamn, siffror och förkortningar innan ni publicerar något. MTM beskriver att de lägger in uttal för speciella ord i ett lexikon som rösten sedan använder. Många tjänster har en liknande funktion.

Den andra är märkningen. Enligt artikel 50.2 i [AI-förordningen](https://eur-lex.europa.eu/eli/reg/2024/1689/oj/swe) ska leverantörer av AI-system som genererar syntetiskt ljud se till att utdata märks i ett maskinläsbart format. Kravet tillämpas sedan den 2 augusti 2026. För system som fanns på marknaden före den dagen gav [förordning (EU) 2026/1744](https://eur-lex.europa.eu/eli/reg/2026/1744/oj/swe) leverantören tid till den 2 december 2026. Skyldigheten ligger på leverantören av tjänsten, inte på er som bara använder den. Bygger ni en egen röstassistent och tar den i bruk i eget namn kan ni själva räknas som leverantör. Talar rösten direkt med kunder ska det enligt artikel 50.1 också framgå att de talar med ett AI-system, om det inte är uppenbart.

Den tredje är röstkloning. En röst kan efterliknas utifrån en kort inspelning. OpenAI beskrev 2024 en modell som behöver [ett ljudprov på 15 sekunder](https://openai.com/index/navigating-the-challenges-and-opportunities-of-synthetic-voices/). Klona därför bara röster med skriftligt samtycke från personen. En klonad röst som kan uppfattas som personens egen är en deepfake enligt AI-förordningen, även om syftet inte är att vilseleda. Då gäller upplysningskravet i artikel 50.4.

Hur röst, språkmodell och system hänger ihop beskriver vi i guiden om [AI-assistenter](/kunskapsbank/ai-assistent).
