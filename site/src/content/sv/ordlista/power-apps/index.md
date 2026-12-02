---
term: "Power Apps"
former: ["Microsoft Power Apps", "PowerApps"]
title: "Vad är Power Apps? Microsofts verktyg för egna affärsappar"
description: "Power Apps är Microsofts verktyg för att bygga egna affärsappar med liten eller ingen kod. Så skiljer sig apptyperna åt, och så styr licensen vad som går."
h1: "Vad är Power Apps?"
definition: "Power Apps är Microsofts verktyg för att bygga egna affärsappar med liten eller ingen kod. Apparna körs i webbläsaren och i mobilen. Det hör till Microsoft Power Platform."
group: verktyg
guide: vad-ar-rpa
related: [power-platform, power-automate, low-code]
publishedAt: 2026-12-02
---

## Vad bygger man med Power Apps?

Ni bygger appar för det egna arbetet, till exempel en app för egenkontroller, reseräkningar eller inventering. Enligt [Microsofts översikt](https://learn.microsoft.com/en-us/power-apps/powerapps-overview) kopplas apparna till företagets data och körs i webbläsaren, på mobilen och på surfplattan.

Microsofts [introduktion för den som bygger](https://learn.microsoft.com/en-us/power-apps/maker/) beskriver två apptyper:

- **Arbetsyteappar** (canvas apps) utgår från gränssnittet. Ni placerar fält och knappar på en tom yta och kopplar dem till en datakälla, till exempel en SharePoint-lista eller ett Excel-ark.
- **Modellbaserade appar** (model-driven apps) utgår från datamodellen. Ni beskriver verksamhetens data och processer i Dataverse, och formulär och vyer byggs utifrån dem.

[Dataverse](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/data-platform-intro) är Microsofts dataplattform för affärsappar. Data lagras där i tabeller, och åtkomsten styrs med roller.

Kopplingen till andra system går genom anslutningsprogram, samma som i Power Automate. I december 2026 går det också att beskriva appen i vanlig text och låta Copilot ta fram både app och datamodell, enligt samma introduktion.

## Vilken licens krävs för Power Apps?

Det beror på vilka datakällor appen använder. Enligt Microsofts [licensfrågor för Power Platform](https://learn.microsoft.com/en-us/power-platform/admin/powerapps-flow-licensing-faq) kan företag med en Microsoft 365-licens där Power Apps ingår i december 2026 köra appar som bygger på Microsoft 365-data och standardanslutningar. Antalet appar är inte begränsat.

För premiumanslutningar, egna anslutningar och lokala datakällor krävs en fristående Power Apps-licens. Detsamma gäller appar som använder Dataverse som datakälla. Dit hör modellbaserade appar, som bygger på Dataverse. Kravet gäller varje användare som kör appen, inte bara den som bygger den.

I december 2026 heter den fristående licensen Power Apps Premium, och den gäller per användare. Den äldre Power Apps per app säljs enligt [Microsofts licensöversikt](https://learn.microsoft.com/en-us/power-platform/admin/pricing-billing-skus) sedan den 2 januari 2026 inte längre till nya kunder i alla inköpskanaler. Det går också att betala per användning genom en Azure-prenumeration. Kontrollera vad er nuvarande licens omfattar innan ni väljer datakälla.

## När är Power Apps relevant för ett litet företag?

Power Apps passar när ett arbetsmoment i dag sköts med Excel-ark, pappersblanketter eller mejl, och inget färdigt system täcker behovet. Det passar bäst när uppgifterna redan finns i Microsoft 365. Appen sköter inmatningen, och ett flöde i Power Automate kan skicka uppgifterna vidare.

Tre situationer talar för en annan lösning.

Den första är när det finns ett färdigt branschsystem som gör samma sak. Då är det oftast billigare att köpa än att bygga och förvalta själv.

Den andra är när kunder eller leverantörer ska logga in. För utåtriktade hemsidor har Microsoft en annan produkt, [Power Pages](https://learn.microsoft.com/en-us/power-pages/introduction).

Den tredje är när ingen kan ta ansvar för appen. En app som en medarbetare har byggt blir snabbt något som verksamheten är beroende av. Utse en ägare, och skriv ner vilka datakällor appen använder.

Appen löser ofta bara första steget i ett arbetsmoment. Hur resten kan automatiseras med regelstyrda flöden går vi igenom i guiden om [RPA](/kunskapsbank/vad-ar-rpa).
