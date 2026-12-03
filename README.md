# RideShare Mobile

RideShare u mundëson studentëve të gjejnë udhëtime për në AAB. Udhëtari kërkon një vend, shoferi pronar e pranon kërkesën dhe të dy shohin statusin dhe vendet e lira. Aplikacioni përfshin zgjedhjen e vendtakimit, preferimet, njoftimet dhe një listë për lexim pa internet.

[Demoja publike HTTPS në Vercel](https://rideshare-mobile-sage.vercel.app)

## Teknologjitë

Next.js App Router, React, TypeScript, NextAuth me GitHub OAuth, Neon PostgreSQL dhe Vitest. Projekti është në `aplikacioni/`.

## Nisja lokale

1. Nga rrënja e repository-t, instalo varësitë.

   ```sh
   cd aplikacioni
   npm ci
   ```

2. Kopjo `.env.example` te `.env.local` në `aplikacioni/` dhe plotëso vlerat private.

   | Variabla | Përdorimi |
   | --- | --- |
   | `DATABASE_URL` | Lidhja me databazën Neon PostgreSQL |
   | `GITHUB_ID`, `GITHUB_SECRET` | Kredencialet e GitHub OAuth App |
   | `NEXTAUTH_SECRET` | Çelësi i sesioneve NextAuth |
   | `NEXTAUTH_URL` | Adresa bazë e aplikacionit |

   Përdor adresën bazë `http://localhost:3000` lokalisht dhe konfiguro callback-in `http://localhost:3000/api/auth/callback/github` në GitHub OAuth App. Në Production, përdor domenin HTTPS të demonstrimit për adresën bazë dhe callback-in përkatës. Mbaji vlerat private në `.env.local` ose në konfigurimin e mjedisit në Vercel.

3. Për një databazë të re të zhvillimit, apliko në rend `schema.sql`, `schema-java05.sql`, `schema-java09.sql`, `schema-java10.sql`, `schema-java11.sql` dhe `schema-java12.sql`. Përdor një databazë testimi dhe profile fiktive.
4. Nise aplikacionin dhe hap [localhost:3000](http://localhost:3000).

   ```sh
   npm run dev
   ```

## Testet dhe build-i

Ekzekuto komandat nga `aplikacioni/`.

```sh
npm test
npm run lint
npm run build
npx --no-install tsc --noEmit
```

Me serverin lokal aktiv dhe databazën e provës të konfiguruar, `node --env-file=.env.local scripts/test-java12.mjs` ekzekuton dërgimin, pranimin, refuzimet dhe garën për vendin e fundit përmes API-së reale. Skripti krijon dhe pastron të dhëna fiktive. Për provën në Edge, `RIDESHARE_PLAYWRIGHT_MODULE` duhet të tregojë te `index.mjs` i një instalimi ekzistues të Playwright.

## Kufizimet

- Për kërkesat, pranimet, preferimet dhe njoftimet nevojitet sesion.
- Ekranet lexojnë statusin periodikisht çdo pesë sekonda. Pa internet mund të lexohet kopja e ruajtur e listës. Kërkesat dhe pranimet kërkojnë lidhje.
- Vendndodhja kërkon leje dhe kontekst të sigurt, si HTTPS ose localhost. Vendtakimi i shkruar në formular ruhet vetëm në ekranin aktual.
