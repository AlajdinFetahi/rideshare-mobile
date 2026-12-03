# Progresi — Java 4

## Java 10 — 25.11.2026

- Kërkesat: kërkesa reale Neon, pranimi atomik, autorizimi sipas sesionit/pronarit, polling 5 sekonda, offline/rilidhje, tri prova, raport, commit/push main. Pa redesign, dependenca të reja ose subagents.
- Gjendja fillestare: main e pastër, remote i saktë, SHA lokale/remote `e73149ae66c984f676ea4bd4eb5bd2546ca0e9a0`. U lexuan udhëzimet/modeli zyrtar Java 10, autentikimi, skema dhe implementimi ekzistues.
- `schema-java10.sql`: APPLIED në Neon ekzistues, me UNIQUE/FK/CHECK dhe funksion pranimi që kyç udhëtimin/kërkesën e ruan statusin/vendet atomikisht. Tentativa fillestare për SQL me shumë komanda në një prepared statement u refuzua pa ndryshime; zbatimi me dy statements në transaksion kaloi.
- U shtuan biblioteka/endpoint-i i kërkesave dhe komponenti i përbashkët i sinkronizimit; u zëvendësua simulimi. Polling nuk mbivendos lexime; AbortController dhe kontrolli i përgjigjes aktive mbrojnë mutation-et. Offline ruan gjendjen e fundit dhe bllokon veprimet; online provon menjëherë serverin.
- U riprodhua dhe u rregullua refuzimi fillestar POST në dev 0.0.0.0: krahasimi i origjinës përdor host-in real të kërkesës; u shtua test regresioni.
- `npm test`: 36/36 PASS, 9 skedarë. `npm run lint`: PASS. `npm run build` me TypeScript: PASS.
- Tri provat reale Edge/Neon: PASS me profile fiktive e sesione NextAuth të nënshkruara lokalisht në contexts të izoluara. Udhëtimet përfundimtare: `J10-1795628256007-1`, `J10-1795628256007-2`, `J10-1795628256007-race`. Detajet në `java-10.md` dhe `%TEMP%/rideshare-week10/results.json`.
- Tetë pranime të përsëritura: vendet mbetën 1; 0 vende: HTTP 409; jo-pronari: HTTP 403; anonimi: HTTP 401; dy kërkesa konkurruese për një vend: vetëm një accepted. Përgjigjja e vjetër GET u injorua pas mutation-it. Asnjë polling pas largimit gjatë 5.5 sekondave.
- Pamjet offline/rilidhje/shofer u hapën dhe u kontrolluan; gjerësitë 320/390/768/1440 pa overflow në browser. Rishikimi ishte lokal, jo i pavarur.
- Serveri dev aktiv në 0.0.0.0:3000; localhost dhe Wi-Fi real 10.54.4.74 kthyen HTTP 200. Nuk u ndryshuan firewall-i/profili Public. Telefoni fizik, OAuth interaktiv dhe demonstrimi me kolegun: NOT VERIFIED.
- `java-10.md` në rrënjë sipas modelit zyrtar, pa placeholders dhe pa rezultate të fabrikuara. Feedback-u zyrtar pritet pas dorëzimit manual; nuk u hap Issue.
- Hapi vijues: kontrolli final i skedarëve/sekreteve, commit-i i kërkuar, push origin main dhe verifikimi i SHA/skedarëve në GitHub.

## Kërkesat

- [x] Instalimi i `@neondatabase/serverless` dhe `server-only`.
- [x] Skema idempotente PostgreSQL me tri udhëtime.
- [x] Lidhja private e serverit me `DATABASE_URL`.
- [x] Lista, detajet dhe kërkesa lexojnë në mënyrë asinkrone.
- [x] Gjendjet për listë bosh, gabim lidhjeje, ID që mungon dhe zero vende.
- [x] Testet e njësive dhe komponentëve të serverit.
- [x] Lidhja reale e Neon dhe Vercel.
- [x] Tri provat praktike kundër databazës reale/lokale.
- [x] Verifikimi responsive në gjerësi 375 px.
- [x] Commit/push final dhe Issue i dorëzimit.

## Konfigurimi real

- Neon: projekti ekzistues `rideshare-mobile`, rajoni `aws-eu-central-1`, branch-i primar `production`, databaza `neondb`.
- Vercel: projekti `rideshare-mobile`, GitHub `AlajdinFetahi/rideshare-mobile`, production branch `main`, framework Next.js, Root Directory `aplikacioni`, function region `fra1`.
- Production: https://rideshare-mobile-sage.vercel.app
- `DATABASE_URL`: konfiguruar privatisht për Production dhe Development; jo për Preview.
- `.env.local`, `.vercel`, `.next` dhe `node_modules`: të injoruara nga Git.

## Vendimet

- U ripërdor projekti ekzistues Neon në vend që të krijohej një projekt i dyfishtë.
- I njëjti branch `production` i Neon përdoret lokalisht dhe në production; database branching automatik nuk u aktivizua.
- Sekreti ruhet vetëm si `DATABASE_URL` dhe nuk dërgohet në client bundle.
- Pyetja sipas ID-së përdor parametrizimin e klientit Neon.
- Faqet janë `force-dynamic` që ndryshimet në databazë të lexohen në çdo kërkesë.
- Kërkesa për vend mbetet simulim, jo rezervim real.

## Komandat dhe rezultatet

- `schema.sql` u kontrollua për veprime destruktive dhe u ekzekutua dy herë — 3 rreshta, pa dublikate.
- SELECT real — ID 1 `08:00`/2 vende; ID 2 `08:15`/1 vend; ID 3 `07:45`/0 vende.
- Prova 1 — `08:15 → 08:25 → 08:15` u verifikua në listë dhe detaje; ID 3 pa vende; ID 99 HTTP 404: **PASS**.
- Prova 2 — `WHERE false` shfaqi listën bosh; rikthimi shfaqi tri kartat: **PASS**.
- Prova 3 — mungesa lokale e `DATABASE_URL` shfaqi gabim të sigurt; rikthimi shfaqi tri kartat: **PASS**.
- Browser automation në `375 × 844` — 9/9 gjendje u kapën dhe u inspektuan, pa overflow horizontal: **PASS**.
- `npm test` — 5 skedarë, 13/13 teste kaluan.
- `npm run lint` — kaloi pa gabime.
- `npm run build` — kaloi; lista, detajet dhe kërkesa janë rrugë dinamike.
- `npm audit --omit=dev` — 0 dobësi.
- `npm audit` — 5 dobësi `high`, vetëm në zinxhirin e mjeteve të lint-it; rregullimi i propozuar kërkon downgrade të papajtueshëm të `eslint-config-next`.
- Vercel deployment `dpl_FyVA9nVd6nJfvWw6WNdLGmZ8eEeg` — `Ready`, target `production`, funksionet në `fra1`.
- `git push origin main` — commit-i final `a6347ab` u dërgua dhe nisi deployment-in production nga integrimi GitHub.
- Issue i dorëzimit: https://github.com/arbenl/arbenl-mobile-assignments-2025/issues/433 — kontrolli automatik: **5/5**.

## Rreziqet dhe hapi i ardhshëm

- Rreziku i mbetur është vetëm auditimi i varësive të zhvillimit; prodhimi ka zero dobësi të raportuara.
- Nuk ka hap të detyrueshëm të pambyllur për dorëzimin e Javës 4.

## Rishikimi final

- U krye rishikim adversarial lokal, jo i pavarur, mbi korrektësinë, sigurinë, integritetin e të dhënave, regresionet dhe testet.
- Nuk u konfirmua problem bllokues në kodin e ndryshuar.
- Evidenca: SELECT real, tri provat praktike, 13/13 teste, lint, build, audit prodhimi, deployment production dhe 9/9 kontrolle browser në 375 px.

## Java 8 — 2026-11-05

### Kërkesat dhe pranimi

- Komponent i vetëm klient për vendtakimin te detajet reale dhe `/java-08-test`; dy gjendje të ndara për shkrimin dhe konfirmimin.
- `trim()`, gabim për tekst bosh, ruajtje e zgjedhjes së mëparshme dhe konfirmim i Parkingu.
- Geolocation vetëm me klikim, timeout 10000 ms, gjashtë gjendjet e kontratës, saktësia në metra dhe alternativa manuale në çdo rast.
- Shtatë `data-testid` unike, elementet e mesazheve gjithmonë në DOM, test publik pa Neon/API/login dhe manifest në rrënjë.
- Qasje nga LAN, raport sipas modelit zyrtar, kontroll privatësie dhe commit/push në main.

### Zbulimi dhe ndryshimet

- Gjendja fillestare e Git ishte e pastër; main në `5133166`, remote zyrtar i saktë. `package.json` dhe lockfile janë në `aplikacioni/`. Next.js App Router, React 19, Vitest dhe ESLint ekzistonin.
- U lexuan faqja e Javës 8, kontrata automatike, demonstrimi dhe modeli zyrtar. Demonstrimi u kap dhe u hap si imazh; u ruajt stili ekzistues i RideShare.
- U shtua `MeetingPoint.tsx`, faqja dhe testi `java-08-test`, `mobile-week08.json` dhe `java-08.md`. U ndryshuan vetëm integrimi/testi i detajeve, CSS-i i formularit, përjashtimi PWA për testin dhe konfigurimi LAN.
- Efekti PWA nuk nis lexim të `/api/udhetimet` në faqen e testit. Në faqet e tjera funksionet e Javës 7 ruhen.
- Nuk u ndryshuan databaza, autentikimi, autorizimi, varësitë ose lockfile. Komponenti nuk ruan/dërgon koordinata ose vendtakime.

### Komandat dhe rezultatet

- `npm ci --ignore-scripts`: PASS. Instalimi raportoi 12 dobësi ekzistuese; nuk u bënë përditësime jashtë objektivit.
- Testi i integrimit u provua fillimisht pa komponent: dështoi për mungesën e `meeting-input`. Pas implementimit `npm test`: 6 skedarë, 14 teste kaluan.
- `npm run lint`, `npx --no-install tsc --noEmit`, `npm run build`: PASS. Rruga `/java-08-test` gjenerohet statikisht.
- Chromium lokal: 10 skenarë funksionalë kaluan, përfshirë secilin nga tetë rastet e profesorit, gabimin e menjëhershëm të API-së, Enter/trim/rifreskim dhe riprovimin. Gjithashtu kaluan tri kontrolle responsive dhe rrjedha reale listë/detaje. Këto janë prova lokale, jo rezultatet e GitHub Actions.
- Evidenca jashtë Git: `%TEMP%/rideshare-week08/browser-tests.cjs`, `browser-results.json` dhe 12 pamjet e listuara në atë JSON. Gjerësitë 320/375/768/1440; pamjet u hapën dhe u inspektuan lokalisht. Gjendjet idle/loading/success/denied/timeout/unavailable dhe gabimi manual u kontrolluan. Nuk u konfirmua overflow horizontal ose problem pamjeje bllokues.
- Prova LAN zbuloi bllokimin e HMR nga Next.js. U riprodhua: faqja hapej por formulari nuk konfirmonte. U shtua `allowedDevOrigins` vetëm nga IPv4 i adapterit `Wi-Fi`; prova pas ndryshimit konfirmoi Biblioteka përmes IP-së LAN.
- Wi-Fi ndryshoi gjatë punës; u rizbulua IP-ja reale dhe u rinis konfigurimi. HTTP 200 në localhost, IP LAN dhe faqen e testit. Listener `0.0.0.0:3000`; `npm run dev -- -H 0.0.0.0 -p 3000` në proces të veçantë të fshehur, log-et në TEMP.
- `isSecureContext`: true në localhost; false në HTTP LAN. Nuk u krijua certifikatë/tunnel i ri dhe nuk u ndryshuan parametrat e sigurisë së browser-it.
- Firewall-i ekzistues kishte të tri profilet Disabled; nuk u ndryshua. Rruga e vetme default ishte Wi-Fi; nuk u gjet lidhje aktive VPN. Client isolation nuk mund të provohet nga laptopi i vetëm.

### Rishikimi dhe kufijtë

- Rishikim lokal, jo i pavarur: korrektësia, integrimi, privatësia, sjellja manuale dhe gabimet e geolocation. Nuk u konfirmua bllokues në ndryshimet përfundimtare. U përdorën udhëzimet code-quality, albanian-comments, testing, ui-styling/ui-ux-pro-max, secure-coding, systematic-debugging, visual-verification dhe adversarial-review për kontrollet përkatëse; pa delegim ose workflows të personalizuara.
- Përdoruesi konfirmoi nga telefoni hapjen në LAN dhe konfirmimin manual. GPS-i nuk punoi në HTTP LAN (`isSecureContext=false`); mbetet prova reale me HTTPS. “1 issue” në development u gjurmua te atributet `__gcruniqueid` të shtuara jashtë komponentit në formë/input; nuk u shtua kod për fshehjen e paralajmërimit.
- Production në portën e përkohshme 3001 me `DATABASE_URL` të pavlefshëm dhe pa konfigurim auth: `/java-08-test` HTTP 200 me formularin. Procesi i kësaj prove u mbyll; serveri LAN në 3000 mbetet aktiv.
- Mbeten GPS-i real, demonstrimi me kolegun dhe raportet zyrtare pas dorëzimit manual. Nuk pretendohet rezultat zyrtar 6/6 ose 8/8.
- Hapi i ardhshëm: kontrolli final i skedarëve të përzgjedhur, commit/push i kërkuar dhe verifikimi i remote-it e publikimit ekzistues HTTPS.

### Push dhe kërkesa shtesë

- Commit `ab06e56de5f432240ee26a8c92fe9226be35a3de`, `Java 8 - Meeting Point and Geolocation`: push në main SUCCESS; SHA lokale dhe remote identike; komponenti, faqja, manifesti, raporti dhe package/lockfile u verifikuan përmes GitHub API.
- Përdoruesi kërkoi butona të gjelbër: u ndryshuan vetëm tokenët primary/hover, `#15803d`/`#166534`, me tekst të bardhë. Konfirmimi manual, ngjyra në browser dhe pamjet 375/1440 px: PASS; pamjet u hapën. Lint dhe build u ekzekutuan përsëri: PASS.
- Vercel fillimisht ktheu 403 për ekipin ekzistues; përdoruesi autorizoi qasjen. U konfirmuan projekti ekzistues, domeni production dhe commit-i i mëparshëm. Hapi vijues është publikimi i commit-it të përditësuar për HTTPS dhe prova reale GPS nga telefoni, pa ndryshime në Neon.

### HTTPS dhe gjendja përfundimtare e rrjetit

- Butonat e gjelbër u bënë push me `4d435602231a694f2f420a539a744bae80fb5648`. Git mbeti i pastër.
- Kërkesat Vercel për krijim deployment-i kthyen timeout nga connector-i. U kontrollua gjendja remote pas timeout-it: deployment-i ekzistonte dhe ishte READY, prandaj nuk u krye publikim alternativ nga skedarët lokalë.
- Deployment `dpl_CgomZLcvnEwgMXM7FWsXFvULTgho`, projekti ekzistues `rideshare-mobile`, target production, rajoni fra1, commit kodi `4d435602231a694f2f420a539a744bae80fb5648`; domeni https://rideshare-mobile-sage.vercel.app u lidh me sukses.
- `/java-08-test` në domenin production: HTTP 200; `isSecureContext=true`; 10 skenarë browser me mock geolocation: PASS. Evidencat në `%TEMP%/rideshare-week08/https/results.json`; pamja `production-verified.png` u hap dhe u inspektua, butonat të gjelbër dhe pa tregues development-i.
- Përdoruesi raportoi më pas dështim të hapjes HTTP LAN nga telefoni edhe pse PC përgjigjet. Verifikimi fizik LAN tani shënohet NOT VERIFIED, duke korrigjuar raportimin fillestar. Rikontrolli: IPv4 aktual Wi-Fi, `0.0.0.0:3000`, HTTP 200 te localhost/LAN/test, firewall Disabled në ActiveStore, pa produkt tjetër firewall të regjistruar dhe pa VPN aktive. Nuk u ndryshua siguria e Windows.
- TCP tregoi vetëm lidhje nga laptopi; nuk ka provë të një lidhjeje të telefonit. Subnet-i i telefonit/client isolation mbeten të paverifikuar; u kërkua IPv4-ja e telefonit. U dha lidhja HTTPS funksionale për testin GPS, pa kërkuar koordinata.
- Mbeten prova reale GPS në telefon, diagnoza e rrjetit me të dhënat e telefonit, demonstrimi me kolegun dhe dorëzimi manual. Nuk u krijua Issue te profesori dhe nuk u krijua workflow.

# Java 9 — Preferimet dhe ndërfaqja optimiste

- Kërkesa: preferime personale në Neon, pending i dallueshëm nga suksesi, rollback/retry, idempotencë, raport dhe commit/push në main. Pa workflow, skill, subagent ose varësi të reja për këtë detyrë.
- `F:\Projects\rideshare-mobile` nuk ekziston në mjedis. U përdor kopja ekzistuese në Desktop: remote `AlajdinFetahi/rideshare-mobile`, main e pastër dhe SHA fillestare identike me remote `4b075f3`.
- U lexuan faqja zyrtare Java 9, ushtrimet dhe modeli i raportit. U ruajtën NextAuth, klienti Neon, stili dhe funksionet e Javëve 1–8.
- Migrimi `aplikacioni/schema-java09.sql`: APPLIED; foreign keys reale dhe `UNIQUE(user_id, ride_id)` të verifikuara në PostgreSQL. Nuk u ndryshuan të dhënat ekzistuese të udhëtimeve/profileve.
- U shtuan leximi/INSERT i parametrizuar, Server Action me identitet nga sesioni dhe komponenti `Preferimi`; faqja dinamike lexon gjendjen personale nga serveri. Pa localStorage/sessionStorage, rezervime ose heqje preferimi.
- `npm test`: 30/30 PASS në 8 skedarë. `npm run lint`, `npx --no-install tsc --noEmit`, `npm run build`: PASS.
- Tri provat Chromium + Neon: PASS me sesion testimi NextAuth të nënshkruar për profilin ekzistues të autorizuar. Suksesi/refresh/rihapja, refuzimi përpara INSERT me rollback dhe retry, 15 klikime dhe 5 replays të njëkohshme pa kopje u verifikuan. Kodi i refuzimit lokal u hoq para build-it.
- Fillimisht automatizimi klikoi përpara hydration; u korrigjua pritja e testit. Këto tentativa nuk shkruan preferime. Provat përfundimtare shtuan saktësisht tre preferime; rreshtat e udhëtimeve u krahasuan para/pas dhe mbetën identikë.
- Production lokal: izolimi i dy profileve (3 kundrejt 0 preferimeve), refuzimi anonim dhe rrugët ekzistuese: PASS. Dhjetë skenarët Java 8 me geolocation fiktiv dhe kontrollet responsive/LAN kaluan.
- Pamjet e Javës 9 në 320/390/768/1440 px u hapën dhe u inspektuan; pa overflow horizontal. Evidencat janë jashtë Git në `%TEMP%/rideshare-week09/`.
- Laptopi: localhost dhe IP reale Wi-Fi përgjigjen HTTP 200; serveri dev mbetet në `0.0.0.0:3000`. Telefoni fizik, demonstrimi me kolegun dhe hyrja interaktive OAuth nga fillimi mbeten manuale; sesionet në server janë të testuara. Nuk u krijua Issue dhe nuk pretendohet 2/2 i botit.
- Raporti `java-09.md` u plotësua sipas modelit. Hapi vijues: kontrolli final i ndryshimeve/sekreteve, commit/push dhe verifikimi i skedarëve online.

# Java 11 — Njoftimet personale të qëndrueshme

- Kërkesa: implementim minimal mbi Javën 10, migrim Neon, tri prova reale, raport sipas modelit zyrtar dhe commit/push në main. Pa subagents, workflow të personalizuar, dependenca ose mekanizma push.
- Fillimi: main e pastër, `492380a`, identike me origin/main. U lexuan skema reale, autentikimi, pranimi atomik, polling-u dhe modeli/ushtrimet zyrtare.
- `schema-java11.sql` u aplikua në Neon brenda një transaksioni migrimi: tabelë personale me foreign keys, UNIQUE(request_id,type), indeks marrësi dhe zgjerim minimal të funksionit ekzistues të pranimit. Asnjë rresht ekzistues nuk u fshi.
- U shtuan libraria/endpoint-i personal, komponenti në layout dhe helper-i i përbashkët 5000 ms i polling-ut. Shkrimi kontrollon marrësin dhe kërkesën; read_at origjinal ruhet me COALESCE. Toast-et deduplikohen në memorien e ekranit; historia fillestare nuk krijon toast.
- Provat përfundimtare Edge + Neon: PASS. Kërkesa 18 → njoftimi 4, 8 pranime të përsëritura pa kopje/zbritje tjetër; hapja 1 → 0 pas konfirmimit, retry pas 503, histori pas Refresh dhe autorizim 404/401/403; kërkesa 19 → njoftimi 5 pas offline të izoluar, 4 GET-e shtesë dhe rilidhje tjetër pa toast të dytë. Udhëtimet fiktive kanë prefiks `J11-1795709448314`.
- Rollback real i transaksionit të pranimit për kërkesën 20: pending, 2 vende, zero njoftime. Udhëtimet e mëparshme u krahasuan para/pas pa ndryshime. Skripti i provave pati korrigjime selektori, header-i Vary dhe krahasimi Date para ekzekutimit të plotë të suksesshëm.
- `npm test`: 42/42 PASS në 10 skedarë. `npm run lint`: PASS. `npm run build`: PASS, përfshirë build-in përfundimtar pas shtimit të testeve.
- Browser: pa page errors/overflow në 320/390/768/1440 px; pesë pamje u hapën e u inspektuan. Rishikim lokal, jo i pavarur. Evidencat janë jashtë Git në `%TEMP%/rideshare-week11/`.
- Dev server në proces të veçantë me komandën e kërkuar, listener `0.0.0.0:3000`; localhost dhe IP reale Wi-Fi `10.63.6.106` kthyen HTTP 200. Hapja e autentikuar e njoftimeve/kërkesës përmes IP-së LAN në laptop: PASS.
- `java-11.md` në rrënjë u plotësua sipas modelit zyrtar, pa placeholder. Kufij: OAuth interaktiv me dy llogari reale, telefon fizik, kolegu dhe feedback-u i botit NOT VERIFIED; cold-start offline nuk ruan historinë personale jashtë memories. Nuk u krijua Issue.
- Hapi vijues: kontrolli final i diff-it dhe skedarëve të përzgjedhur, commit-i i kërkuar dhe push normal në origin/main, pastaj krahasimi i SHA-së dhe kontrolli i skedarëve në GitHub.

# Java 12 — Një vend, një pranim i sigurt

- Fillimi: `main` e pastër në `bce83ae`, e njëjtë me `origin/main`. U lexuan udhëzimet, modeli dhe gjashtë pamjet e profesorit. U ruajt rruga e Javës 10, polling-u dhe njoftimet e Javës 11.
- U forcua validimi i intervalit pozitiv `BIGINT`, trajtimi i JSON-it të pavlefshëm dhe përgjigjet e serverit. `schema-java12.sql` u aplikua në Neon. U verifikua kufizimi ekzistues `CHECK (vende >= 0)`.
- Provat reale me Neon dhe Edge kaluan. Kërkesa `33` kaloi 2 → 1 me `200`; përsëritja ktheu `200` pa zbritje ose njoftim tjetër. Kërkesa `34` ruajti `pending` dhe 2 vende pas refuzimeve dhe kontrollit të rollback-ut. Çiftet `35/36` dhe `38/37` dhanë nga një `200` dhe një `409`, me dy thirrje të mbivendosura të vëzhguara në Neon. U verifikua polling-u në të dy ekranet dhe u pastruan të dhënat fiktive.
- `npm test`: 57/57. Lint, TypeScript dhe build kaluan. Skripti fillimisht u refuzua nga lint-i për importet CommonJS. U kalua në ESM dhe lint-i e provat reale u ekzekutuan përsëri me sukses.
- Serveri dev dëgjon në `0.0.0.0:3000`. Laptopi mori `200` përmes localhost dhe Wi-Fi `10.54.7.18`. Telefoni fizik, OAuth interaktiv, demonstrimi me kolegun dhe feedback-u zyrtar mbeten për verifikim manual.
- Raporti `java-12.md` plotëson modelin zyrtar me rezultatet dhe ID-të fiktive. SHA-ja dhe verifikimi i versionit në GitHub jepen në raportin përfundimtar të punës. Pas push-it, dorëzimi te profesori bëhet manualisht.

# Java 13 — Përdorshmëria dhe matjet mobile

- Fillimi: `main` e pastër në `bbc1563`, identike me `origin/main`. U lexuan ushtrimet dhe modeli zyrtar. U matën lista dhe detajet fillimisht me build-in production, para ndryshimit.
- Një rregull në `globals.css` rriti lartësinë e lidhjeve të navigimit nga 21 në 44 px. U përsëritën nga tri matje për faqe në 320, 375 dhe 390 px, me të njëjtin konfigurim dhe të njëjtën përmbajtje. CLS ishte 0 para dhe pas. Matjet dhe katër pamjet janë në `%TEMP%/rideshare-week13/`.
- Edge konfirmoi 3/3 prova të prekjes dhe formularit, pa tejkalim horizontal dhe me zmadhim 1. Kaluan edhe 16 hapa fokusi me Tab/Shift+Tab dhe aktivizimi me Enter/Space.
- Regresioni i Javës 12 u kontrollua para dhe pas me kërkesën fiktive ekzistuese 18. Leximet kthyen 200, tentativat e gabuara 401/400/403 dhe përsëritja e pranimit 200. Gjendja në Neon mbeti `accepted`, 1 vend dhe 1 njoftim. Të dy ekranet e autentikuara e shfaqën gjendjen.
- `npm test`: 57/57. TypeScript, lint dhe build: PASS. Serveri dev në `0.0.0.0:3000` ktheu 200 për listën dhe detajet në localhost dhe Wi-Fi `10.54.7.18`. Telefoni fizik dhe demonstrimi me kolegun mbeten për verifikim manual.
- `java-13.md` përmban tri provat dhe krahasimin e matjeve. Pas verifikimit të versionit në GitHub, hapi i radhës është dorëzimi manual.

# Java 14 — Testimi përfundimtar dhe publikimi

- Fillimi: `main` e pastër në `44dbb96`, identike me `origin/main`. U kontrolluan udhëzimet dhe modeli zyrtar, skema dhe autentikimi ekzistues, GitHub dhe projekti Vercel `rideshare-mobile`.
- Testi ekzistues tani fillon pa kërkesë dhe verifikon dërgimin nga udhëtari para pranimit. U ripërdorën provat me zero vende, me mungesë lejeje dhe me pranime paralele. `npm test`: 57/57. Lint, TypeScript dhe build kaluan. U verifikua edhe `npm ci` në një dosje të izoluar.
- Demoja ekzistuese jepte `500` në rrugët e NextAuth. Log-et Vercel treguan `NO_SECRET`. U shtuan privatisht variablat e autentikimit vetëm në Production. Deploy-i me konfigurimin e ri kaloi në READY dhe faqet e detajeve, lista dhe rrugët e NextAuth kthyen `200`.
- Provat lokale dhe ato publike kaluan për dërgim/pranim, mungesë vendesh dhe autorizim. Në domenin publik u verifikuan ekranet mobile në 320, 375 dhe 390 px, vendtakimi dhe GPS i emuluar, përgjigjja nga cache-i pas ndërprerjes së kërkesës së rrjetit, preferimi pas rifreskimit dhe njoftimi 1 → 0. Të dhënat fiktive u pastruan.
- README dhe `java-14.md` përfshijnë nisjen, testet, rezultatet dhe adresën HTTPS. OAuth u testua deri te ridrejtimi në GitHub. Kthimi interaktiv dhe regjistrimi i callback-ut në GitHub OAuth App mbeten për verifikim, pasi qasja e kontrolluar te Chrome u refuzua. Telefoni fizik dhe kolegu mbeten prova manuale.
