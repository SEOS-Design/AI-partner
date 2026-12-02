---
term: "Affärssystem"
former: ["affärssystemet", "affärssystemen", "ERP", "ERP-system"]
title: "Vad är ett affärssystem? ERP, integration och automation"
description: "Ett affärssystem samlar ekonomi, order, lager och inköp i ett system. Så skiljer det sig från ekonomisystem och CRM, och det här krävs för integration och AI."
h1: "Vad är ett affärssystem?"
definition: "Ett affärssystem är ett program som samlar företagets kärnprocesser, som ekonomi, order, lager och inköp, i en gemensam databas. På engelska heter det ERP, enterprise resource planning."
group: automation
guide: vad-ar-rpa
related: [systemintegration, api, arendehanteringssystem]
publishedAt: 2026-12-02
---

## Vad är skillnaden mellan affärssystem, ekonomisystem och CRM?

Skillnaden är hur mycket av verksamheten systemet täcker. Ett affärssystem håller ihop de uppgifter som flera delar av företaget behöver samtidigt. När en order registreras räknas lagersaldot ner, fakturan skapas och intäkten bokförs i samma system, utan att någon för över uppgifterna.

| System | Håller reda på | Används främst av |
|---|---|---|
| Ekonomisystem | Bokföring, fakturor, betalningar och ofta lön | Ekonomifunktionen |
| CRM-system | Kontakter, affärsmöjligheter och kunddialog | Sälj och kundtjänst |
| Affärssystem | Ekonomi tillsammans med order, lager, inköp och ibland produktion | Hela företaget |

Gränserna är flytande. Många ekonomisystem har fått moduler för order och lager, och många affärssystem har en CRM-del. Det som utmärker ett affärssystem är den gemensamma databasen, där kunden, artikeln och priset finns på ett enda ställe.

## Vad krävs för att integrera affärssystemet med automation och AI?

Det avgörande är att systemet har ett API som både kan läsa och skriva uppgifter. Genom API:et kan ett annat program till exempel hämta öppna ordrar eller skapa en leverantörsfaktura. Saknas ett API återstår filimport eller en programrobot som klickar i gränssnittet. Båda är känsligare för ändringar i systemet.

Utöver API:et behövs tre saker.

- **Ett eget konto.** En automatisering eller AI-agent bör logga in med ett eget konto som bara har de rättigheter uppgiften kräver, inte med en anställds inloggning.
- **En testmiljö.** Nya flöden ska kunna provas mot en kopia av systemet innan de får röra bokföringen.
- **Rena register.** Dubbletter bland kunder och artiklar, som en människa tolkar rätt, får en automatisering att välja fel.

Åtgärder som flyttar pengar bör godkännas av en människa. En AI-agent kan matcha en inkommande leverantörsfaktura mot inköpsordern och lägga avvikelser i en kö, medan attesten ligger kvar hos en person. Arbetssättet kallas human in the loop.

## När behöver ett litet företag ett affärssystem?

Affärssystem är vanligare ju större företaget är. Enligt [SCB:s statistik över företagens it-användning](https://www.statistikdatabasen.scb.se/pxweb/sv/ssd/START__NV__NV0116__NV0116O/ElAffTab02SNI2025/) använde 31 procent av företagen med minst tio anställda ett affärssystem (ERP) 2026, i de branscher som SCB undersöker. Bland företag med 10 till 49 anställda var andelen 24 procent. Bland företag med minst 250 anställda var den 81 procent.

Ett tjänsteföretag klarar sig ofta med ett ekonomisystem och ett CRM-system. Behovet av ett affärssystem syns när företaget har lager, inköp eller tillverkning och samma order skrivs in på flera ställen. Ett alternativ är att behålla de system ni har och koppla ihop dem med systemintegration.

Inför ett byte av affärssystem bör ny automation vänta. En programrobot som är byggd mot det gamla gränssnittet måste göras om när systemet byts. Hur valet mellan API, integration och programrobot går till beskrivs i guiden om [RPA](/kunskapsbank/vad-ar-rpa).
