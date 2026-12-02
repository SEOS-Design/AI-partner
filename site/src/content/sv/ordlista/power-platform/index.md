---
term: "Power Platform"
former: ["Microsoft Power Platform"]
title: "Vad är Power Platform? Microsofts plattform för low-code"
description: "Power Platform är Microsofts samlingsnamn för Power Apps, Power Automate, Power BI, Power Pages och Copilot Studio. Så hänger verktygen ihop."
h1: "Vad är Power Platform?"
definition: "Power Platform är Microsofts samlingsnamn för Power Apps, Power Automate, Power BI, Power Pages och Copilot Studio. Flera av verktygen delar anslutningsprogram, dataplattform och administration."
group: verktyg
guide: vad-ar-rpa
related: [power-apps, power-automate, copilot-studio]
publishedAt: 2026-12-02
---

## Vilka produkter ingår i Power Platform?

I december 2026 räknar [Microsofts dokumentation](https://learn.microsoft.com/en-us/power-platform/) upp fem produkter:

- **Power Apps** för egna affärsappar.
- **Power Automate** för automatiserade arbetsflöden.
- **Power BI** för analys och rapporter. Microsoft beskriver [Power BI](https://learn.microsoft.com/en-us/power-bi/fundamentals/power-bi-overview) som sin plattform för affärsanalys.
- **Power Pages** för utåtriktade hemsidor. Enligt [Microsofts introduktion](https://learn.microsoft.com/en-us/power-pages/introduction) är det en low-code-tjänst för att bygga och drifta sådana.
- **Copilot Studio** för AI-agenter och arbetsflöden.

Samma dokumentation räknar också upp gemensamma funktioner, bland annat AI Builder och formelspråket Power Fx.

Produkterna har egna licenser, enligt Microsofts [licensfrågor för Power Platform](https://learn.microsoft.com/en-us/power-platform/admin/powerapps-flow-licensing-faq). Den som behöver ett flöde behöver alltså inte köpa hela plattformen.

## Vad har produkterna gemensamt?

Tre saker delas mellan flera av verktygen.

Den första är anslutningsprogrammen. Ett anslutningsprogram (connector) är en färdig koppling till en tjänsts API. Enligt Microsofts [översikt över anslutningsprogram](https://learn.microsoft.com/en-us/connectors/overview) används samma anslutningsprogram i Copilot Studio, Power Automate och Power Apps.

Den andra är [Dataverse](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/data-platform-intro), Microsofts datalager för affärsdata. Data som lagras där kan användas i Power Apps, Power Automate och Power BI.

Den tredje är miljöerna. Microsoft beskriver en [miljö](https://learn.microsoft.com/en-us/power-platform/admin/environments-overview) som en plats där organisationens data, appar och flöden lagras, hanteras och delas. Varje miljö är knuten till en geografisk region. Miljöerna administreras i Power Platform admin center.

I admin center sätter administratören också [datapolicyer](https://learn.microsoft.com/en-us/power-platform/admin/wp-data-loss-prevention). De styr vilka anslutningsprogram som får användas i appar, flöden och agenter.

## När är Power Platform relevant för ett litet företag?

Har ni Microsoft 365 har ni ofta redan en del av plattformen. Vissa Microsoft 365-licenser ger enligt [Microsofts licensöversikt](https://learn.microsoft.com/en-us/power-platform/admin/pricing-billing-skus) en begränsad rätt att använda Power Apps och Power Automate. Varje organisation får dessutom automatiskt en [standardmiljö](https://learn.microsoft.com/en-us/power-platform/admin/environments-overview#default-environment). I december 2026 har alla licensierade användare rätt att bygga appar och flöden där, även de som bara har en Microsoft 365-licens.

Det är praktiskt, men det kräver några beslut.

- **Vem får bygga, och vad?** Microsoft rekommenderar i sin [vägledning för standardmiljön](https://learn.microsoft.com/en-us/power-platform/guidance/adoption/secure-default-environment) en datapolicy för den, eftersom alla anställda har åtkomst.
- **Var ska det viktiga ligga?** Enligt Microsoft är standardmiljön tänkt för experiment och enklare appar, och den bör inte användas för lösningar i produktion.
- **Vem äger lösningen?** En app eller ett flöde som verksamheten är beroende av behöver en utsedd ägare.

Börja med ett avgränsat problem och välj verktyg efter det. En app för inmatning byggs i Power Apps, ett flöde mellan system i Power Automate och en agent i Copilot Studio.

Plattformen passar bäst när arbetet redan sker i Microsoft 365. Kommer systemen från många olika leverantörer kan ett fristående verktyg som n8n eller en tjänst i kategorin iPaaS ligga närmare till hands.

Hur regelstyrd automatisering fungerar och när den är värd insatsen går vi igenom i guiden om [RPA](/kunskapsbank/vad-ar-rpa).
