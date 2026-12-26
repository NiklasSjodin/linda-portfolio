# linda-portfolio

Lindas personliga portfolio. En enda sida i ren HTML, CSS och JavaScript, utan byggsteg.

## Visa sidan

```bash
git clone https://github.com/NiklasSjodin/linda-portfolio.git
```

Öppna sedan `linda-portfolio/index.html` i en webbläsare. Inget behöver installeras och ingen server behövs. Typsnitten hämtas från Google Fonts, så utan internet visas reservtypsnitt.

## Ändra innehåll

Nästan all text finns i blocket `const CONTENT` i `index.html`. Det ligger efter all CSS, så sök efter `const CONTENT`.
Ändra texten mellan citattecknen, spara och ladda om sidan.

Skriv `\"` om du vill ha ett citattecken inne i en text. Ett ensamt `"` gör att nästan hela sidan blir tom. Felet syns i webbläsarens konsol.

- **Bilder:** lägg filen i `images/` och skriv sökvägen, t.ex. `"images/linda.jpg"`.
- **CV:** lägg PDF:en i `images/` och fyll i `cv`, t.ex. `"images/linda-ohlsson-cv.pdf"`. Knappen "Ladda ner CV" visas då automatiskt.
- **Projekt:** lägg till ett nytt objekt i `projects`. `shape` kan vara `pill`, `round`, `blob`, `cube` eller `ring`, och `color` kan vara `sky`, `pink`, `lemon` eller `pear`. `title`, `type` och `text` måste finnas med, annars står det "undefined" på sidan. `year`, `did` och `sugar` är valfria.
- **Sånt jag gillar:** ändra `likes`. `icon` kan vara `paw`, `house`, `car`, `weight`, `apple` eller `candy`.
- **CV-tidslinjen:** ändra `cvItems`, nyast först.
- **Hemliga meddelandet:** ändra `secret`. Det visas när man klickar tre gånger på hästen i sidfoten.
- **Namnet:** `name` ändrar bara de stora godisbokstäverna. Sök efter `Linda` i `index.html` för att ändra resten (sidtitel, meny, etikett, bildtext och sidfot).
- **Rubriker och knappar:** ligger utanför `CONTENT`, direkt i HTML:en och skriptet längre ner.

Lämna `cv`, `linkedin` eller ett projekts `year` tomt (`""`) för att dölja det. Är `photo` tomt visas en platshållare. Lämna inte `email` tomt, för mejlknappen finns kvar men leder ingenstans.
