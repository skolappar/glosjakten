# Glosjakten

Glosjakten is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://glosjakten.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/glosjakten

> Hör och läs ett engelskt ord och peka på rätt bild. Tre nivåer: ordet och bilden, bilden och tre ord som stavas nästan likadant, och till slut en enkel engelsk mening med en lucka. Tjugofyra vardagsord, åtta per runda. Engelska åk 4–6, gratis och utan inloggning.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Hör och läs ett engelskt ord och peka på rätt bild. Tre nivåer: ordet och bilden, bilden och tre ord som stavas nästan likadant, och till slut en enkel engelsk mening med en lucka. Tjugofyra vardagsord, åtta per runda. Engelska åk 4–6, gratis och utan inloggning.

![Glosjakten](public/kort.png)

**Spela:** https://glosjakten.skolappar.org · **På Skolappar:** [skolappar.org/app/glosjakten](https://www.skolappar.org/app/glosjakten) · öppen källkod (MIT)

## Om appen

Glosjakten är ett färdigt ordspel i engelska för åk 4–6 – inget att sätta upp, inga konton, ingen reklam.

Tjugofyra vanliga engelska ord ur vardagen – hemmet, maten, djuren, skolan – i tre nivåer:
1. Ordet syns och läses upp på engelska. Peka på bilden som visar det.
2. Bilden syns. Peka på rätt engelskt ord bland tre som stavas nästan likadant (cat – car – cap).
3. En enkel engelsk mening med en lucka: "I drink milk from a ___." Peka på bilden som saknas.

Åtta ord per runda. Efter varje svar sägs och skrivs ordet med sin svenska betydelse ("sun – solen"), så barnet hör ordet en gång till. Fel svar kostar inget: Kotten funderar, ordet sägs igen och efter två försök visas rätt bild. Rundan slutar med antal stjärnor och "berätta för en vuxen vilka engelska ord du kan nu".

Allt som sägs står också skrivet, så appen fungerar i ett klassrum där ljudet är avstängt. Alla bilder ritas i koden – inga bildfiler, inget som hämtas utifrån. Ljudreglage finns, och appen följer inställningen för reducerad rörelse.

## Läroplanen

Glosjakten följer Lgr22 och tränar det här centrala innehållet:

- **Engelska, åk 4–6 – Kommunikationens innehåll:** Ämnesområden som är välbekanta för eleverna. (EN.4-6.1.1)
- **Engelska, åk 4–6 – Lyssna och läsa – reception:** Tydligt talad engelska och enkla texter som är instruerande, beskrivande och kontaktskapande, från olika medier. (EN.4-6.2.1)

## Om Skolappar

Glosjakten är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Glosjakten körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.mjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
