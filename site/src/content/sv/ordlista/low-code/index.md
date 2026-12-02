---
term: "Low-code"
former: ["low code", "no-code", "no code", "lågkod"]
title: "Vad är low-code och no-code? Skillnaden och gränserna"
description: "Low-code och no-code är verktyg där appar och flöden byggs visuellt med lite eller ingen kod. Så skiljer de sig åt, vad de passar för och var gränsen går."
h1: "Vad är low-code?"
definition: "Low-code är verktyg där appar och automatiserade flöden byggs visuellt, med färdiga byggblock och bara lite kod. No-code är samma idé helt utan kod."
group: arbetssatt
guide: vad-ar-rpa
related: [power-apps, n8n, power-automate]
publishedAt: 2026-12-02
---

## Vad är skillnaden mellan low-code och no-code?

Skillnaden är om det går att skriva kod när byggblocken inte räcker. I båda fallen byggs lösningen på en visuell yta, av färdiga delar som formulär, tabeller, utlösare och kopplingar till andra system.

| | No-code | Low-code |
|---|---|---|
| Byggs av | Den som kan verksamheten | Verksamheten, ofta med stöd av en utvecklare |
| När byggblocken inte räcker | Arbetet stannar eller flyttas till ett annat verktyg | Egen kod eller ett API-anrop fyller luckan |
| Vanlig användning | Formulär, enkla appar och enkla flöden | Interna appar och flöden som rör flera system |

Gränsen är flytande. Samma verktyg kan vara no-code för en enkel uppgift och low-code för en svår. På svenska förekommer också ordet lågkod. Microsoft beskriver [Power Apps](https://learn.microsoft.com/sv-se/power-apps/powerapps-overview) som ett sätt att skapa affärsappar utan att skriva kod, med möjlighet för utvecklare att bygga ut dem med kod. Power Automate och n8n är motsvarande verktyg för arbetsflöden.

Analysföretaget Forrester använde ordet low-code i [en rapport från juni 2014](https://www.forrester.com/report/New-Development-Platforms-Emerge-For-CustomerFacing-Applications/RES113411). Rapporten beskriver plattformar som gör leveransen av appar snabbare genom att kraftigt minska mängden handskriven kod.

## Vad passar low-code för?

Low-code passar för interna lösningar med tydliga regler och begränsad omfattning. Det kan vara en app för avvikelserapporter, ett godkännandeflöde för inköp eller en koppling som flyttar formulärsvar till CRM-systemet.

Fördelen är tiden från idé till fungerande lösning. Den som kan processen kan bygga själv, utan att först förklara den för en utvecklare. Low-code fungerar också för ett proof of concept, där en idé prövas innan den får kosta mer.

Low-code passar sämre när lösningen är affärskritisk, har många användare eller kräver logik som verktyget inte är byggt för. Då växer undantagen tills lösningen är svårare att underhålla än vanlig kod.

## Var går gränsen för ett litet företag?

Gränsen går sällan vid tekniken. Den går vid tre frågor om ägande.

- **Underhåll.** Ett flöde är ett system som ska förvaltas. Någon måste märka när det slutar fungera och kunna rätta det, även när den som byggde det har slutat.
- **Behörigheter.** Ett flöde arbetar med inloggningar till andra system. I Microsoft Power Platform har alla licensierade användare, även de med enbart Microsoft 365-licens, rollen miljöskapare i standardmiljön och kan därmed skapa appar och flöden där, enligt [Microsofts dokumentation](https://learn.microsoft.com/sv-se/power-platform/admin/environments-overview).
- **Skugg-IT.** Storbritanniens nationella cybersäkerhetscenter NCSC beskriver [skugg-IT](https://www.ncsc.gov.uk/guidance/shadow-it) som okända tillgångar som används i organisationens arbete. Enligt NCSC beror det sällan på ont uppsåt.

En enkel förteckning räcker långt. Skriv upp vilka appar och flöden som finns, vem som äger dem och vilka system de rör. Bestäm samtidigt vilka verktyg som är godkända, och skriv in det bredvid företagets AI-policy. När ett regelstyrt flöde räcker och när det behövs en programrobot beskrivs i guiden om [RPA](/kunskapsbank/vad-ar-rpa).
