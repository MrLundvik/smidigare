# Smidigare

Ett rörlighetsprogram för hemmabruk, byggt för en otränad och stel kropp, med lite extra fokus på golf. Appen ger ett dagligt pass på max 45 minuter, loggar det du gör och anpassar övningarna efter hur det går.

Allt ligger i en enda HTML-fil. Det finns ingen server, inget konto och inget byggsteg.

**Adress:** <https://mrlundvik.github.io/smidigare/>

## Installera på telefonen

1. Öppna adressen ovan i **Chrome** på telefonen.
2. Välj menyn **⋮ → Installera app** (eller *Lägg till på startskärmen*).

Appen startar sedan som en vanlig app och fungerar även utan internet.

Repot är publikt eftersom GitHub Pages är gratis för publika repon. Ingen träningsdata hamnar i repot.

## Var sparas mina data?

All data sparas **lokalt i webbläsaren på telefonen** (localStorage), aldrig på GitHub.

- **Säkerhetskopia till Google Drive:** gå till **Inställningar → Säkerhetskopia till Google Drive → Spara till Google Drive**. Välj *Drive* i Androids delningsmeny och sedan mapp. Appen påminner dig om det har gått mer än 7 dagar sedan senaste kopian.
- **Återställ** (ny telefon eller rensad webbläsare): gå till **Återställ från fil** och välj filen i Drive i filväljaren. Poster som redan finns läggs inte till två gånger.
- Som reserv går det också att kopiera säkerhetskopian som text.
- Versionen på claude.ai sparar sina data separat, på ditt Claude-konto. Data kan flyttas mellan versionerna med samma säkerhetskopia.

## Programmet

| Dag | Pass |
|---|---|
| Mån | Ben och höft: styrka i fullt rörelseomfång + höftrörlighet |
| Tis | Rörlighet |
| Ons | Överkropp och bål + ned och upp från golvet |
| Tor | Rörlighet |
| Fre | Golf och rotation |
| Lör | Lätt pass + promenad |
| Sön | Vila |

Det finns också ett eget pass, **Före golfrundan**, med cirka 10 min dynamisk uppvärmning före spel.

- **Faser:** Fas 1 (v. 1–4) 2 × 30 s stretch och 2 × 8–10 styrka. Fas 2 (v. 5–8) 2 × 45 s och 2 × 10–12. Fas 3 (v. 9–16) 2 × 60 s och 3 × 10–12. Du går upp en fas efter 4 veckor om du har tränat minst cirka 3 dagar i veckan.
- **Övningssteg:** varje övning har 3 steg. Tre gånger *Lätt* i rad flyttar den upp ett steg. *Tungt* två gånger, eller *Gjorde ont*, flyttar den ned ett steg. Steg som kräver golvet är spärrade tills du slår på det i inställningarna.
- **Tester var 4:e vecka:** sitt och räck, rygg-klia och 30 s uppresning (Senior Fitness Test), sittande rotation, enbensstående, valfritt sitting-rising test, vikt och midjemått. Ett sparat test går att ändra eller radera under *Testtillfällen*. Tester som kan bli negativa har en ±-knapp, eftersom sifferknappsatsen på Android ofta saknar minustecken.
- **Missade pass:** veckoschemat visar för varje dag vilket pass som var tänkt och vilket det blev. Missar du ett pass är det förvalt nästa dag, så att du kommer i fas igen, och du kan alltid välja ett annat pass i listan. Varje sparat pass bockar av den tidigaste dagen i veckan med samma pass som inte är gjord. Före golfrundan räknas inte. Veckan börjar om på måndagen.
- **Påbörjade pass sparas:** det du fyller i under ett pass sparas i telefonen efter varje tryck. Stängs appen innan du har sparat, öppnas passet igen samma dag. Ett pass från en tidigare dag visas som pausat överst under Idag, med *Fortsätt och spara* och *Släng*. Längst ned i passet väljer du vilken dag det ska sparas på, upp till 13 dagar bakåt. Gäller passet en dag som redan varit kan du markera de övningar du inte minns som gjorda utan betyg. De räknas som gjorda men flyttar inte stegen. Tiden för passet räknas bara medan du fyller i, så en paus på flera dagar räknas inte in.
- **Sjukdom:** välj *Har du varit sjuk?* under Idag (appen frågar själv efter 5 dagar utan pass) och ange första och sista sjukdagen och om du hade feber. Sjukdagarna räknas inte som missade pass, förvalls inte nästa dag och pausar fasen, och följsamheten räknas bara på friska dagar. Efteråt är det lätta passet förvalt i 3 dagar efter feber, annars 1 dag, och appen påminner om att vänta med intervaller och backar. Sjukperioder går att ändra och ta bort under Inställningar. Perioden delas med [Stångloggen](https://mrlundvik.github.io/stangloggen/) via en gemensam post i telefonens lagring (`traning.sjuk`), så att den andra appen frågar om du vill lägga in samma period.
- **Promenader** ligger utanför 45-minuterstaket. Du väljer vilken dag promenaden gjordes, upp till 13 dagar bakåt. Veckomålen är 2 intervallpromenader och 1 promenad i backe eller trappor, och det finns en inbyggd intervallguide. Timern visar både tiden för det aktuella momentet och den totala tiden kvar, som räknar ned till 0 när guiden är klar.
- **Bilder:** varje övningssteg har en länk under *Så gör du* som öppnar en bildsökning på Google. Sökträffarna kan visa varianter, så texten gäller om de skiljer sig.
- **Dags att uppdatera:** när de flesta övningar är på högsta steget, eller efter 8 veckor i fas 3, säger appen till. Den ger då en sammanfattning som du kan klistra in hos Claude för att få nästa nivå.

## Uppdatera appen

Appen publiceras med GitHub Pages från grenen `main`, mappen `/` (root). Ändringar som pushas till `main` ligger ute efter en till två minuter.

1. Ersätt `index.html` i repot med den nya versionen.
2. Öka versionen i `sw.js` (`const CACHE = "smidigare-v9"` → `v10`).

Telefonen hämtar den nya versionen nästa gång appen öppnas med internet. Ibland behöver appen stängas och öppnas en gång till.

## Kunskapsunderlag

- ACSM:s riktlinjer för rörlighetsträning (2–3 dagar/vecka som minimum, dagligen mest effektivt; 30–60 s håll)
- WHO:s riktlinjer för fysisk aktivitet 2020 (150–300 min måttlig aktivitet, styrka minst 2 dagar, balans för äldre)
- Thomas m.fl. 2018: dos–respons för stretching (minst 5 min per muskelgrupp och vecka)
- Feland m.fl. 2001: 60 s håll ger större effekt hos äldre
- Afonso m.fl. 2021: styrketräning ger rörlighetsvinster jämförbara med stretching
- Rikli & Jones: Senior Fitness Test; Araújo: sitting-rising test

## Viktigt

Appen ersätter inte vård. Rådfråga läkare eller fysioterapeut innan du börjar om du har hjärt- eller kärlsjukdom, högt blodtryck, diabetes eller nyligen har opererats. Avbryt vid bröstsmärta, yrsel, ovanlig andnöd eller skarp, strålande smärta.
