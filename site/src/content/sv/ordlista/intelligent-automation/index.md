---
term: "Intelligent automation"
former: ["intelligent automatisering", "hyperautomation"]
title: "Vad är intelligent automation? RPA, AI och hyperautomation"
description: "Intelligent automation kombinerar regelstyrd automation med AI som tolkar dokument och språk. Här förklaras begreppet, hyperautomation och när det är relevant."
h1: "Vad är intelligent automation?"
definition: "Intelligent automation är regelstyrd automatisering, till exempel RPA, som kompletteras med AI i de steg som kräver tolkning av dokument, språk eller underlag för beslut."
group: automation
guide: vad-ar-rpa
related: [processautomation, automatisering, ocr]
publishedAt: 2026-12-02
---

## Hur skiljer sig intelligent automation från vanlig RPA?

Skillnaden är vad som händer när underlaget inte ser likadant ut varje gång. En programrobot följer ett manus och stannar när ett dokument har fått en ny layout. I intelligent automation tar en AI-komponent hand om just de stegen, och resten av flödet förblir regelstyrt.

Tre slags AI-steg är vanliga.

- **Dokumenttolkning.** OCR läser av texten, och en modell plockar ut belopp, datum och referenser även när två leverantörers fakturor ser olika ut.
- **Språkförståelse.** En språkmodell läser ett fritt formulerat mejl och avgör vad det gäller och vart det ska.
- **Beslutsunderlag.** Modellen föreslår en åtgärd, till exempel att godkänna en matchning, och en människa avgör det som är osäkert.

Ordningen mellan stegen är fortfarande bestämd i förväg. Det skiljer intelligent automation från en AI-agent, som själv väljer nästa steg.

Begreppet har ingen skarp gräns. Ingenjörsorganisationen IEEE gav 2017 ut [en vägledning med termer och begrepp för intelligent processautomation](https://standards.ieee.org/ieee/2755/6893/), med motiveringen att gemensamma definitioner saknades.

## Vad betyder hyperautomation?

Hyperautomation är analysföretaget Gartners ord för att kombinera flera automationstekniker i stället för att förlita sig på en enda. Hyperautomation står först på [Gartners lista över strategiska tekniktrender för 2020](https://www.gartner.com/en/newsroom/press-releases/2019-10-21-gartner-identifies-the-top-10-strategic-technology-trends-for-2020), som presenterades i oktober 2019. Där beskrivs hyperautomation som en kombination av maskininlärning, paketerad programvara och automatiseringsverktyg. Enligt Gartner började utvecklingen med RPA, men RPA ensamt räknas inte som hyperautomation.

I begreppet ingår också arbetet runt själva automationen. Processerna ska hittas, analyseras, mätas och omprövas.

Orden överlappar. Intelligent automation beskriver tekniken i ett enskilt flöde. Hyperautomation beskriver bredden, alltså flera verktyg i kombination och alla steg runt automationen.

## När är intelligent automation relevant för ett litet företag?

Det är relevant när en process till största delen följer fasta regler men fastnar på ett steg som kräver tolkning. Typiska exempel är leverantörsfakturor i olika format, beställningar som kommer som fritext i mejl och blanketter som har fyllts i för hand.

Börja med det regelstyrda. Om hela processen går att beskriva med fasta regler behövs ingen AI, och lösningen blir mer förutsägbar. Lägg till ett AI-steg först där reglerna inte räcker.

Ett AI-steg är inte lika förutsägbart som en regel. Låt därför en människa granska resultatet i början, och mät hur ofta tolkningen blir fel. Behåll granskningen för belopp och beslut som är svåra att ångra.

Ett litet företag behöver sällan en särskild plattform. Power Automate har genom AI Builder [färdiga AI-åtgärder](https://learn.microsoft.com/en-us/ai-builder/use-in-flow-overview) för bland annat fakturor och textigenkänning. De debiteras efter förbrukning. I n8n går det att lägga in [språkmodeller och agenter](https://docs.n8n.io/build/integrate-ai) i ett vanligt arbetsflöde. Hur programrobotar och AI-agenter delar på arbetet beskrivs i guiden om [RPA](/kunskapsbank/vad-ar-rpa).
