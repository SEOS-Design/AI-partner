---
term: "Copilot Studio"
former: ["Microsoft Copilot Studio"]
title: "Vad är Copilot Studio? Microsofts verktyg för egna AI-agenter"
description: "Copilot Studio är Microsofts verktyg för att bygga egna AI-agenter och arbetsflöden. Så fungerar det, så licensieras det och så vet ni när det behövs."
h1: "Vad är Copilot Studio?"
definition: "Copilot Studio är Microsofts verktyg för att bygga och förvalta egna AI-agenter och arbetsflöden, med liten eller ingen kod. Det hör till Microsoft Power Platform."
group: verktyg
guide: vad-ar-en-ai-agent
related: [copilot, power-platform, power-automate]
publishedAt: 2026-12-02
---

## Vad bygger man i Copilot Studio?

Copilot är en färdig assistent. I Copilot Studio bygger ni en egen. I december 2026 räknar [Microsofts översikt](https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio) upp tre byggstenar:

- **Agenter.** En agent är en AI-assistent som för samtal och utför uppgifter. Den följer instruktionerna ni ger den, hämtar underlag ur de kunskapskällor ni kopplar in och använder verktyg för att agera.
- **Arbetsflöden.** Ett arbetsflöde byggs i en visuell redigerare. Varje steg kan innehålla en agent, ett verktyg eller vanlig logik, och det går att lägga in steg där en människa granskar, alltså human in the loop.
- **Agentflöden.** Det är det etablerade flödesformatet i Copilot Studio, med en redigerare som liknar den i Power Automate. Ett agentflöde kan köras fristående eller användas som verktyg av en agent.

Enligt [Microsofts beskrivning av agenter](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-overview) når en agent andra system genom anslutningsprogram, REST-API:er och MCP-servrar. En färdig agent kan enligt översikten möta användarna i bland annat Teams, i Microsoft Copilot, på hemsidor och i mobilappar.

## Hur licensieras Copilot Studio?

Användningen mäts i Copilot Credits. Enligt [Microsofts licensöversikt](https://learn.microsoft.com/en-us/microsoft-copilot-studio/billing-licensing), som gäller agenter på standardmotorn (standard harness), är det den gemensamma enheten för funktionerna i Copilot Studio. Hur många credits ett svar eller en åtgärd drar beror på hur komplex uppgiften är. I december 2026 går de att köpa som förbetalda paket, genom en förköpsplan eller löpande via en Azure-prenumeration.

Med en licens för Microsoft 365 Copilot får ni också bygga agenter i Copilot Studio. Enligt samma översikt debiteras då inte viss användning av agenterna i Copilot Chat, Teams och SharePoint, när agenten körs med den inloggade användarens identitet. Med en testlicens går det att bygga och prova en agent, men inte att publicera den.

Microsoft skiljer dessutom på tre motorer som en agent kan köras på, så kallade harnesses: Microsoft Copilot, Customer Conversation och standard. Valet påverkar både funktioner och debitering. På standardmotorn börjar debiteringen när agenten är publicerad. På Microsoft Copilot-motorn dras credits enligt [Microsofts beskrivning](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/billing-credit-overview) redan när ni bygger och testar.

## När är Copilot Studio relevant för ett litet företag?

Börja i det enklare verktyget. I Microsoft 365 Copilot-appen finns [Agent Builder](https://learn.microsoft.com/en-us/plugins/agent-builder), där ni bygger en agent med egna instruktioner och egna kunskapskällor. För kunskapskällor i SharePoint krävs i december 2026 en Microsoft 365 Copilot-licens eller att företaget har slagit på betalning per användning, enligt [Microsofts licenstabell](https://learn.microsoft.com/en-us/plugins/prerequisites#agent-capabilities-and-licensing-models). Det räcker ofta för en agent som svarar på personalens frågor om rutiner.

Copilot Studio blir aktuellt när agenten också ska göra något i andra system, som att skapa ett ärende eller uppdatera en kundpost. I december 2026 stöder Agent Builder enligt Microsoft inte åtgärder mot externa tjänster. En agent som byggts där går att kopiera till Copilot Studio.

Tre saker bör vara klara innan ni publicerar.

Den första är åtkomsten. Enligt Microsofts [beskrivning av publicering](https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-fundamentals-publish-channels), som gäller agenter på standardmotorn, är alternativet Autentisera med Microsoft påslaget som standard i december 2026. Då loggar användarna in med arbetskontot (Microsoft Entra ID) i Teams, Power Apps och Microsoft Copilot. Väljer ni Ingen autentisering kan alla som har länken prata med agenten.

Den andra är behörigheterna. Agenten svarar utifrån de källor ni kopplar in, så gå igenom vem som kommer åt vad i dem.

Den tredje är kostnaden. Den följer användningen, så uppskatta volymen i förväg och bestäm vem som följer upp förbrukningen.

Vad som skiljer en agent från en chattbot och från ett vanligt flöde går vi igenom i guiden om [AI-agenter](/kunskapsbank/vad-ar-en-ai-agent).
