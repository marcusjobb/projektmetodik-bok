---
title: Lathund Scrum
description: "Scrum på en sida: events med tidsgränser, artefakter, Definition of Done, estimering med story points, INVEST och de vanligaste misstagen."
parent: Agilt & Scrum
nav_order: 40
---

# Lathund Scrum

Det är fredag eftermiddag, kunden ringer och undrar om Retrospective är samma sak som Review. Du vet att du har läst det. Du minns bara inte svaret. Här är sidan du öppnar då.

Det här är en lathund, inte en förklaring. Varför Scrum finns och hur en sprint hänger ihop står på sidan [Scrum](scrum.md). Rollerna är djupare beskrivna i [Roller](roller.md).

## Snabbfakta

| Egenskap | Värde |
|----------|-------|
| Tidsram | Sprint, en månad eller kortare. Samma längd varje gång |
| Resultat | Ett **Increment**: en fungerande, testad och leveransklar del av produkten |
| Källa | [Scrum Guide](https://scrumguides.org) |
| Ansvar | Teamet äger arbetet. Ingen enskild person äger det |

## Roller i en rad

| Roll | Ansvar |
|------|--------|
| **Product Owner** | Prioriterar Product Backlog, så att teamet bygger rätt sak |
| **Scrum Master** | Ser till att Scrum följs och tar bort hinder |
| **Developers** | Bygger Incrementet, planerar sprinten och ansvarar för kvaliteten |

"Developers" betyder alla som bygger: kodare, testare, designer. Det finns ingen testare som bor utanför teamet och väntar på att något ska ramla över muren.

## Artefakter

| Artefakt | Innehåll | Ägare |
|----------|----------|-------|
| **Product Backlog** | Allt som ska göras i produkten, prioriterat | Product Owner |
| **Sprint Backlog** | De objekt som valts för sprinten, plus en plan för hur de ska göras | Developers |
| **Increment** | Summan av allt som är klart | Developers |
| **Sprint Goal** | Målet för sprinten, helst en mening | Teamet |

### Definition of Done

Definition of Done (DoD) är teamets egen lista över vad "klart" betyder. Ett objekt som inte uppfyller den är inte klart, hur nära det än känns. Vanliga punkter:

- Testerna är gröna
- Koden är granskad av någon annan
- Det går att deploya
- Dokumentationen är uppdaterad

"Det funkar på min dator" är ingen punkt på listan. Det borde vara det, men det är det inte.

## Events

| Event | När | Längd (för en månads sprint) | Syfte |
|-------|-----|------------------------------|-------|
| **Sprint Planning** | Sprintens början | Max 8 timmar | Välja objekt och sätta Sprint Goal |
| **Daily Scrum** | Varje arbetsdag, samma tid | Max 15 minuter | Planera nästa dygn och lyfta hinder |
| **Sprint Review** | Sprintens slut | Max 4 timmar | Visa Incrementet och samla feedback |
| **Sprint Retrospective** | Efter Review, före nästa sprint | Max 3 timmar | Förbättra hur teamet jobbar |

Tiderna är tak, inte mål, och de blir kortare när sprinten är kortare. En sprint på en vecka behöver inte en åtta timmar lång planering. (Om den ändå tar åtta timmar är det en signal om något annat.)

**Review eller Retro?** Review handlar om *produkten*. Retro handlar om *arbetssättet*. Review är för kunden, Retro är för teamet.

### Daily Scrum: vanligt format

Många team går igenom tre frågor. Scrum Guide kräver dem inte, men de fungerar:

1. Vad blev klart sedan förra mötet?
2. Vad gör vi härnäst?
3. Vilka hinder finns?

Mötet är till för teamet. Det är ingen statusrapport till Scrum Mastern.

### Retro: Start, Stop, Continue

| Kategori | Fråga |
|----------|-------|
| Start | Vad ska vi börja göra? |
| Stop | Vad ska vi sluta göra? |
| Continue | Vad funkar och ska vi fortsätta med? |

Tavlan för det finns på sidan [Retro- och standup-tavlor](../diagram/retro-och-standup.md).

## Estimering

**Story points** mäter storlek och komplexitet, inte tid. Skalan är oftast Fibonacci-talen, eftersom glappen mellan talen tvingar fram ett val i stället för falsk precision. (Är det verkligen en 6:a och inte en 7:a? Nej. Det är en 5:a eller en 8:a.)

| Poäng | Ungefärlig storlek |
|-------|--------------------|
| 1 | Mycket litet |
| 2 | Litet |
| 3 | Medel |
| 5 | Stort |
| 8 | Mycket stort |
| 13 | För stort. Bryt ner det |

**Planning Poker:** alla väljer ett kort samtidigt, så att ingen hinner ankra sig i någon annans siffra. Skiljer sig korten mycket förklarar den med högst och den med lägst poäng sina skäl, och sedan röstar teamet igen.

**Velocity** är summan av story points för de objekt som blev *klara* under en sprint. Den hjälper teamet att planera nästa sprint. Den är ett underlag, inte ett mål, och den ska aldrig användas för att jämföra team.

## User stories

En user story beskriver en funktion ur användarens perspektiv. Formen och varför den ser ut så finns på sidan [User story och MVP](../begrepp/user-story-och-mvp.md). Här är kontrollistan och en mall.

### INVEST

En bra story uppfyller INVEST:

| Bokstav | Betydelse |
|---------|-----------|
| **I** | Independent: kan byggas separat |
| **N** | Negotiable: kan diskuteras och ändras |
| **V** | Valuable: ger värde för en användare |
| **E** | Estimable: går att uppskatta |
| **S** | Small: får plats i en sprint |
| **T** | Testable: går att verifiera |

### Mall

```markdown
# US-001: Inloggning

**Som** användare
**vill jag** logga in med e-post och lösenord
**så att** jag kommer åt mitt konto

**Acceptanskriterier**

- Given en registrerad användare
  When jag skickar rätt uppgifter
  Then får jag en token och status 200

**Story points:** 5
```

## Jämförelser

| Jämför | Skillnad |
|--------|----------|
| Product Backlog och Sprint Backlog | Product Backlog är hela produkten. Sprint Backlog är det som ska göras nu |
| Sprint Review och Retrospective | Review handlar om produkten. Retro handlar om arbetssättet |
| Story points och timmar | Points är relativ storlek. Timmar är en tidsuppskattning |
| Increment och Sprint Goal | Increment är det som blev klart. Sprint Goal är det ni siktade på |

## Vanliga misstag

- **Sprint Goal med tre mål.** Då går det inte att avgöra om sprinten lyckades. Välj ett.
- **Halvfärdigt räknas som klart.** Bara det som uppfyller Definition of Done ingår i Incrementet.
- **Daily Scrum som rapport till ledaren.** Teamet pratar med varandra.
- **Retro utan åtgärder.** Varje retro ska ge minst en konkret förändring till nästa sprint. Annars var det bara en fika.
- **Velocity som prestationsmått.** Då börjar teamet blåsa upp sina poäng, och siffran slutar betyda något.

## Termer

| Term | Betydelse |
|------|-----------|
| **Sprint** | En tidsbegränsad period där ett Increment skapas |
| **Increment** | Summan av alla färdiga objekt i produkten |
| **Product Backlog** | Prioriterad lista över allt som kan göras i produkten |
| **Sprint Goal** | Det enda målet teamet siktar på under sprinten |
| **User story** | En funktion beskriven ur användarens perspektiv |
| **Story point** | Relativ enhet för storlek och komplexitet |
| **Velocity** | Story points som blev klara per sprint |
| **Definition of Done** | Kriterierna för att ett objekt är klart |
| **Impediment** | Ett hinder som stoppar arbetet |

Alla termer, och många fler, finns i [Ordlistan](../ordlista/Metodik.md).
