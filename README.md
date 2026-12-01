# Sagoappen

Sagoappen hjälper barn från förskolan till åk 3 att bygga en egen saga i fyra steg: vem,
problem, lösning och slut. Barnet väljer ett tema, lägger bilder på varje station, skriver
text och kan få tips av trollet Trollis.

**Spela:** https://sagoverkstan.skolappar.org · En del av [Skolappar](https://www.skolappar.org) – pedagogiska appar av föräldrar · öppen källkod (MIT)

![Sagoappen](public/kort.png)

Körs fristående.

## Vad du kan göra

- **Välj tema**: Klassisk saga, Djur & natur eller Äventyr. Varje tema har egna bilder för
  karaktärer, platser, föremål, problem, handlingar och slut.
- **Bygg sagan i fyra stationer** (Vem?, Problem, Lösning, Slut): dra en bild till en station,
  eller tryck på bilden och sedan på stationen (fungerar med fingret på iPad).
- **Skriv text** till varje station.
- **Trollis hjälper till**: *Tips*, *Fråga mig*, *Trollstaven* (ger ett textförslag) och
  *Förbättra*. Svaren skapas lokalt av regler och ordlistor, inte av en AI-tjänst.
- **Läs upp** en station eller hela sagan (se Integritet).
- **Exempelsagor** att läsa eller kopiera och bygga vidare på.
- **Mina sagor**: spara, öppna igen och ta bort.

## Kom igång

```bash
npm install
npm run dev        # utvecklingsserver
npm run build      # produktionsbygge till dist/
npm run build:dev  # bygge i utvecklingsläge
npm run preview    # förhandsgranska bygget
npm run lint       # eslint
```

Appen är statisk: `npm run build` ger `dist/`, och den läggs ut som en webbplats utan egen server.

## Integritet

- Inget konto, ingen inloggning, inga kakor och ingen analys.
- Sagorna sparas bara i webbläsaren, i `localStorage` under nyckeln `sagoappen-stories`.
- Trollis svar och alla ljudeffekter skapas lokalt.
- Typsnittet Fredoka följer med appen (`public/fonts/`). Nunito ligger också med som reserv.
- **Uppläsning** är det enda som går över nätet. Texten skickas till Shipholm
  (`POST https://api.shipholm.com/speak`), som läser upp den med sin egen svenska röst (Piper,
  öppen källkod, på svenska servrar). Ingen nyckel behövs, men bara appens egen adress får använda
  den – lokalt (`npm run dev`) fungerar allt utom uppläsningen. Högst 3 000 tecken per anrop
  (längre sagor skickas i delar) och ett antal uppläsningar per besökare och dag.

## Struktur

```
index.html                    startskärm, metadata
src/
  pages/Index.tsx             växlar mellan start, temaval, byggare och förhandsvisning
  components/story/           startskärm, temaval, byggare, bildbibliotek, Trollis, förhandsvisning
  data/themes.ts              teman, bilder och de fyra stationerna
  data/demoStory.ts           exempelsagor
  lib/trollis.ts              Trollis svar, helt lokalt
  hooks/useStories.ts         sparade sagor (localStorage)
  hooks/useNarration.ts       uppläsning via Shipholms röst (POST /speak)
  hooks/useSound.ts           små ljudeffekter med Web Audio
```

## Licens

MIT – se [LICENSE](LICENSE).

## Play it

**https://sagoappen.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/c2db2d44-754e-4b37-aeaf-ecb657f861fe

> Bygg en egen saga i fyra steg: vem, problem, lösning och slut. Dra in bilder, skriv text och få tips av Trollis – allt sker i webbläsaren, utan konto och utan nät.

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

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
