# Slumplabbet

Slumplabbet is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://slumplabbet.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/slumplabbet

> Simulera tusentals kast och se slumpen bli förutsägbar. Räkna sannolikhet med två tärningar och träddiagram, och avgör om ett spel är rättvist.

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

Simulera tusentals kast och se slumpen bli förutsägbar. Räkna sannolikhet med två tärningar och träddiagram, och avgör om ett spel är rättvist.

![Slumplabbet](https://www.skolappar.org/images/14bbf67bf9529b83beb8e09683fcae3b.png)

**Spela:** https://slumplabbet.skolappar.org · **På Skolappar:** [skolappar.org/app/slumplabbet](https://www.skolappar.org/app/slumplabbet) · öppen källkod (MIT)

## Om appen

Slumplabbet låter eleverna i åk 7–9 upptäcka sannolikhet genom experiment. I Den hemliga påsen simulerar de upp till 5 000 försök och ser den relativa frekvensen närma sig sannolikheten i ett diagram. Med den uppskattar de vad en dold påse, ett lyckohjul, en fusktärning eller ett böjt mynt innehåller. Sedan räknar de exakt: de markerar gynnsamma utfall bland de 36 med två tärningar, väljer grenar i träddiagram med och utan återläggning och avgör med väntade poäng om ett spel är rättvist. Svaren visas som bråk, decimaltal och procent, och en station med simuleringar visar varför slumpen inte minns något (spelarens misstag).

Lgr22: MA.7-9.4.1, MA.7-9.4.2, MA.7-9.1.4. Gratis, utan konto och utan reklam.

## Läroplanen

Slumplabbet följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 7–9 – Taluppfattning och tals användning:** Matematiska lagar och regler samt deras användning vid beräkningar med tal i bråk-, decimal- och potensform. (MA.7-9.1.4)
- **Matematik, åk 7–9 – Sannolikhet och statistik:** Sannolikhet och metoder för att beräkna sannolikhet i olika situationer. Bedömningar av risker och chanser utifrån datorsimuleringar och statistiskt material. (MA.7-9.4.1)
- **Matematik, åk 7–9 – Sannolikhet och statistik:** Kombinatoriska principer och hur de kan användas i olika situationer. (MA.7-9.4.2)

## Om Skolappar

Slumplabbet är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Slumplabbet körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
python3 -m http.server 8080
```

## Stationer

1. **Sannolikhetslinjen** – dra en markör till sannolikheten på en linje 0–1 (påsar, tärning, lyckohjul, kortlek,
   procent i vardagen); svaret visas som bråk, decimaltal och procent.
2. **Den hemliga påsen** – simulera upp till 5 000 försök med en dold påse, ett lyckohjul, en fusktärning och ett
   böjt mynt; se den relativa frekvensen i ett diagram och uppskatta sannolikheten.
3. **Två tärningar** – markera gynnsamma utfall i tabellen med alla 36 utfall och räkna ut sannolikheten.
4. **Träddiagrammet** – välj grenarna som hör till en händelse, multiplicera längs grenen och addera grenarna
   (med och utan återläggning, oberoende försök).
5. **Rättvist spel?** – simulera 100 omgångar och avgör sedan med väntade poäng om ett spel är rättvist.
6. **Slumpen minns inget** – spelarens misstag och "het hand", med simuleringar som visar att slumpen inte minns.
7. **Slutprovet** – åtta blandade frågor ur en bank med 26, med förklaring efter varje svar.

## Integritet

Inget konto, ingen reklam. Stjärnor och ljudval sparas bara i `localStorage`. Den enda externa filen är
Skolappars `kotten.js` (anonyma räkningar av omgångar).

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
