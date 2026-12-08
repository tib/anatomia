# Anatómia

Statikus anatómiai áttekintő. Az izom-, csont- és ízületadatok a `data/` könyvtár JSON-fájljaiból töltődnek be. A három modulban testtájak szerint rendezett, kereshető kártyák jelennek meg. Nincs buildlépés és nincs Node.js-függőség.

## Helyi kipróbálás

A JSON fájl miatt az oldalt helyi statikus webszerverről nyisd meg. A repó mappájában futtasd:

```sh
python3 -m http.server 8000
```

Ezután nyisd meg a <http://localhost:8000> címet. Python beépített webszervere elegendő. Az oldal alapértelmezésben az **Izomzat** modult mutatja; a **Csontok** és **Ízületek** modulokban a jegyzetek alapján készült kártyák böngészhetők.

A **Vizsgamenü** az oldalsávból, vagy közvetlenül a <http://localhost:8000/exam.html> címen érhető el. Az `exam.md` kérdéseiből sorsol egy elméleti kérdést és egy gyakorlati feladatot; az egyes csoportok kérdései külön-külön csak a teljes készlet elfogyása után ismétlődnek. A haladás a böngészőben mentődik, az oldalon található újrakezdés gomb törli.

A **10 kérdéses kvíz** az oldalsávból, vagy a <http://localhost:8000/quiz.html> címen érhető el. A `data/quiz.json` a `/Users/tib/Yoga/!hatha/quiz.md` kérdéseit és a félkövérrel jelölt helyes válaszokat tartalmazza; a kvíz az azonos kérdésszöveggel és válaszokkal ismétlődő kérdéseket egyszer veszi figyelembe, véletlenszerűen sorsol tízet, majd beküldés után megmutatja az eredményt és a helyes válaszokat. Az adott oldalmegnyitás alatt a kérdések ismétlés nélkül fogynak el; frissítéskor új sorsolás indul a teljes készletből.

## Közzététel

A repó gyökere statikus webgyökérként használható, például GitHub Pages alatt a `main` ágból és `/ (root)` mappából.

## Képek

Az izom-, csont- és ízületkártyák illusztrációi Wikimedia Commons-képek; hálózati kapcsolat szükséges a betöltésükhöz. Minden kártya forráslinkjén (↗) elérhető az eredeti fájloldal, a szerző és a licenc. Ha egy kép nem érhető el, az oldal helyi `assets/skeleton-front.webp` ábrára vált.
