# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Single-file (`index.html`) project management dashboard for an architecture firm. No build system, no framework — vanilla HTML/CSS/JS deployed via GitHub Pages.

Live URL: `https://architt-ctrl.github.io/prehladpm/`

To deploy changes: `git add index.html && git commit -m "..." && git push origin main`, then hard-refresh the browser (Ctrl+Shift+R).

**Pages deploy občas zlyháva (2026-07-03: 5× za deň):** krok „Deploy to GitHub Pages" padá bez udanej príčiny aj keď build prejde (githubstatus.com hlási všetko OK — pravdepodobne tichý limit/flakiness). Kontrola: `curl -s "https://api.github.com/repos/architt-ctrl/prehladpm/actions/runs?per_page=5"` (verejné API, netreba auth). **Ak po zlyhanom builde nenasleduje úspešný, zmena NIE JE na webe** — retrigger: `git commit --allow-empty -m "Retrigger Pages deploy" && git push`. Overenie nasadenia: `curl` živej URL s `?v=timestamp` a grep na novú zmenu. Git na tomto počítači potreboval nastaviť identitu lokálne (`git config user.name/user.email` podľa predchádzajúcich komitov — jozefperichta-ctrl / jozef.perichta@architt.sk); `git gc` na sieťovom disku I: presahuje 2-min timeout, používať `git -c gc.auto=0`.

## Architecture

Everything lives in `index.html`. Structure:

1. **CSS** — CSS custom properties in `:root`, mobile-first styles
2. **HTML** — 4 bottom nav tabs (Štúdia / Projekcia / Inžiniering / Archív), one `secPrehled` section that serves all 4 tabs
3. **JS** — inline `<script>` at the bottom, no modules

### State

All mutable state is in module-level `let` variables:

| Variable | localStorage key | Purpose |
|---|---|---|
| `projects` | — | Array loaded from Caflou API |
| `stavMap` | `pmStav` | `{cislo: 'pripravovany'\|'aktivny'\|'pozastaveny'}` |
| `dennikMap` | `pmDennik` | `{cislo: [{id, datum, text, created_at, done, today, parent_id}]}` — primary storage is Supabase `dennik` table; also written to Caflou comments as backup (top-level entries only, replies are Supabase-only) |
| `dennikThreadOpen` | — | `Set<dennik.id>` — ktoré zápisy majú rozbalené celé podvlákno odpovedí (inak sa vždy zobrazujú len posledné 3) |
| `geminiMap` | `pmGemini` | `{cislo: 'AI summary text'}` |
| `ulohy` | `pmUlohy` | `{cislo: [{id,profesia,stav,...}]}` |
| `cfg` | `pmCfg3` | `{caflou_key, caflou_id, url (Gemini Apps Script)}` |
| `activeFaza` | — | Current tab: `'Štúdia'\|'Projekcia'\|'Inžiniering'\|'Archív'` |
| `activeStav` | — | Current status filter: `'pripravovany'\|'aktivny'\|'pozastaveny'` |
| `caflouTasksCache` | — | `{cislo: [task,...]}` — lazy-loaded Caflou tasks per project; cleared on syncData |
| `extSpecCache` | — | `{cislo: {taskName: specialistName}}` — loaded from Supabase at task load time |
| `extSpecOverride` | `pmExtSpecOverride` | `{task_id: specialistName}` — manual specialist assignment for old ext tasks |
| `specialistsList` | — | `[{id,name,profession}]` — cached from Supabase, loaded once on first task open |
| `pmSeenAt` | `pmSeenAt` | `{cislo: ISO_timestamp}` — kedy user naposledy otvoril detail projektu; základ pre modrý denník badge |
| `ponukyBadgeSet` | — | `Set<cislo>` projektov s aspoň jednou `submitted` invitation; badge zelená bodka |
| `taskPonukySet` | — | `Set<task_id>` Caflou task_ids s `submitted` invitation; badge `ponuka ↗` na úlohe |
| `_vytazenieCache` | — | Cached HTML ext tím modal; invalidovaný pri `syncData` |
| `_intTimData` | — | Raw data pre int tím modal `{tasks, projects}`; invalidovaný pri `syncData` (nie HTML cache — kvôli interaktivite) |
| `finishedTasksOpen` | — | `Set<cislo>` — ktoré projekty majú rozbalené ukončené úlohy |
| `taskNotesCache` | — | `{taskId: [{id,datum,text}]}` — lazy-loaded komentáre Caflou úloh |
| `taskNotesOpen` | — | `Set<task_id>` — ktoré úlohy majú rozbalené poznámky |
| `taskEmailCache` | — | `{task_id: thread_url}` — oficiálne mailové vlákno priradené k externej úlohe (Supabase `task_email_threads`); cleared on `syncData` |

### Data flow – Caflou

- `syncData()` fetches all projects from `https://app.caflou.com/api/v1/{caflou_id}/projects` (paginated, per=100). Caflou supports CORS (`*`) so calls are made directly from the browser.
- `parseCaflouProject(p)` maps each Caflou project using `CAFLOU_STATUS_MAP` (status→fáza/podfáza) and `CAFLOU_TYPE_PODFAZA` (type overrides podfáza).
- `saveProjCaflouStatus()` PATCHes `project_status_id` back to Caflou when fáza changes in the dashboard.
- `caflouAddComment()` writes denník entries to Caflou as project comments (`POST /comments`) as backup.
- Credentials stored in `caflou.env` (gitignored) and in localStorage. If no credentials, `loadDemo()` loads hardcoded sample data.

**Aktivita (stavMap) sync cez `custom_column_produkt`:**
- Caflou nemá `custom_column_aktivita` — aktivita sa číta/zapisuje cez `custom_column_produkt`
- `CAFLOU_PRODUKT_TO_STAV`: "Nové"→`pripravovany`, "Robíme na tom"→`aktivny`, "Hotové"→`aktivny`, "Pozastavené"→`pozastaveny`, "Povoľovací proces"→žiadna aktivita (Inžiniering)
- `CAFLOU_STAV_TO_PRODUKT`: `pripravovany`→"Nové", `aktivny`→"Robíme na tom", `pozastaveny`→"Pozastavené"
- `saveProjStav()` PATCHuje `custom_column_produkt` pri zmene aktivity v dashboarde
- `syncData()` po načítaní projektov: ak `p.aktivita` (z `custom_column_produkt`) je truthy → aktualizuje `stavMap`; projekty bez Caflou hodnoty ale so `stavMap` zápisom → `toPush` loop ich pushne do Caflou

### Data flow – Supabase (denník)

Same Supabase project as `ponuky.html` (`cfjkomqxzqflotrqxfyl.supabase.co`, anon key in `index.html`).

- `dennik` table: `(id uuid, cislo text, datum text, text text, created_at timestamptz, done boolean, today boolean, parent_id uuid references dennik(id) on delete cascade)`
- RLS enabled with open policy (`using (true) with check (true)`)
- `syncData()` fetches all denník rows ordered by `created_at desc` → builds `dennikMap`
- `pridajDennik()` inserts new row to Supabase + updates localStorage + writes to Caflou
- Display: `buildDennikListHtml(cislo)` shows 3 newest **top-level** entries (`parent_id IS NULL`); older ones hidden behind "Zobraziť staršie" toggle
- **Vybavené (`done`, 2026-07-29):** checkbox ☐/☑ pri každom zázname (detail projektu aj Zápisky) — `toggleDennikDone(cislo, id)` prekreslí lokálne a PATCHuje `done` do Supabase (fire-and-forget). Preškrtnutý + stlmený text keď `done=true`. SQL: `supabase/dennik-done-setup.sql`
- **Vybaviť ešte dnes (`today`, 2026-07-29):** pin ikona 📌 pri zázname (len Zápisky) — `toggleDennikToday`. Označené nedokončené (`today && !done`) záznamy sa zobrazia v samostatnej sekcii "🔥 Vybaviť ešte dnes" nad chronologickým zoznamom v `#chronoModal`. SQL: `supabase/dennik-today-setup.sql`
- **Podvlákno odpovedí (`parent_id`, 2026-07-29):** odpoveď je bežný `dennik` riadok s vyplneným `parent_id` (jedna úroveň, odpovede na odpovede nie sú podporované). Klik na text zápisu (nie samostatné tlačidlo) → `toggleDennikThread(cislo, id)` rozbalí/zbalí celé podvlákno + pole na pridanie ďalšej (`addDennikReply`). Keď je zbalené, posledné 3 odpovede (`dennikRepliesFor().slice(-3)`) sa zobrazujú vždy, bez klikania (`buildDennikThreadPreviewHtml`). Odpovede sa nezrkadlia do Caflou komentárov (len top-level zápisy) a nezobrazujú sa ako samostatné riadky v hlavnom chronologickom zozname Zápiskov. SQL: `supabase/dennik-thread-setup.sql`
- **Gotcha — poradie migrácie vs. testovania:** pri každom novom boolean/stĺpec flagu (`done`, `today`, `parent_id`) treba spustiť SQL migráciu **predtým**, než sa flag začne používať v UI — `syncData()` vždy prepíše `dennikMap` čerstvými dátami zo Supabase (`dennikMap = newDennik`), takže akékoľvek predčasné prepnutie sa uloží len lokálne (Supabase update potichu zlyhá, stĺpec neexistuje) a zmizne pri najbližšom obnovení stránky
- **Caflou comments API** cannot be used for reading history — filters are ignored server-side, returns 20 items/page across 1000+ pages of bot activity. Supabase is the only reliable cross-device store.
- One-time history recovery: `recover-dennik.ps1` (in repo) scans all Caflou comment pages and imports `kind=human, commented_type=Project` entries to Supabase.
- **Priebežná synchronizácia (2026-07-03):** `pridajDennik`/`recover-dennik.ps1` riešia len dashboard→Supabase a jednorazovú historickú obnovu — **kolegove komentáre napísané priamo v Caflou sa predtým do denníka ani do push notifikácií vôbec nedostali** (žiadny live sync neexistoval, nešlo o regresiu). Doplnené: Apps Script `sledujKomentare` (`appscript/Code.gs`) — time-driven trigger, sleduje globálny `GET /api/v1/{account}/comments` (zoradený od najnovšieho), zastaví sa pri už videnom ID (kurzor v `PropertiesService`), filtruje `kind='human' && commented_type='Project' && user_id !== CAFLOU_OWN_USER_ID` (vylúčenie komentárov, ktoré do Caflou zapísal sám dashboard cez `caflouAddComment` — inak by vznikli duplicity) a zapíše nájdené do Supabase `dennik` cez REST (anon key, rovnaká RLS ako pri ostatných dennik zápisoch — funguje aj mimo prihlásenej session, na rozdiel od `specialists`). Zápis do `dennik` automaticky spustí existujúci push webhook, žiadna extra logika netreba.
  - Prvý beh trigeru len inicializuje kurzor (nezáplavuje denník starými záznamami — tie už doniesol `recover-dennik.ps1`)
  - `maxPages = 15` (per=100) bezpečnostný strop na beh — pri vysokom objeme "bot" aktivity (automatické systémové komentáre pri každej zmene statusu/výdavku/úlohy) môže byť treba zvýšiť alebo skrátiť interval triggeru, inak sa časť starších komentárov medzi behmi preskočí
  - **Vyžaduje nastavenie triggeru ručne** v Apps Script editore (Triggers → Add Trigger → `sledujKomentare` → Time-driven), rovnako ako `sledujMaily`
  - **Vyžaduje doplniť `CAFLOU_ACCOUNT_ID`** v `Code.gs` (zatiaľ placeholder `YOUR_CAFLOU_ACCOUNT_ID`) priamo v Apps Script editore — reálna hodnota je v `caflou.env` (gitignored), do repo zálohy sa **nekomituje** (rovnako ako `CAFLOU_API_KEY`/`GEMINI_API_KEY` — repo je verejné cez GitHub Pages)
  - Predpoklad `CAFLOU_OWN_USER_ID = 50310` (Caflou user, pod ktorým beží API kľúč) — overené pri testovaní Caflou výdavkov (transfer vytvorený cez API mal `user_id: 50310`); ak by sa objavili duplicitné záznamy v denníku, over toto ID
  - **Gotcha (2026-07-06):** Apps Script editor sa ľahko rozíde s repo zálohou (`ReferenceError: CAFLOU_ACCOUNT_ID is not defined`, potom `ReferenceError: CAFLOU_OWN_USER_ID is not defined` — editor mal starší kód bez týchto premenných). Pri akejkoľvek nezhode je najspoľahlivejšie **nahradiť celý obsah editora** aktuálnym `appscript/Code.gs` (Ctrl+A → paste), nie dopĺňať jednotlivé riadky. Pre time-driven trigger funkcie **netreba nové Deploy** po uložení — beží vždy z aktuálne uloženého kódu; Deploy je nutný len pri zmene web-app endpointu (`doPost`, ktorý volajú `index.html`/`ponuky.html`/`suhrn.html`).

### Caflou status → fáza mapping (`CAFLOU_STATUS_MAP`)

| Caflou status | Fáza | Podfáza |
|---|---|---|
| 0_Podklady / 1_Štúdia | Štúdia | Architektúra |
| 2_SZ | Projekcia | Stavebný zámer |
| 3_DSP / 3_PS | Projekcia | Projekt stavby |
| 4_RP | Projekcia | — |
| 5_Inžiniering / 6_Autorský dozor | Inžiniering | — |
| finished=true | Archív | — |

`CAFLOU_TYPE_PODFAZA` overrides podfáza based on `project_type_name`: `Interiér→Interiér`, `Územné plány→Územný plán`.

**Gotcha — „Interiér" projekt postúpený do Projekcie zmizol zo zoznamu úplne (2026-11-10, Jozef nahlásil na `26-019 RD Cupka Kittsee`):** `CAFLOU_TYPE_PODFAZA['Interiér']` v `parseCaflouProject`/`saveProjCaflouStatus` prepisovalo `podfaza` na `"Interiér"` nepodmienečne, len podľa `project_type_name` — bez ohľadu na skutočnú fázu. Keď Caflou status projektu postúpil na `3_PS` (Projekt stavby), `faza` vyšla správne `'Projekcia'`, ale `podfaza` ostala natvrdo `"Interiér"` — a skupina `"Interiér"` existuje len v `ORDER` zoznamu pre tab **Štúdia** (`renderProjects()`), nie pre Projekciu (`['Stavebný zámer','Projekt stavby','Územný plán','']`). Projekt tak nepristal v žiadnej zobrazenej skupine na Projekcii — **úplne zmizol zo všetkých 3 fázových tabov** (overené naživo: nenašiel sa ani v Štúdiu/Projekcii/Inžinieringu, len vo vyhľadávaní). **Oprava:** override na `"Interiér"` sa uplatní len dokiaľ `faza === 'Štúdia'` — po postupe do Projekcie sa použije bežná status-based podfáza (`mapped.podfaza`, napr. „Projekt stavby"), rovnako ako pri bežnom projekte. `CAFLOU_TYPE_PODFAZA['Územné plány']` tento problém nemá — `CAFLOU_TYPE_FAZA['Územné plány']` núti `faza='Projekcia'` vždy a `"Územný plán"` **je** platná skupina v Projekcii, takže jeho override ostáva nepodmienečný. Opravené na 2 miestach (`parseCaflouProject` aj `saveProjCaflouStatus`, obe musia ostať zhodné).

### Phase structure

```
Štúdia        → groups: Architektúra / Interiér
Projekcia     → groups: Stavebný zámer / Projekt stavby / RP / Územný plán
Inžiniering   — no sub-groups
Archív        — no status filter
```

### Key rendering pattern

`renderProjects()` re-renders the full project list. **Never call `renderAll()` / `renderProjects()` from within a project detail interaction** — it collapses all open detail panels.

Use `refreshUlohy(cislo)` which updates only `#pd-ulohy-{cislo}` innerHTML for task interactions inside an open `.proj-detail`.

### Caflou tasks (úlohy)

Tasks are loaded lazily on first open of a project detail (`toggleProjDetail` → `loadCaflouTasks`), cached in `caflouTasksCache = {}` (cleared on `syncData`).

**API filter caveat:** `GET /tasks?project_id={id}&per=100` — `per=100` works, but `project_id` filter is **ignored server-side** (same as comments API). Filtering is done client-side using `caflou_task_ids` stored on each project from `parseCaflouProject`:

```javascript
caflou_task_ids: p.task_ids || []   // from projects API response
// in loadCaflouTasks:
const taskIdSet = new Set(proj.caflou_task_ids);
batch.filter(t => taskIdSet.has(t.id))
```

**Výkon — sekvenčné stránkovanie bolo pomalé (2026-09-22, OPRAVA BOLA CHYBNÁ, opravené znova 2026-09-23):** keďže `project_id` filter treba obchádzať prechádzaním celého účtu (~16 strán pri súčasnom objeme úloh), `loadCaflouTasks` pôvodne čakalo na každú stránku `await` **jednu po druhej** — Jozef nahlásil, že otvorenie detailu projektu trvá dlho. Prvá oprava (2026-09-22) natiahla zvyšné stránky **naraz paralelne** (`Promise.all`) — overené len synteticky (fake `fetch` s umelou latenciou), nikdy proti reálnemu Caflou. **Táto oprava bola nesprávna a v produkcii spôsobila presne to, čo Jozef nahlásil 2026-09-23: „niektoré/žiadne úlohy nevidím" + „trvá veľmi dlho".** Skutočná príčina: Caflou stránkovaný zoznam (`GET /tasks?per=100&page=N`) **netoleruje súbežné volania** — pri paralelnom fetchi 15 stránok časť z nich vracala `{"message":"Rate limit exceeded - same request is processing already"}` (overené naostro 2026-09-23 priamym volaním z Node — zlyhávalo už pri súbežnosti len 2). Kód pritom kontroloval len `first.error` na 1. stránke, na zvyšných stránkach chybu vôbec nekontroloval (`d.results || []` na zlyhanej stránke ticho vrátilo `[]`) — úlohy z tej stránky sa tak potichu stratili, bez akejkoľvek chyby v UI. Pri opakovanom otváraní/viacerých projektoch naraz to zároveň spôsobovalo, že rate-limitované requesty sa márne opakovali → vnímané spomalenie.

**Skutočná oprava (2026-09-23):** namiesto stránkovaného zoznamu sa pri známych `proj.caflou_task_ids` (bežný prípad — vyplní `syncData()`/`parseCaflouProject` z `p.task_ids`) použije priamo `GET /tasks/{id}` **pre každé konkrétne ID paralelne** — tento endpoint Caflou paralelizmus **toleruje bez problému** (overené naostro: 3× opakovaný test so 17 súbežnými `GET /tasks/{id}`, 0 zlyhaní, ~0,5–1,2s). Stránkovaný zoznam (sekvenčne, ako pred prvou opravou) ostáva len ako **fallback pre prípad, že projekt nemá žiadne známe `caflou_task_ids`** (zriedkavé — buď projekt reálne nemá úlohy, overené naostro na `24-021`/`342680`, ktorý má v Caflou `task_ids: []` aj po plnom sekvenčnom prejdení celého účtu 1516 úloh, alebo čerstvo vytvorená úloha ktorú `syncData` ešte nezachytil). **Poučenie:** syntetický test s fake `fetch` overí len logiku kódu, nie správanie reálneho API pod záťažou (rate limity, konkurenčné limity) — pri optimalizáciách volajúcich cudzie API naraz vo väčšom počte treba aspoň raz overiť naostro, nie len mockom.

**Výkon — druhé kolo, 4 Supabase dotazy tiež bežali sekvenčne (2026-09-22, ešte ten istý deň):** Jozef nahlásil, že otváranie niekedy trvá dlho aj po oprave vyššie — druhá príčina bola za `caflouTasksCache[cislo] = all;`: 4 nezávislé Supabase dotazy (`task_specialists`, `task_email_threads`, `task_notes`, `requests`→`invitations` na `taskPonukySet`) sa volali `await` jeden za druhým, hoci na sebe navzájom nezávisia (líšia sa len tým, do ktorej cache dopĺňajú dáta). Každý zabalený do vlastnej `async () => { try {...} catch(e){} }()` IIFE (zachováva presne rovnaké tiché-zlyhanie správanie ako predtým, len sa už nečaká na dokončenie predchádzajúceho pred spustením ďalšieho) a spustené naraz cez jeden `await Promise.all([...])`. Overené synteticky (Caflou 2×100ms + 4× Supabase 200ms): pôvodne by to bolo ~1000ms sekvenčne, po oprave 418ms.

**Status constants:**
```javascript
CAFLOU_TASK_STATUS_IDS   // name → Caflou status ID (interné úlohy)
CAFLOU_TASK_STATUS_ORDER // display order (interné úlohy)
CAFLOU_TASK_STATUS_COLOR // badge color per status
CAFLOU_USERS             // user_id → meno
// PENDING: CAFLOU_EXT_TASK_STATUS_IDS + CAFLOU_EXT_TASK_STATUS_ORDER pre externé úlohy
// (Jozef vytvoril nové statusy v Caflou, treba zistiť IDs – priradiť ich k nejakej úlohe
//  a spustiť PowerShell query: všetky tasky → group by task_status_id)
```

**Gotcha — `CAFLOU_USERS` je ručne udržiavaný zoznam, nie odvodený z Caflou (2026-09-23):** Caflou API nemá endpoint na "tím firmy", len `GET /api/v1/{account}/users` (zoznam všetkých userov s menom/emailom). `CAFLOU_USERS` je preto natvrdo napísaná mapa `{user_id: meno}` v `index.html` (~riadok 1385) — keď pribudne nový kolega, treba ho **ručne doplniť**, inak sa nezobrazí v Int tíme, priraďovaní úloh a pod. (necháva prázdne/„—"). Rovnaká mapa (opačným smerom, `{meno: user_id}`) je duplicitne v `planovanie.html` ako `CAFLOU_USER_IDS` — `TEAM` (zoznam kolegov v Plánovaní práce) sa odvodzuje z jej kľúčov. **Oba zoznamy treba dopĺňať spolu**, inak nový kolega pribudne do Int tímu, ale nie do Plánovania práce (alebo naopak). Zistenie ID nového kolegu: `GET /api/v1/{account}/users` s Bearer tokenom z `caflou.env` (gitignored). Dominika Fiťmová (`71182`) doplnená 2026-09-23.

**Caflou API nemá endpoint pre zoznam statusov** — IDs sa zistia len z úloh ktoré daný status používajú.

**Important distinction:**
- `task_status_name === 'Hotové'` = úloha dokončená, ale stále **aktívna** (viditeľná)
- `t.finished === true` = úloha **ukončená** (skrytá, počítaná v "N ukončených skrytých")
- `setCaflouTaskStatus(cislo, task_id, statusName)` — mení status, aktualizuje cache, volá `refreshUlohy`, PATCHuje Caflou
- `finishCaflouTask` (✓ tlačidlo) nastaví `finished=true` a skryje úlohu

**Ukončené úlohy (finished tasks):**
- `finishedTasksOpen = new Set()` — sleduje ktoré projekty majú rozbalené ukončené úlohy
- `toggleFinishedTasks(cislo)` — pridá/odoberie cislo zo setu, volá `refreshUlohy`
- `unfinishCaflouTask(cislo, task_id)` — PATCHuje `finished=false`, obnoví úlohu v cache, volá `refreshUlohy`
- V `buildCaflouTasksHtml`: tlačidlo "▸ N ukončených" → rozbalí zoznam s ↺ tlačidlom na každej

**Task layout (two rows):**
- Riadok 1: názov úlohy (flex:1, kliknuteľný — otvára edit) + tlačidlá ✓ ✕
- Riadok 2: status `<select>` dropdown (sfarbený) + meno osoby + deadline + posledná poznámka (skrátená)
- **Interné úlohy** zobrazujú Caflou assignee (šedé), odznak spolupracovníkov (`+N`) a „P" odznak Plánovania práce.
- **Externé úlohy — meno špecialistu ostáva v kompaktnom riadku (2026-10-02, opravené nedorozumenie):** prvý pokus (ten istý deň) skryl meno špecialistu/odznak spolupracovníkov/„P" odznak v riadku 2 pre `isExt` úlohy — Jozef upresnil, že to NEBOL jeho zámer ("zle sme sa predtým pochopili... nechcel som vyhodiť profesistu pri všeobecnom prehľade profesistu vôbec nechcem vyhadzovať"). **Zrušené** — kompaktný riadok zobrazuje meno špecialistu (zelené) pri externých aj assignee (šedé) pri interných úlohách rovnako ako predtým, bez `isExt` rozlíšenia.
- **Skutočný zámer — skryť v EDIT FORME úlohy (`te-{editKey}`), nie v kompaktnom riadku:** priradenie internistu (`tu-{editKey}` select), tlačidlo „P Plánovať" (`tharmon-{editKey}`) a riadok „Spolupracovníci" (`tcollab-row-{editKey}`) sa pri externej úlohe **skryjú** (`style="display:${isExt?'none':''}"` na vytvorení, `toggleTaskExtBtn` ich live prepína symetricky s existujúcim `tspec-section`) — Jozef: "kolonku pridelenie - tam kde dávam internistov - a tiež spolupracovníkov a tiež možnosť plánovať, lebo plánujem iba internistov". Elementy ostávajú v DOM (len skryté, nie odstránené) — `saveCaflouTaskEdit` tak pri skrytom poli nezapíše nezmyselnú hodnotu, len zachová čo tam bolo predtým (rovnaký non-destruktívny vzor ako `tspec-section`).
- Overené headless testom: kompaktný riadok ukazuje špecialistu pri ext aj assignee pri int úlohe; v edit forme sú pri ext úlohe tieto tri prvky skryté, pri int viditeľné; prepnutie Interné→Externé v už otvorenej edit forme ich okamžite skryje bez nutnosti znova otvoriť úlohu.
- Edit sa otvára kliknutím na názov úlohy (nie cez ✎ ikonu — tá bola odstránená)

**Interné / Externé kategórie:**
- Rozdelenie podľa Caflou tagu `ext`: `(t.tags||[]).includes('ext')` = externá
- Externé úlohy sa zobrazujú prvé, potom interné
- Tag pri uložení: `t.tags = newExt ? ['ext'] : []` — žiadne skladanie tagov
- V edit forme: tlačidlo **"Interné ✓" / "Externé ✓"** (`id="ttype-{editKey}"`, `data-ext="0/1"`) — vizuálny toggle, uloží sa až pri **Uložiť**
- `toggleTaskExtBtn(editKey)` — prepína text/data-ext bez PATCHu
- **Caflou custom fields na taskoch nie sú dostupné cez API** — vracajú prázdne pole

**Špecialist na externej úlohe:**
- `extSpecCache[cislo] = {taskName: specialistName}` — načítané zo Supabase (requests→invitations[selected]→specialists) pri `loadCaflouTasks`
- `extSpecOverride[task_id] = specialistName` — manuálne priradenie pre staré úlohy, uložené v `localStorage('pmExtSpecOverride')`
- Priorita: `extSpecOverride[t.id]` → `extSpecCache[cislo][t.name]`
- V edit forme ext úlohy: dropdown profesia (auto-detekovaná z názvu úlohy) + dropdown špecialistov filtrovaný podľa profesie
- `loadSpecialists()` — fetchne `specialists` zo Supabase raz, cachuje v `specialistsList`
- `filterSpecDropdown(editKey)` — prefiltruje specialist select podľa vybranej profesie
- Profesia sa auto-detekuje z názvu úlohy: `uniqueProfs.find(p => t.name.toLowerCase().includes(p.toLowerCase()))`

**Editovanie a mazanie:**
- Edit forma má pole pre zmenu názvu (`id="tn-{editKey}"`), user select, date, ext toggle, specialist select (len pre ext)
- ✕ tlačidlo → `deleteCaflouTask(cislo, task_id)` — confirm → DELETE na Caflou API → remove from cache → refreshUlohy
- **Supabase fire-and-forget:** `.catch()` na Supabase query builderoch nefunguje — vždy použiť `.then(null, () => {})`

**Poznámky k externým úlohám (task notes, prepísané na Supabase 2026-08-12):**
- Primárne úložisko je Supabase `task_notes (id uuid, task_id bigint, cislo text, text text, created_at timestamptz)` — SQL: `supabase/task-notes-setup.sql`
- **Dôvod prepisu z Caflou comments API:** `GET /comments?commented_type=Task&commented_id=...` ignoruje filter server-side (overené priamym testom — dve rôzne `commented_id` hodnoty vrátili identické výsledky), rovnaký problém ako pri denníku projektov. Keďže sa fetchovala len 1. stránka (`per=100`), poznámka sa reálne stratila pod bot-komentármi (každá zmena statusu/výdavku/úlohy generuje jeden) hneď ako pribudlo dosť aktivity na účte — bola viditeľná hneď po pridaní (lokálny `unshift`), ale zmizla po opätovnom otvorení/reloade (nový fetch ju medzi bot-komentármi nenašiel)
- `taskNotesCache = {taskId: [{id,datum,text,created_at}]}` — `undefined` = nenačítané, `null` = načítava sa, `[]` = prázdne. Bulk-loadované v `loadCaflouTasks` (rovnaké miesto ako `task_email_threads`) — `sb.from('task_notes').select(...).in('task_id', taskIds)` pre všetky úlohy projektu naraz, žiadny per-task lazy fetch
- `preloadTaskNotes(cislo, taskId)` — fallback pre jednotlivú úlohu (Supabase `eq('task_id', taskId)`), použije sa len ak bulk-load cache pre daný task nepokryl (cache je `undefined`)
- `taskNotesOpen = new Set()` — ktoré úlohy majú rozbalený zoznam poznámok
- Posledná poznámka sa zobrazuje inline v riadku úlohy (skrátená); kliknutím sa rozbalia všetky
- `addTaskNote` — INSERT do Supabase (primárne), po úspechu **write-through backup** do Caflou comments (`caflou_task_id`, `.then(null, () => {})` fire-and-forget — Supabase fire-and-forget gotcha platí rovnako ako inde v repo). Po uložení sa zoznam automaticky zavrie (`taskNotesOpen.delete(taskId)`)
- `taskNotesCache` sa čistí pri `syncData()` (rovnako ako `taskEmailCache`) — nové dáta sa dotiahnu pri ďalšom `loadCaflouTasks`
- **Gotcha:** SQL migrácia (`task-notes-setup.sql`) musí bežať v Supabase **pred** používaním — inak insert zlyhá ticho (fire-and-forget backup zamaskuje chybu, ale primárny insert cez `addTaskNote` hodí toast s chybou, keďže tam je try/catch so `showToast`)
- **Vyriešené (2026-08-25):** živá tabuľka v Supabase sa rozišla od `task-notes-setup.sql` v repe — chýbal stĺpec `cislo` (insert hádzal `Could not find the 'cislo' column of 'task_notes' in the schema cache`) a naopak existoval nepoužívaný stĺpec `datum` (text, `not null` bez defaultu — z nejakej staršej verzie, appka dátum vždy počíta z `created_at` v JS, tento stĺpec sa nikde nečíta/nezapisuje) — po doplnení `cislo` insert padal na `datum` not-null constraint. Oprava priamo v Supabase SQL Editore (v kóde sa nič nemenilo): `alter table task_notes add column if not exists cislo text; alter table task_notes alter column datum drop not null; notify pgrst, 'reload schema';`. Ak sa podobný "column not found" objaví aj pri iných tabuľkách, over najprv reálnu schému (`select column_name, data_type from information_schema.columns where table_name = '...'`) namiesto predpokladu, že zodpovedá `.sql` súboru v repe — SQL súbory v repe sú len zámer/záloha, nie záruka toho, čo reálne beží.
- Poznámky napísané pred týmto prepisom (cez starý Caflou-comments flow) sa **nezobrazia** — v Supabase nie sú, historická obnova (analogická `recover-dennik.ps1`) zatiaľ nebola spravená

**Hromadné úpravy (bulk bar):**
- Status, fáza, termín (`bulkSetDeadline`), Interné/Externé, Ukončiť, Vymazať, Dopyty
- `bulkSetDeadline(cislo, date)` — nastaví `end_time` na všetkých označených úlohách (formát `YYYY-MM-DDT17:00:00+02:00`)

**Oficiálne mailové vlákno k externej úlohe (2026-07-29):**
- Supabase `task_email_threads (task_id bigint primary key, thread_url text, updated_at timestamptz)` — SQL: `supabase/task-email-thread-setup.sql`
- `taskEmailCache` — `{task_id: thread_url}`, načíta sa v `loadCaflouTasks` (`in('task_id', taskIds)`), cleared on `syncData`
- V riadku úlohy (len ext): ikona ✉️ — modrá/plná = `<a>` priamo na `thread_url` (nová karta); sivá/prázdna = `onclick` spúšťa buď `toggleTaskMailForm` (compose panel) alebo (ak URL už bolo zadané ručne) nič zvláštne
- **Ručné priradenie:** v edit forme externej úlohy (`tspec-section-{editKey}`) input `temail-{editKey}` (Gmail URL) vedľa výberu špecialistu; `saveCaflouTaskEdit` ho upsertne/zmaže v `task_email_threads`
- **Automatické — "Spustiť komunikáciu" (2026-07-29):** klik na neprideleného ✉️ → `toggleTaskMailForm(editKey)` otvorí `#tmail-{editKey}` panel (adresát predvyplnený z `specialistsList` emailu priradeného špecialistu, predmet `SKRATKA_PROFESIE ČÍSLO - NÁZOV`, textarea na text) → `sendOfficialMail(cislo, task_id, editKey)` zavolá Apps Script akciu `sendOfficialMail` (`GmailApp.sendEmail` + dohľadanie vzniknutého vlákna), výsledný `permalink` sa hneď uloží do `taskEmailCache` + `task_email_threads` bez ručného kopírovania URL
- **Vyžaduje redeploy Apps Scriptu** (zmena `doPost`) — pozri "Apps Script gotchas"

**Popis úlohy z Caflou, editovateľný (2026-09-18):** Caflou `/tasks` už v bežnom fetchi (`loadCaflouTasks`) vracia aj pole `description` (rich-text HTML, presne to čo je v Caflou na karte úlohy) — netreba extra API volanie na čítanie. Pôvodne (prvá verzia, ešte ten istý deň) bol len read-only náhľad — Jozef chcel priamo aj **písať/upravovať** popis v appke, nie len vidieť, takže prerobené na `<textarea id="tdesc-{editKey}">` v edit forme, hneď nad poľom na názov.
- **HTML ↔ plain text konverzia** (`taskDescToPlainText`/`plainTextToTaskDescHtml`) — popis z Caflou môže byť bohatý HTML (často prilepený z Wordu, s `<o:p>` a pod.), na editáciu v obyčajnej textarei sa najprv "odstriehne" na čistý text (`taskDescToPlainText`: nastaví HTML do dočasného `<div>` a prečíta `.textContent` — bezpečnejšie než regex, mimochodom odstraňuje aj XSS riziko, ktoré malo pôvodné `innerHTML`-zobrazenie). Pri ukladaní sa čistý text jednoducho zabalí späť do `<p>...</p>` s `<br>` namiesto nových riadkov (`plainTextToTaskDescHtml`) — **pôvodné bohaté formátovanie (tučné, odkazy, viacero odsekov) sa needituje ani nezachová 1:1**, len samotný text prežije round-trip. Toto je vedomý kompromis kvôli jednoduchosti, nie bug.
- `saveCaflouTaskEdit` číta `#tdesc-{key}`, cez `plainTextToTaskDescHtml` skonvertuje a pošle v PATCH tele ako `description` (rovnaký `{task: {...}}` vzor ako `name`/`end_time`) — **overené naostro** (2026-09-18): vytvorená dočasná testovacia úloha, PATCH `description`, GET na potvrdenie zhody, úloha hneď zmazaná.

**„Spolupracujúci užívatelia" na úlohe (`user_ids`, HOTOVO 2026-10-01):** Caflou má na úlohe okrem hlavného riešiteľa (`target_user_id`) aj samostatné pole `user_ids` (pole Caflou `user_id` hodnôt, rovnaký `id` priestor ako `CAFLOU_USERS`/`target_user_id`) na ďalších ľudí, ktorí na nej pracujú — objavené 2026-09-23 (117 z 1516 úloh malo vtedy neprázdne `user_ids`, nastavené už priamo v Caflou UI), implementované o pár dní na Jozefovu žiadosť („chcem v dashboarde vidieť keď na jednej úlohe robia viacerí a mať možnosť ich aj prideliť rovno").
- **Zobrazenie:** malý odznak `+N` vedľa mena hlavného riešiteľa v riadku úlohy (`buildCaflouTasksHtml`), `title` atribút so zoznamom mien pri hoveri.
- **Editovanie:** v edit forme úlohy nový `<select multiple size="3">` („Spolupracovníci:") pod riadkom s riešiteľom/termínom, predvyplnený aktuálnym `t.user_ids`, zoznam rovnaký ako hlavný riešiteľ (`CAFLOU_USERS`).
- `saveCaflouTaskEdit` číta vybrané `selectedOptions`, aktualizuje `t.user_ids` lokálne aj v PATCH tele (`user_ids: [...]`) rovnakým `{task:{...}}` vzorom ako `target_user_id`/`description`.
- **Vedome mimo rozsahu** (nebolo žiadané): nezapočítava sa do „Int tím" vyťaženia (`openIntTimModal` stále počíta len `target_user_id`) — zatiaľ čisto zobrazenie + priradenie na úlohe samotnej.
- Overené headless testom (podvrhnutý `fetch`): odznak `+1` s tooltipom, multi-select predvyplnený existujúcimi spolupracovníkmi, zmena výberu sa uloží lokálne aj do PATCH tela.

**Functions:** `loadCaflouTasks`, `buildCaflouTasksHtml`, `setCaflouTaskStatus`, `finishCaflouTask`, `unfinishCaflouTask`, `toggleFinishedTasks`, `createCaflouTask`, `toggleTaskEdit`, `toggleTaskExtBtn`, `saveCaflouTaskEdit`, `deleteCaflouTask`, `loadSpecialists`, `filterSpecDropdown`, `preloadTaskNotes`, `buildTaskNotesHtml`, `toggleTaskNotes`, `addTaskNote`, `bulkSetDeadline`, `toggleTaskMailForm`, `sendOfficialMail`

### Fáza-tag na úlohách (`TASK_FAZA_TAGS`) — nezávislé od projektovej fázy

Každá Caflou úloha môže mať v `tags` jeden z `TASK_FAZA_TAGS = ['AŠ','SZ','DSP','PS','RP','INŽ']` (farby `TASK_FAZA_COLOR`, labely `TASK_FAZA_LABEL`) — označuje, ku ktorej fáze projektu sa úloha vzťahuje. Toto je **nezávislé** od `stavMap`/`CAFLOU_STATUS_MAP` (celkový stav projektu) — jedna úloha má svoj vlastný fáza-tag bez ohľadu na to, v akej fáze je práve projekt ako celok (napr. RP úloha môže existovať aj keď je projekt ešte v Projekcii).

- `getTaskFazaTag(t)` — vytiahne fáza-tag z `t.tags`
- `caflouTaskFazaFilter[cislo]` — per-projekt filter, `setTaskFazaFilter(cislo, tag)` prepína (klik na už aktívny filter ho zruší)
- Netagované úlohy sú viditeľné vždy, bez ohľadu na aktívny filter (aj v bulk-select cez `bulkSelectAll`)
- **Filter-štítky zoradené podľa postupnosti fáz, nie podľa poradia vzniku úloh (opravené 2026-10-02):** `usedTags` v `buildCaflouTasksHtml` bolo `[...new Set(allActive.map(getTaskFazaTag).filter(Boolean))]` — poradie štítkov tak zodpovedalo tomu, v akom poradí sa v `allActive` prvýkrát objavila úloha s daným tagom (typicky poradie vzniku úloh v Caflou), nie chronologickej postupnosti fáz. Jozef nahlásil konkrétny prípad: RP úloha vznikla skôr než PS, takže štítky ukazovali „RP PS" zľava doprava namiesto „PS RP". Opravené na `TASK_FAZA_TAGS.filter(tag => allActive.some(t => getTaskFazaTag(t) === tag))` — vždy v poradí `AŠ, SZ, DSP, PS, RP, INŽ`, len vynechá tagy, ktoré sa v projekte nevyskytujú.

### Šablóny úloh (`task_templates`)

Supabase tabuľka `task_templates (id uuid, name text, tasks jsonb, created_at timestamptz)` — `tasks` je pole `{name, faza, ext}` (faza = jeden z `TASK_FAZA_TAGS` alebo `null`, ext = bool).

- `taskTemplates` — cachované v pamäti (`null` = nenačítané), `loadTaskTemplates()` fetchne raz zo Supabase
- **Správa šablón:** `openTmplMgr()` → `#tmplMgrModal`, zoznam (`renderTmplMgrList`) + editor jednej šablóny (`openTmplEdit`/`renderTmplEditForm`) — riadky úloh s názvom a fáza-selectom, `saveTmplEdit`/`deleteTmpl`
- **Interné/Externé prepínač v šablóne odstránený (2026-10-02):** úloha v šablóne mala pôvodne aj `ext` bool (`toggleTmplTaskExt`), takže `applyTmplTasks` vedela vytvoriť externú Caflou úlohu úplne mimo systému dopytov (bez `folder_url`/termínov/prepojenia na profesistu) — Jozef: "externá úloha by bez dopytu ani nemala existovať". Odteraz `{name, faza}` bez `ext`, `applyTmplTasks` vytvára vždy len interné úlohy (`tags: [faza].filter(Boolean)`, žiadny `ext`). Staré šablóny uložené so starým `{..., ext:true}` tvarom fungujú ďalej — pole `ext` sa už len ignoruje, nepadá na ňom nič.
- **Aplikovanie na projekt:** tlačidlo **"📋 Šablóna"** v detaile projektu → `openTmplPicker(cislo)` → vyber šablónu → `renderTmplPicker` ukáže checkboxy jej úloh (predvolene všetky zaškrtnuté) → `applyTmplTasks(cislo)` vytvorí v Caflou reálnu úlohu pre každú zaškrtnutú (`POST /tasks`, `tags: [ext?'ext':null, faza].filter(Boolean)`), doplní `p.caflou_task_ids`, invaliduje cache a znovu načíta úlohy projektu

**Prepojenie na harmonogram (ROZPRACOVANÉ, len návrh z konverzácie 2026-07-08, nič ešte neimplementované):**

Jozef: interná úloha (projekčná práca) a riadok v harmonograme sú "jedna a tá istá vec" videná z dvoch strán — úloha má dátumy rovnako ako harmonogram riadok. Nie každá interná úloha ale patrí do harmonogramu (napr. "vystavenie faktúry" nie je projekčná práca) — treba samostatný príznak.

Navrhovaný mechanizmus (obe cesty vedú k tomu istému: nenaplánovanému `harmonogram` riadku s už vyplneným `caflou_task_id`, čaká len na doplnenie projektanta/trvania/alokácie):
1. **Zo šablóny** — úloha v šablóne by dostala ďalší príznak "patrí do harmonogramu" (+ pri SZ/DSP-PS/RP výber podpodfázy: príprava/koordinácia/dopracovanie). `applyTmplTasks` by pre takto otagované úlohy rovno vytvorila aj `harmonogram` riadok.
2. **Manuálne, kedykoľvek dodatočne** — rovnaký príznak (fáza + podpodfáza) dostupný aj v bežnom edit formulári úlohy (`toggleTaskEdit`/`saveCaflouTaskEdit`, vedľa Interné/Externé prepínača) — dôležité najmä pre **Štúdiu**, ktorá nemá trojblokovú štruktúru a jej úlohy Jozef zakladá úplne manuálne (nie zo šablóny).

Dôvod, prečo toto vzniklo: diskusia o tom, že súčasná harmonogram-simulácia (`harmSimulujRealne`) je čisto predikcia dopredu bez spätnej väzby z reality — Caflou už má reálne odpracované hodiny (projektanti si vykazujú na úlohy), len sa z nich "nie sme múdri". Zámer do budúcna: časť grafu pred dneškom prestať simulovať a ukazovať z reálne vykázaného času (koľko z alokácie sa minulo/ostáva — viditeľné len Jozefovi/šéfovi, nie projektantovi), časť po dnešku ostáva plán/predikcia ako doteraz. Toto si ale vyžaduje spoľahlivé 1:1 prepojenie `harmonogram` riadku (podfázy) na konkrétnu Caflou úlohu, na ktorú sa vykazuje — u nových podfáz bude 1 úloha = 1 podfáza, u starších existuje aj prípad jednej úlohy zdieľanej naprieč všetkými tromi podfázami (tam by porovnanie malo byť len na úrovni celej fázy, nie podfázy). Vizuálne pre "zaostáva/predbieha plán" bude treba tretí kanál nezávislý od farby (tá už nesie identitu projektu) a šrafovania (to už nesie simulované zdržanie) — napr. orámovanie pruhu.

### Zápisky (chronologický prehľad)

Tlačidlo **Zápisky** v headeri → `openChronoModal()` → `#chronoModal`.

- `buildChronoContent()` — zbiera **top-level** záznamy (`!parent_id`) z `dennikMap` (všetky projekty, alebo len filtrovaný projekt) + `taskNotesCache` (len lazy-loaded úlohy), zoradí podľa `created_at` desc, zobrazí posledných 50
- Záznamy z denníka: cislo sivé/malé, názov projektu tučný/tmavý; záznamy z úloh: názov úlohy
- `chronoAddDennik()` — pridá nový záznam do denníka priamo z modálu (cieľový projekt = `#chronoProjVal`), volá `buildChronoContent()` bez zavretia modálu
- **Poznámka:** task notes sa zobrazia len ak boli v tejto session lazy-loaded (user otvoril projekt)

**Výber/filter projektu (2026-07-29):** `#chronoAddCislo` dropdown nahradený autocomplete inputom (`#chronoProjQ` + hidden `#chronoProjVal` + `#chronoProjDrop`, rovnaký `.proj-search-wrap`/`.proj-dropdown` vzor ako `fPonukyQ` v ponuky-filtri) — `onChronoProjQ()` našepkáva podľa písania (vynecháva Archív), `selectChronoProj()` naplní `chronoProjVal` a **zároveň** prefiltruje `buildChronoContent()` na daný projekt (jeden ovládací prvok = cieľ nového zápisu aj filter zobrazenia), `clearChronoProj()`/✕ tlačidlo zruší filter. Prázdny input = žiadny filter (všetky projekty).

**Vybaviť ešte dnes:** ak existujú `today && !done` top-level záznamy (po aplikovaní filtra), zobrazia sa v sekcii "🔥 Vybaviť ešte dnes (N)" nad hlavným zoznamom "Všetky zápisky".

**Podvlákno v Zápiskoch:** rovnaké správanie ako v detaile projektu (klik na text zápisu rozbaľuje/zbaľuje, posledné 3 odpovede vždy viditeľné) — zdieľa `dennikThreadOpen` Set aj `buildDennikThreadPreviewHtml`/`buildDennikRepliesHtml` s `buildDennikListHtml`, keďže obe miesta čítajú ten istý `dennikMap`.

**Gotcha — duplicitné DOM prvky (2026-09-24):** `toggleDennikThread` prekreslí vlákno **súčasne** v detaile projektu (`#dlist-{cislo}`, je stále v DOM aj keď je zbalený) aj v modáli Zápisky, takže pole odpovede existuje 2×. Pôvodné `getElementById('ri-…')` v `addDennikReply` našlo vždy prvé (prázdne, v detaile projektu) → odpoveď z modálu sa potichu neuložila („nejde mi potvrdiť a uložiť"). Teraz `addDennikReply(cislo, parentId, src)` berie vstup z prvku, z ktorého prišiel klik/Enter (`this`), a `id` na vstupe je odstránené. **Pravidlo:** pri UI, ktoré sa renderuje na viacerých miestach naraz z jedného zdroja (detail projektu + modál), nikdy nespoliehať na `id` — hľadať vstup relatívne k prvku, ktorý akciu vyvolal.

**Zápis bez projektu (2026-09-15):** `chronoAddDennik()` už nevyžaduje vybraný projekt — prázdny `#chronoProjVal` znamená všeobecnú poznámku, uloží sa do `dennikMap['']` (prázdny reťazec ako kľúč, nie `null` — `dennik.cislo` má v Supabase `NOT NULL` constraint, overené priamym test-insertom). V `buildChronoContent()`/`renderChronoEntry` sa takýto záznam zobrazí s `projName:'Bez projektu'` a bez cislo-odznaku. Caflou-backup zápis (`caflouAddComment`) sa preň automaticky vynechá — `projects.find(x => x.cislo === '')` nikdy nič nenájde. **Tieto záznamy sa zobrazujú len v globálnom Zápisky modáli** (keď nie je aktívny filter na konkrétny projekt), nie v detaile žiadneho projektu — `buildDennikListHtml(cislo)` sa volá vždy s konkrétnym `cislo`, nikdy s `''`.

### Gemini integration

`geminiZhrnVsetky()` calls Apps Script (`cfg.url`) action `zhrniProjekt` for each visible project. Result stored in `geminiMap`. Ak sú pre projekt načítané úlohy v `caflouTasksCache`, zahrnie aj posledné 3 poznámky každej externej úlohy (rovnako ako `geminiZhrnProjekt`).

**Zbaliteľné "Zhrnutie AI" v detaile (2026-08-12):** default skryté (šetrí miesto pri dlhších zhrnutiach) — `gemExpandedSet` (`localStorage('pmGemExpanded')`, obsahuje `cislo` rozbalených projektov), `toggleGemSummary(cislo)` prepína `display` na `#gem-detail-{cislo}` + šípku `#gem-arrow-{cislo}` priamym DOM zásahom (nie cez re-render, rovnaký dôvod ako inde — nesmie kolabovať iné otvorené detaily). Klik na "✦ Zhrnúť" (`geminiZhrnProjekt`) rozbalí automaticky, ak bolo zbalené, nech je nové zhrnutie hneď vidno.

`geminiZhrnPortfolio()` — tlačidlo **Stav** v headeri. Zbiera posledné 3 denník záznamy zo všetkých nearcivovaných projektov + posledných 30 emailov zo SHEET_MAILY. Posiela do Apps Script `action: 'zhrniPortfolio'`. Výsledok zobrazí v `#portfolioModal`.

**Apps Script akcie** (`cfg.url`, `doPost` → if/else if, nie switch):
- `zhrniProjekt` — zhrnutie jedného projektu (cislo, nazov, faza, text)
- `getMaily` — maily pre jeden projekt (cislo) zo SHEET_MAILY → `{maily:[...]}`
- `getKontakty` — Google Contacts cez People API → `{contacts:[...]}`
- `zhrniPortfolio` — celkový stav portfólia (text = denníky aktívnych projektov so zápismi, 1 záznam/projekt)
- `extractMetadata` — nájde `TS_ASR.pdf` v Drive priečinku, skonvertuje cez Drive API v3 (multipart upload) na GDoc (OCR), prečíta text, Gemini extrahuje `{nazov, stavebnik, miesto, parcely, lv}` ako JSON
- `buildFolderTree` — rekurzívne prechádza Drive priečinok; vracia JSON strom `{name, files[], subfolders[]}`; v každom priečinku `TS_*.pdf` vždy prvý, výkresy zoradené numericky podľa prefixu
- `generateZoznam` — vygeneruje „A – Zoznam dokumentácie" ako GDoc (kópia `VZOR_ZOZNAM_ID` šablóny), zapíše do Drive priečinka projektu
- `generateSuhrn` — vygeneruje „B – Súhrnná správa" (kópia `VZOR_SUHRN_ID`), obsah generuje Gemini z textu tech správ
- `createDocInFolder(title, text, parentFolderId, templateId)` — `makeCopy()` šablóny → zapíše obsah s Arial štýlom
- `sendOfficialMail` (2026-07-29) — `{to, subject, body}` → `GmailApp.sendEmail()`, počká 2s, `GmailApp.search('in:sent to:"..." subject:"..."')` nájde vzniknuté vlákno, vráti `{ok, threadId, permalink}` (`#all/{threadId}` formát, funguje bez ohľadu na label). Volané z `sendOfficialMail()` v `index.html` — pozri "Oficiálne mailové vlákno" nižšie
- `findKoordinaciaFolder` (2026-08-28) — `{cislo}` → nájde priečinok projektu na Shared Drive `1_PROJEKTY` (`PROJECTS_DRIVE_ROOT_ID`) podľa prefixu (`26-026` → `2026-026`), v ňom podpriečinok `20_KOORDINACIA`, vráti `{ok, url}`. Volané z `getKoordinaciaFolderUrl()` v `index.html` pri batch vytváraní dopytov — pozri "Dopyty" vyššie

**Apps Script gotchas:**
- Gmail oprávnenia môžu expirovat — treba spustiť `sledujMaily` manuálne z editora aby sa zobrazil OAuth popup
- Po každej zmene kódu treba aktualizovať nasadenie (Deploy → Manage → nová verzia)
- Trigger `sledujMaily` — time-driven, každú hodinu; hľadá `newer_than:1d label:inbox`
- Trigger `sledujKomentare` — time-driven (nastaviť ručne, odporúčaná každá hodina, prípadne kratšie ak je vysoký objem aktivity) — sleduje nové **ľudské komentáre na projektoch napísané priamo v Caflou** (kolega), zapisuje ich do Supabase `dennik` → tým sa automaticky spustí existujúci push webhook (žiadna extra logika netreba). Detaily nižšie.
- `oauthScopes` v `appsscript.json` musí obsahovať `https://mail.google.com/`, `drive` (`https://www.googleapis.com/auth/drive`) aj `documents` (`https://www.googleapis.com/auth/documents`) — inak `DriveApp`/`DocumentApp` hádzajú permissions error
- `doPost` **musí mať try-catch** okolo celého tela — inak nekachnutý exception vráti HTML bez CORS hlavičiek → prehliadač dostane "Failed to fetch"
- Gemini model: `gemini-2.5-flash` — `volajGemini` aj `analyzovatGemini` používajú tento model. `gemini-2.0-flash` a `gemini-2.0-flash-lite` majú `limit: 0` na free tier (nefungujú)
- **Gemini API key (nie OAuth)** — `volajGemini` aj `analyzovatGemini` volajú `generativelanguage.googleapis.com` s `?key=GEMINI_API_KEY`. OAuth/Vertex AI prístupy nefungujú bez GCP admin prístupu. Pri rate limitoch → AI Studio PAYG (aistudio.google.com → Billing → pay-as-you-go)
- `akcia_zhrniPortfolio` **nepoužíva SYSTEM_PROMPT** ani SHEET_MAILY — prompt by bol príliš dlhý (429). Používa vlastný krátky prompt, max 4000 znakov
- Frontend `geminiZhrnPortfolio` posiela len aktívne projekty **so zápismi**, 1 najnovší záznam/projekt, max 3000 znakov; fetch má AbortController timeout 60s
- `volajGemini` retry sleep: 5s (nie 30s) — rýchlejšie zlyhanie pri rate limite; po 3 pokusoch hodí zrozumiteľnú správu
- Apps Script kód záloha: `appscript/Code.gs` v repozitári (treba manuálne kopírovať do editora pri zmenách)
- **`fetch` do Apps Script nesmie mať `Content-Type: application/json` header** — spúšťa CORS preflight ktorý Apps Script nezvláda. `callScript()` v `suhrn.html` posiela fetch bez headers (telo je string JSON → Apps Script ho parsuje cez `JSON.parse(e.postData.contents)`)
- **PDF OCR cez Drive API v3**: multipart upload `https://www.googleapis.com/upload/drive/v3/files?uploadType=multipart&convert=true` s `Authorization: Bearer ScriptApp.getOAuthToken()` → skonvertuje PDF na Google Doc → číta text cez `DocumentApp.openById()` → zmaže temp súbor
- **`makeCopy()` namiesto `DocumentApp.create()`** — zachováva fonty, okraje, rozloženie stránky zo šablóny. ID šablón: `VZOR_ZOZNAM_ID`, `VZOR_SUHRN_ID` (konštanty v Code.gs)

### Externý profesista → automatický dopyt → automatické priradenie (ODSTRÁNENÉ, 2026-10-02)

**Táto sekcia popisovala dávno neplatné správanie** — Jozef pri bežnej práci narazil na pozostatky: tlačidlo 📋 "Vytvoriť dopyt" pri jednotlivej externej úlohe (`createDopytFromTask`) a 📋 "Dopyty" v bulk lište pri výbere viacerých úloh (`bulkCreateDopyty`) vytvárali `requests` riadok priamo z existujúcej Caflou úlohy, **obídúc celý aktuálny tok dopytov** (žiadny `folder_url`, žiadne `podklady_datum`/`hotovo_datum`, fáza sa brala z aktuálnej fázy projektu, nie z výberu užívateľa) — Jozef: "to je tušim napojené ešte na staré dopyty, ktoré už nepoužívame". Pri tej príležitosti sa zistilo, že aj popisovaný dropdown „— externý profesista —"/pole „Profesia" v rýchlom formulári na vytvorenie úlohy (`createCaflouTask`) bolo už **mŕtve** — pole `uf-prof-{cislo}` sa síce zobrazilo pri prepnutí na "Externé", ale jeho hodnota sa nikde nepoužívala (nezapisovala sa ani do úlohy, ani do žiadneho dopytu).

**Odstránené:** `createDopytFromTask`, `bulkCreateDopyty` (vrátane oboch tlačidiel, ktoré ich volali), pole `uf-prof-{cislo}` a jeho show/hide logika v `toggleNewTaskExt`/`createCaflouTask`.

**Jediný aktuálny spôsob, ako vznikne dopyt pre profesiu, je teraz výhradne cez „📨 Dopyty" modal** (pozri "Dopyty" nižšie) — buď `saveDopytyBatch` (vytvorí novú Caflou úlohu + dopyt naraz), alebo „+ Priradiť dopyt k existujúcej úlohe" (Dohodnutá spolupráca, pre úlohy ktoré už existujú/sú dohodnuté mimo systému).

**Druhé kolo, ešte v ten istý deň — zrušený Interné/Externé prepínač aj z rýchleho formulára úlohy a zo šablón (2026-10-02, Jozef: "externá úloha by bez dopytu ani nemala existovať"):** po odstránení `createDopytFromTask`/`bulkCreateDopyty` vyššie zostávali ešte dve miesta, kde šlo vytvoriť externú Caflou úlohu úplne mimo systému dopytov — rýchly formulár "Pridať" v detaile projektu (`toggleNewTaskExt`/`createCaflouTask`, prepínač Interné/Externé) a šablóny úloh (`toggleTmplTaskExt`, pole `ext` na úlohe v šablóne, pozri "Šablóny úloh" vyššie). Oba teraz vytvárajú **vždy len interné** úlohy — `createCaflouTask` nemá prepínač ani `tags:['ext']` vôbec, `applyTmplTasks` ignoruje prípadné staré `ext:true` v uložených šablónach. **Jediná cesta k externej úlohe je teraz výhradne „📨 Dopyty".** Prepínač Interné/Externé v **edit forme existujúcej** úlohy (`toggleTaskExtBtn`, pozri "Interné/Externé kategórie" vyššie) ostáva nedotknutý — rieši preklasifikovanie úloh, ktoré do appky prišli inou cestou (vytvorené priamo v Caflou, alebo staré úlohy spred tejto zmeny), nie vytváranie nových.

### Notifikačné badges

**Modrá bodka** — nový zápis v denníku (od posledného otvorenia projektu):
- `hasDennikBadge`: `dennikMap[p.cislo].some(e => new Date(e.created_at) > pmSeenAt[p.cislo])`
- Zmizne hneď pri `toggleProjDetail` — uloží `pmSeenAt[cislo] = now`, odstráni `.nbadge` z DOM

**Zelená bodka** — čaká cenová ponuka (`submitted` invitation):
- `hasPonukyBadge = ponukyBadgeSet.has(p.cislo)`
- Zmizne hneď pri `toggleProjDetail` — `ponukyBadgeSet.delete(cislo)`, odstráni `.nbadge` z DOM
- `ponukyBadgeSet` sa obnoví zo Supabase pri každom `syncData()` — ak ponuka stále čaká, bodka sa vráti po sync

**Badge `ponuka ↗` na úlohe** — `taskPonukySet.has(t.id)` → link `ponuky.html?task_id={t.id}` priamo na daný dopyt

**Inicializácia v `syncData()`:**
```javascript
const { data: submittedInvs } = await sb.from('invitations').select('request_id').eq('status','submitted');
const reqIds = [...new Set(submittedInvs.map(i => i.request_id))];
const { data: reqs } = await sb.from('requests').select('id,project_cislo,caflou_task_id').in('id', reqIds);
ponukyBadgeSet = new Set(reqs.map(r => r.project_cislo).filter(Boolean));
taskPonukySet  = new Set(reqs.map(r => r.caflou_task_id).filter(Boolean));
```
- `pmSeenAt` pre nové projekty sa inicializuje na `now()` — historické záznamy nevyvolajú badge

### Web Push notifikácie

**Súbory:**
- `sw.js` — service worker (push event → `showNotification`, notificationclick → focus/open tab)
- `supabase/functions/send-push/index.ts` — Deno edge function (`npm:web-push`)
- `supabase/push-setup.sql` — tabuľka `push_subscriptions (endpoint text unique, subscription jsonb)`
- `supabase/PUSH-SETUP.md` — inštrukcie na nasadenie (VAPID kľúče, edge function, DB webhooks)

**Flow:**
1. User klikne 🔔 → `registerPush()` → uloží subscription do `push_subscriptions` cez Supabase
2. DB webhook (Supabase Dashboard → Database → Webhooks) volá edge function `send-push`:
   - `invitations` UPDATE → status `submitted` (a predtým nebol) → push "Nová cenová ponuka"
   - `dennik` INSERT → push "Nový zápis v denníku"
3. Edge function fetchne všetky subscriptions, odošle push, zmaže expirované (HTTP 410)

**VAPID kľúče** uložené v Supabase Edge Function Secrets (`VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`). `SUPABASE_URL` a `SUPABASE_SERVICE_ROLE_KEY` sú nastavené automaticky.

**`registerPush()`** — v `index.html` aj `ponuky.html`; konštanta `VAPID_PUBLIC` + helper `urlBase64ToUint8Array()`; auto-init IIFE po načítaní stránky (tiché — bez promptu).

**Gotcha — nasadenie edge function je manuálne:** `supabase/functions/send-push/index.ts` v repe je len záloha, **git push ju nenasadí** — po každej zmene treba ísť do Supabase Dashboard → Edge Functions → `send-push` → Deploy a vložiť aktuálny obsah súboru (rovnaký postup ako Apps Script `Code.gs`).

**Vyriešené (2026-08-12):** `url` v payloadoch (`ponuky.html`/`index.html` cesty) mala natvrdo starú GitHub adresu `jozefperichta-ctrl.github.io` (namiesto aktuálnej `architt-ctrl.github.io`, overené 404 vs 200) — klik na notifikáciu preto skončil na 404 mieste presmerovania na dashboard. Opravené v repe aj redeploynuté v Supabase Dashboard, otestované priamym volaním edge function (`curl POST .../functions/v1/send-push` so synteticky zostaveným `{table:'dennik',type:'INSERT',record:{...}}` payloadom, `Authorization: Bearer <anon key>` — nevyžaduje service role key ani reálny insert do `dennik`, edge function si údaje zo `sbGet` ťahá interne) → `{"ok":true,"sent":1,"expired":0}`, notifikácia s opravenou URL potvrdená naživo.

### Vyťaženie tímu

Dva tlačidlá v headeri:

**Ext tím** — `openVytazenieModal()`:
- Scanuje všetky Caflou úlohy (paginated), berie len úlohy v aktívnych projektoch
- Špecialist = `task_specialists[task_id]` alebo `extSpecOverride[task_id]`
- Skupiny podľa profesie (`specialistsList[spec.name].profession`, len prvá), abecedne; `—` na konci
- V rámci profesie: zoradené podľa počtu úloh zostupne
- Cache: `_vytazenieCache`, invalidovaný pri `syncData`

**Int tím** — `openIntTimModal()`:
- Scanuje rovnako, ale berie len úlohy **bez tagu `ext`** (interné)
- Člen tímu = `CAFLOU_USERS[t.target_user_id]`
- Zoradené podľa počtu úloh zostupne; nepriradené (`—`) na konci
- **Interaktívny modal** — mení status (`intTimSetStatus`) a ukončuje (`intTimFinishTask`) priamo v modáli bez zatvorenia
- Raw data v `_intTimData = {tasks, projects}`, HTML generuje `buildIntTimHtml(data)` pri každej zmene
- `_intTimData = null` v `syncData()` → vynutí refetch pri ďalšom otvorení
- **Úlohy v karte člena zoskupené podľa projektu (2026-07-03, Jozef):** hlavička skupiny = číslo (sivé) + názov projektu (tučný) raz, úlohy pod ňou odsadené bez opakovania čísla; skupiny zoradené podľa čísla projektu

### Financie (príjmy/výdavky projektov, 2026-07-30)

Tlačidlo **„💰 Financie"** v headeri → `openFinancieModal()` → `#financieModal`.

- Zdroj dát: Caflou **`transfers`** (rovnaký resource ako existujúce `createCaflouExpense` v `ponuky.html`) — `kind` môže byť `"income"` (príjem) aj `"expense"` (výdavok), obe naviazané na `project_id`. Na rozdiel od `project_id` filtra (ignorovaný server-side, rovnaký problém ako pri `/tasks`/`/comments`) **`kind` filter funguje server-side** (overené: `expense` 1305 + `income` 180 = presne 1485 = total bez filtra) — napriek tomu sa fetchuje bez `kind` filtra a delí sa klientsky, aby stačil jeden prechod stránok
- `GET /transfers?per=100&page=N` — paginated (~15 strán pri súčasnom objeme ~1500 záznamov), filtruje sa `!t.trash`; každý transfer už obsahuje `project_id` priamo, netreba extra lookup
- `financieByProject(data)` spáruje `t.project_id` s dashboard projektom cez `p.caflou_id` (rovnaké `p.caflou_id = p.id` ako v `suhrn.html`), vynechá `Interná réžia`, sčíta `prijmy`/`vydavky` per `cislo`, a zároveň buduje `byFaza` (per-fáza súčty, kľúč `'—'` pre bez fázy)
- Cache: `_financieData` (plochý zoznam `{id,kind,project_id,task_id,value,name,date,faza}`), invalidovaný v `syncData()` spolu s `financieOpenSet = new Set()`
- **Modal** — zoznam projektov (súčty príjmy zelené/výdavky červené/bilancia tučná farebná podľa znamienka), klik na riadok rozbalí (`toggleFinancieRow`) jednotlivé položky (dátum, fáza-badge, názov, suma) zoradené podľa dátumu zostupne
- **Vyhľadávanie projektov (2026-08-26):** `#financieSearch` input nad zoznamom (statický v modáli, mimo `#financieContent`, takže si drží focus počas pretláčania) — `onFinancieSearch(v)` ukladá do `financieSearchQuery` a prekresľuje len obsah; `buildFinancieHtml()` filtruje `list` podľa `cislo`/`nazov`. Resetuje sa (aj input hodnota) pri každom `openFinancieModal()`, s auto-focusom keď sa berie z cache
- **Delenie podľa fázy (2026-08-26):** Caflou `transfers` majú vlastné pole `tags` (rovnaké ako Caflou úlohy) — využíva sa existujúci `TASK_FAZA_TAGS`/`TASK_FAZA_COLOR`/`TASK_FAZA_LABEL` systém (pozri "Fáza-tag na úlohách"). Fáza transferu sa určí: (1) priamo z `t.tags` ak transfer má fáza-tag, inak (2) z fáza-tagu naviazanej Caflou úlohy cez `t.task_id` → `_financieTaskFazaMap[task_id]` (mapa `task_id → fázaTag|null`, postavená jednorazovým paginovaným scanom **všetkých** Caflou úloh `/tasks?per=100&page=N` — rovnaký vzor ako `openVytazenieModal` — cachovaná v `_financieTaskFazaMap`, invalidovaná pri `syncData()`). V rozbalenom riadku projektu sa nad zoznamom položiek zobrazí farebný súhrn `fazaBar` (súčty prijmy/vydavky per fáza + „bez fázy"), pri manuálnom pridávaní pribudol `<select>` fázy ktorý sa ukladá ako `tags` na nový transfer
- **Manuálne pridanie** (`saveFinancieEntry(cislo, kind)`) — v rozbalenom riadku formulár Názov + Suma + Dátum + Fáza (bez poľa na firmu, zámerne — pozri gotcha nižšie), tlačidlá **+ Príjem** / **+ Výdavok** → `POST /transfers` s `{transfer:{kind, project_id: p.caflou_id, name, value, currency:'EUR', date, tags:[faza]}}`, po úspechu sa záznam pridá do `_financieData` a modal sa prekreslí bez nového fetchu
- **Editácia a mazanie existujúcich položiek (2026-08-26):** pri každej položke (v rozbalenom stave) ✎/✕ ikony. ✎ → `financieEditId = t.id` (jednoduchý globálny stav, len jedna položka naraz), riadok sa nahradí inline formulárom (názov/suma/dátum/fáza) → `saveFinancieEditEntry(cislo, id)` optimisticky prepíše lokálny záznam v `_financieData` a prekreslí, potom `PATCH /transfers/{id}` s `{transfer:{name, value, date, tags:[faza]}}` (kind sa needituje — zriedkavá potreba, rieši sa zmazaním a novým pridaním). ✕ → `deleteFinancieEntry(cislo, id)` s `confirm()`, optimisticky odstráni zo `_financieData`, potom `DELETE /transfers/{id}`
- **Gotcha — company_id pri manuálnom výdavku:** rovnaká Caflou vlastnosť ako pri `createCaflouExpense` v `ponuky.html` — ak sa nepošle `company_id`, Caflou ho automaticky priradí ku **klientovi projektu**, nie k dodávateľovi. Vedomé rozhodnutie (Jozef, 2026-07-30): formulár pole na firmu nemá (jednoduchosť), takto vzniknuté zle priradenie sa opraví ručne priamo v Caflou keď treba — netreba to considerovať za bug

### Dopyty (cenové ponuky pre profesie, 2026-08-28)

**Kontext/dôvod presunu z `ponuky.html`:** pôvodne mal `ponuky.html` dva samostatné taby — „Dopyty" (zoznam zoskupený podľa projektu, naprieč všetkými) a „Prehľad CP" (rovnaké dáta, len súhrnný pohľad na ceny, needitovateľný). Jozef ich zjednotil a presunul do dashboardu: nechce prekliky cez cudzie projekty, chce z projektu v `index.html` priamym tlačidlom vojsť rovno do jeho dopytov, rozdelených po fázach. `ponuky.html` taby „Dopyty"/„Prehľad CP" **zatiaľ ostávajú v kóde** (neodstránené), ale nový tok ide cez `index.html`.

Tlačidlo **„📨 Dopyty"** pri projekte (vedľa „📋 Šablóna") → `openDopytyModal(cislo)` → `#dopytyModal`.

**Záložky fáz (`PONUKY_FAZY`)** — `['Studia','SZ','DSP/PS','RP']`, **bez Inžinieringu** (Jozef: "inžiniering nepatrí do projekcie" — dopyty na profesie sa riešia len počas projekčných fáz). Toto je **iné názvoslovie než `TASK_FAZA_TAGS`** (Caflou task-tagy: AŠ/SZ/DSP/PS/RP/INŽ, DSP a PS oddelene) — `PONUKY_FAZY` kopíruje `harmonogram.faza_kod`/historické `requests.phases` hodnoty (`SZ|DSP/PS|RP|UP|Studia|Inziniering`), lebo sa naň priamo napája (`podklady_datum` z harmonogramu, nižšie). `UP` (územný plán) zámerne vynechané zo záložiek.

**`projFazaKod(p)`** — mapuje aktuálnu fázu projektu na `PONUKY_FAZY` hodnotu. **Musí ísť cez `p.caflou_status`** (raw Caflou status kľúč, napr. `'4_RP'`), nie cez `p.podfaza` — `CAFLOU_STATUS_MAP` má `3_DSP`, `3_PS` aj `4_RP` namapované na **rovnaké** `podfaza:'Projekt stavby'`, takže `podfaza` samotné nevie rozlíšiť RP od DSP/PS. Mapovacia tabuľka `CAFLOU_STATUS_TO_PONUKY_FAZA` je duplicitná (ale odlišná hodnotami) k `CAFLOU_STATUS_TO_FAZA_TAG` — tá druhá drží DSP/PS oddelene pre účely task-tagov, táto ich zlučuje pre účely dopytov.

**Zoznam profesií (`PONUKY_PROFESSIONS`)** — pevný zoznam `DOPRAVA, ELI, PBS, PLYN, STATIKA, technologie, UK, VN, VZT, ZTI`, odvodený zo skutočných kategórií v Supabase `specialists.profession` (vynechané zámerne: `specialne profesie`, `STATIKA_A+`). V „+ Nové dopyty" formulári vždy aj pole na vlastný text (dopyt pre profesiu mimo pevného zoznamu).

**Termíny fázy — spoločný panel „Termín-podklady" + „Deadline" (prerobené 2026-10-02, história nižšie):** pri vytváraní dopytov sa dátumy **nepýtajú** v „+ Pridať dopyt" formulári — sú úplne nezávislé od pridávania profesií a spoločné pre **všetky** profesie danej fázy naraz. `renderDopytyModal()` zobrazuje hneď pod záložkami vždy viditeľný panel s dvoma `<input type="date">` poľami — „Termín-podklady" (`#dopyt-faza-podklady`) a „Deadline" (`#dopyt-faza-deadline`) — a tlačidlom „Uložiť pre všetky profesie" (`saveFazaTerminy(cislo, faza)`).
- **Predvyplnenie:** ak už niektorý dopyt danej fázy má `podklady_datum`/`hotovo_datum` vyplnené, použije sa táto (zdieľaná) hodnota; inak `podklady_datum` padá na harmonogram (`getHarmPodkladyDatum`) alebo dnešný dátum, `hotovo_datum` (="Deadline" pre profesistu) na **Termín-podklady plus 3 týždne** (21 dní). **Pôvodný vzorec (do 2026-10-02) bol `p.deadline` mínus 14 dní** — zavádzajúci, pretože `p.deadline` je termín celého projektu/fázy v Caflou a pri vzdialenom/neaktuálnom dátume vedel default Deadline vyjsť na nezmyselný dátum (Jozef nahlásil napr. marec 2026 na projekte, kde to nedávalo zmysel). Väzba na Termín-podklady (ktorý je už sám osebe rozumne predvyplnený z harmonogramu/dneška) je spoľahlivejšia.
- **Odhad Deadline sa ponúka LEN pri úplne novej fáze, nie keď fáza už dopyty má (2026-10-02, Jozef: „na niektoré fázy máme dohodnutú cenu, ale termín ešte nie je určený... v tomto prípade nechcem uvádzať žiadny termín, aby s tým neboli problémy"):** pôvodne sa odhad (Termín-podklady+21 dní) počítal vždy, keď žiadny dopyt danej fázy nemal `hotovo_datum` vyplnené — to platilo aj keď bol Deadline **vedome** ponechaný prázdny (cena sa dohodla, ale termín sa zámerne ešte nestanovuje). Pri každom ďalšom otvorení modálu sa tak do poľa znova podsunul odhadnutý dátum namiesto skutočného (prázdneho) stavu, a neopatrný klik na „Uložiť pre všetky profesie" by ho omylom natrvalo zapísal. Teraz: ak `fazaReqs.length` (fáza už aspoň jeden dopyt má), pole zobrazuje presne skutočný stav (`existingDeadline || ''`), bez dohadovania — odhad sa ponúkne výhradne pri úplne prvom otvorení panela pre fázu, ktorá ešte žiadny dopyt nemá.
- `saveFazaTerminy(cislo, faza)` — `sb.from('requests').update({podklady_datum, hotovo_datum}).in('id', ids)`, kde `ids` sú id-čká dopytov danej fázy vyfiltrované klientsky z už načítaného `_dopytyCtx.reqs` — jeden zápis naraz do **všetkých** `requests` riadkov danej fázy (existujúcich i budúcich — nové dopyty v tej istej fáze pri ďalšom vytvorení automaticky dedia tieto isté hodnoty, pozri `saveDopytyBatch` nižšie), premietne zmenu aj do lokálneho `_dopytyCtx.reqs` a prekreslí celý modal.
- **Gotcha — `.contains('phases', [faza])` hádzalo `invalid input syntax for type json` (opravené 2026-10-02):** pôvodná implementácia filtrovala server-side cez `.eq('project_cislo',cislo).contains('phases',[faza])`. `requests.phases` je `jsonb` stĺpec, ale supabase-js `.contains()` pri hodnote typu JS array vždy serializuje do Postgres array-literal syntaxu (`{SZ}`), nie do JSON (`["SZ"]`) — na `jsonb` stĺpci to Postgrest/Postgres odmietne presne touto hláškou. Rovnaký bug bol aj v `saveDopytyBatch`-ovom fire-and-forget zosúladení `podklady_datum` (`.then(null,()=>{})` ho ticho prehltával, preto sa neprejavil skôr — `saveFazaTerminy` ako prvé miesto chybu `await`uje a zobrazuje v toaste). Opravené na klientský filter + `.in('id', ids)` na oboch miestach — konzistentné s tým, ako appka filtruje `phases` všade inde (`Array.isArray(r.phases) ? ... : ...`, nikdy cez server-side `.contains()`).
- `saveDopytyBatch()` pri vytváraní nových dopytov **číta hodnoty priamo z tohto panela** (`#dopyt-faza-podklady`/`#dopyt-faza-deadline`), nemá vlastné dátumové pole — nové profesie tak hneď dostanú rovnaké termíny ako existujúce dopyty fázy.
- **`deadline` pole na `requests`** (pôvodný "Termín odovzdania fázy", editovaný v `ponuky.html`) sa touto zmenou nedotýka — "Termín-podklady"/"Deadline" v tomto paneli mapujú na `podklady_datum`/`hotovo_datum`, rovnaké stĺpce ako predtým, len spoločný zápis naraz namiesto per-dopyt/per-profesia.

**Jednosmerná synchronizácia Deadline → termín Caflou úlohy (2026-10-02, Jozef: „termín na úlohe nech je iba prepísaný deadline z dopytu, termíny nech sú navzájom linknuté"):** dovtedy appka pri vytvorení novej externej úlohy (`createExtCaflouTask`) nenastavovala na úlohe žiadny termín (`end_time`) vôbec — vznikla prázdna, a Deadline z Dopytov (`hotovo_datum`) sa na úlohu nikdy nepremietol, takže sa oba dátumy mohli ľahko rozísť. **Smer synchronizácie je výhradne dopyt → úloha** (potvrdené s Jozefom pri rozhodovaní o rozsahu) — editovanie termínu priamo na úlohe v jej edit forme Deadline dopytu späť nemení; dôvod: Deadline je spoločný pre všetky dopyty/úlohy danej fázy, spätný zápis z jednej konkrétnej úlohy by bol nejednoznačný pri viacerých profesiách v tej istej fáze.
- `saveFazaTerminy` po úspešnom zápise do Supabase zavolá `syncDeadlineToTasks(cislo, faza, deadline)` — zoberie `caflou_task_id` zo všetkých `_dopytyCtx.reqs` danej fázy, PATCHne `end_time` (`deadline + 'T17:00:00+02:00'`, alebo `null` pri vyčistení Deadline) na každú naviazanú Caflou úlohu, a ak je `caflouTasksCache[cislo]` už načítaná (otvorený panel úloh v tej istej session), aktualizuje aj lokálnu kópiu a zavolá `refreshUlohy` — termín sa tak na úlohe zmení hneď, nielen pri ďalšom načítaní.
- `createExtCaflouTask(p, name, fazaTag, endTime)` dostala nový parameter — nová úloha pri vytvorení dopytu (`saveDopytyBatch`) tak vzniká **hneď** s `end_time` nastaveným na aktuálny Deadline z panela (žiadna dodatočná PATCH hneď po vytvorení netreba).
- Overené headless testom: zmena Deadline na existujúcom dopyte so `caflou_task_id` → PATCH `end_time` na danú úlohu; následné vytvorenie novej úlohy pre ďalšiu profesiu v tej istej fáze → vzniká rovno s `end_time` zodpovedajúcim aktuálnemu Deadline.
- **Zoznam profesií skrytý default (2026-10-02, Jozef: „chcel by som tam vidieť iba dopyty ktoré máme vytvorené a nie furt celý zoznam možných profesií"):** sekcia „+ Pridať dopyt pre {fáza}" je zbalená (`_dopytyCtx.addOpen`, `toggleAddDopytForm()`) — checkboxy profesií + vlastný text + tlačidlo „Vytvoriť dopyty" sa renderujú **len keď je otvorená** (rovnaký vzor ako `dohodaForm` — obsah sa pri zabalení vôbec nevkladá do DOM, nie len skrýva cez `display:none`). Zoznam existujúcich dopytov fázy je vždy viditeľný hneď pod Termíny panelom, bez nutnosti rozkliknutia.
- **História tejto časti (pre budúcu orientáciu, ak sa niečo z predchádzajúceho správania ešte objaví v starom kóde/cache):** pôvodne (do 2026-10-01) sa `podklady_datum` zadával v batch formulári per-vytvorenie a `hotovo_datum` sa počítal ako `p.deadline - 10 dní`; nasledujúci deň pribudla (a ešte v ten istý deň bola znova zrušená) možnosť editovať `deadline`/`podklady_datum`/`hotovo_datum` **per jednotlivý dopyt** (`buildDopytDetailHtml` tri date inputy + `saveDopytDates(reqId)`) — Jozef to prehodnotil na jeden spoločný pár dátumov za celú fázu (toto je finálny stav), zároveň požiadal o skrytie profesijného zoznamu default.

**Gotcha — fáza-tag novej Caflou úlohy sa bral z aktuálnej fázy projektu, nie z fázy dopytu (opravené 2026-10-02):** `saveDopytyBatch` pri vytváraní Caflou úlohy k novému dopytu (`createExtCaflouTask`) počítal `fazaTag = CAFLOU_STATUS_TO_FAZA_TAG[p.caflou_status]` — teda **reálnu aktuálnu fázu projektu**, nie fázu záložky (`_dopytyCtx.faza`), na ktorej bol Jozef v modáli Dopyty práve otvorený. Prejavilo sa presne tak, ako to Jozef nahlásil: vytvoril dopyty na záložke STATIKA/RP, ale vzniknuté úlohy dostali fáza-tag podľa toho, v akej fáze bol projekt v Caflou v tej chvíli reálne (napr. ešte DSP/PS), nie podľa záložky, na ktorej dopyt zakladal. Opravené novou funkciou `dopytFazaToTaskTag(faza, p)`: pre `'Studia'/'SZ'/'RP'` je mapovanie na task-tag priamočiare (`PONUKY_FAZA_TO_TASK_TAG`); pre `'DSP/PS'` (jediný prípad, kde `PONUKY_FAZY` zlučuje dva samostatné task-tagy `DSP`/`PS`) sa aktuálny `p.caflou_status` použije **len na rozlíšenie** medzi `DSP` a `PS`, a to iba ak sa doň skutočne trefí (`3_DSP`/`3_PS`) — inak úloha vznikne bez fáza-tagu (Jozef si ho doplní ručne na úlohe, rovnaká known-ambiguity ako inde pri tejto dvojici, pozri vyššie "Fáza-tag na úlohách"). Overené headless testom: projekt reálne v `3_DSP`, dopyt vytvorený na záložke `RP` → vzniknutá Caflou úloha má tag `RP`, nie `DSP`.

**Správa ponúk priamo v modáli** — klik na profesiu rozbalí detail (`toggleDopytRow`/`buildDopytDetailHtml`), mirror logiky z `ponuky.html`:
- `selectDopytWinner`/`withdrawDopytQuote`/`cancelDopytWinner` — rovnaké statusové prechody ako `ponuky.html` (`selectWinner`/`withdrawQuote`/`cancelWinner`), vrátane zápisu do `task_specialists` a automatického Caflou výdavku (`createCaflouExpense`, kópia rovnomennej funkcie z `ponuky.html`) pri výbere víťaza, ak má profesista `caflou_company_id`
- **„+ Zadať ponuku ručne"** (`saveManualPonuka`) — priamo tu sa rieši prípad, že profesista nechce/nemá chodiť na portál a pošle cenu mailom: vyberieš ho zo `specialistsList` (tí čo už majú ponuku sú vynechaní), zadáš cenu, uloží sa rovno ako `submitted` (vytvorí `invitation` aj `quote` v jednom kroku — **bez** predchádzajúceho "pozvania", ktoré sa už dávno nepoužíva, pozri nižšie)
- **Dropdown striktne filtrovaný na profesiu dopytu (opravené 2026-10-02):** pôvodne zobrazoval **všetkých** profesistov, len so zhodou profesie zoradenou navrch (`.sort()` podľa `includes(r.profession)`) — Jozef: "keď vyberám profesistu na ZTI nemám vyfiltrovaných iba profesistov, ktorí robia ZTI". Opravené na skutočný `.filter()` (rovnaký vzor rozdelenia profession-stringu čiarkou ako `filterSpecDropdown` v task edit forme), žiadna "iné profesie" úniková skupina — ak profesista v dropdowne chýba, treba mu opraviť/doplniť profesiu v `ponuky.html`, nie obchádzať filter tu.
- **Gotcha — cena vždy len za aktuálnu fázu:** `q.prices` je `{fázaKód: suma}` mapa; keďže staršie dopyty môžu mať vo `phases`/`prices` viacero fáz naraz, všetky miesta v tomto modáli (zoznam ponúk, „+ Zadať ponuku ručne", stavový text v hlavičke) čítajú/zapisujú **len `prices[_dopytyCtx.faza]`** (aktuálne otvorená záložka) — nikdy nesčítavajú cez `Object.values(prices)`. Pôvodná implementácia to robila (súčet všetkých fáz) a zobrazovala tak nezmyselne rovnakú/nahustenú sumu bez ohľadu na to, ktorú fázu si pozeral.
- **✕ Vymazať dopyt** (`deleteDopyt`) — kaskádovo zmaže `quotes`+`invitations`+`requests`, ako `ponuky.html:deleteReq`
- **Poznámka k už dohodnutému (`selected`) dopytu (opravené 2026-10-02, Jozef: "k už dohodnutému dopytu neviem doplniť poznámku"):** `quotes.notes` sa dovtedy dalo vyplniť len pri vytvorení (`saveManualPonuka`'s `dp-note-{reqId}`) — po vybraní víťaza (`selectDopytWinner`, bežná cesta cez portál/ponuku) nemala appka žiadne miesto, kde by sa notes dalo neskôr doplniť/upraviť. `toggleEditDopytPrice`/`saveEditDopytPrice` (tlačidlo premenované z "Upraviť cenu" na "Upraviť") teraz popri cene edituje aj `quotes.notes` (`<textarea id="dp-editnote-{invId}">`, predvyplnená aktuálnou hodnotou). Existujúca poznámka sa navyše zobrazuje aj v bežnom (needitujúcom) riadku ponuky pod cenou/akciami, nielen v edit režime — predtým sa nikde nezobrazovala.

**„+ Priradiť dopyt k existujúcej úlohe" / Dohodnutá spolupráca (`toggleDohodaForm`/`buildDohodaFormHtml`/`saveDohodaSprac`) — retroaktívny zápis pre úlohy spred systému dopytov:** výber úlohy (externé Caflou úlohy projektu bez existujúceho `requests.caflou_task_id`) + profesista, zapíše sa rovno ako `selected` víťaz bez podávania ponuky. **Dropdown profesistu sa obmedzuje na už priradeného (2026-09-14):** `toggleDohodaForm` pri otvorení dotiahne `task_specialists` pre projekt priamo do `extSpecOverride` (nespolieha sa, že bol už predtým otvorený panel úloh projektu — inak by mapa mohla byť prázdna). Po výbere úlohy (`onchange` na `#dohoda-task`) `updateDohodaSpecSelect(taskId)` prepíše `#dohoda-spec`: ak má úloha záznam v `extSpecOverride[taskId]`, dropdown ukáže **len jeho** ("už priradený k úlohe") — dôvod (Jozef): keď úloha už má zaznamenaného profesistu, nedáva zmysel ponúkať na výber hocikoho iného. Ak úloha žiadneho zaznamenaného profesistu nemá, dropdown ostáva plný zoznam (nič na obmedzenie).

**Automatické dolinkovanie starších externých úloh bez dopytu (`autoLinkExtTasksToDopyty`, 2026-10-02, Jozef: „chcem aby každá ext úloha mala automaticky vytvorený dopyt a aby termíny a profesisti boli linknutí aj existujúca úloha"):** teraz keď je vytváranie nových externých úloh zúžené výhradne na „📨 Dopyty" (pozri vyššie), jediné externé úlohy bez dopytu môžu byť len **staršie** (vzniknuté pred touto zmenou, alebo priamo v Caflou). Riešenie je automatické, nie ďalšie manuálne tlačidlo navyše k „Dohodnutej spolupráci" — beží **fire-and-forget na konci `loadCaflouTasks`** (po vyrenderovaní zoznamu úloh, nič neblokuje), tichý no-op keď nie je čo robiť.
- Najprv jeden dotaz `sb.from('requests').select('caflou_task_id').eq('project_cislo',cislo).not('caflou_task_id','is',null)` — zistí, ktoré `ext && !finished` úlohy projektu **ešte nemajú** zodpovedajúci `requests` riadok (idempotentné — pri opakovanom otvorení projektu sa nič nezduplikuje).
- **Fáza** — `guessDopytFaza(t,p)`: primárne z **vlastného fáza-tagu úlohy** (`TASK_TAG_TO_PONUKY_FAZA`, reverzná mapa k `dopytFazaToTaskTag`), až keď úloha fáza-tag nemá (alebo má `INŽ`, ktorý v Dopytoch záložku nemá), padá na aktuálnu fázu projektu (`projFazaKod(p)`) — rovnaký fallback ako mal pôvodný (zrušený) `createDopytFromTask`.
- **Profesia** — uhádnutá z názvu úlohy rovnakou heuristikou ako mal zrušený `createDopytFromTask` (zhoda s niektorou profesiou zo `specialistsList`), fallback na samotný názov úlohy (nie prázdny string — aby dopyt nebol bez zmysluplného popisu, rovnaký vzor ako `saveDohodaSprac`).
- **Termín (`hotovo_datum`) — „linknutý" s existujúcim `t.end_time`, nie prepísaný generickým defaultom:** ak už má úloha svoj termín nastavený (typicky áno, bola založená dávno pred systémom dopytov), prevezme sa presne ten; až keď úloha termín nemá, počíta sa ako Termín-podklady + 3 týždne (rovnaký default ako v Termíny paneli). Od tohto momentu ďalej smer synchronizácie pokračuje štandardne (`syncDeadlineToTasks`, dopyt → úloha) — toto je len jednorazové **prvé prevzatie existujúcej hodnoty v opačnom smere**, nie trvalá výjimka.
- **Profesista** — ak má úloha záznam v `extSpecOverride` (teda `task_specialists`), dopyt vznikne **rovno ako `closed`/`selected` víťaz** (insert `invitations` status `selected` + prázdna `quotes.prices:{}`), rovnaký vzor ako `saveDohodaSprac` — nemá zmysel znova čakať na ponuku, keď je profesista na úlohe už reálne pridelený. Bez priradeného profesistu vznikne dopyt ako `active`, čaká na bežné spracovanie v modáli Dopyty.
- `folder_url` — rovnaký `getKoordinaciaFolderUrl(cislo)` ako `saveDopytyBatch`/`saveDohodaSprac`.
- Po dokončení toast „Automaticky vytvorených N dopytov pre staršie externé úlohy" (len ak N>0) — Jozef sa dozvie, že sa niečo stalo na pozadí, bez nutnosti otvoriť modál Dopyty a overovať.
- Overené headless testom (podvrhnuté `sb.from`): úloha s vlastným RP tagom (projekt reálne v SZ) → dopyt v `RP`; úloha s priradeným profesistom → `closed` + `selected` invitation + quote; úloha s existujúcim `end_time` → prevzaté ako `hotovo_datum`; úloha, ktorá už má `requests` riadok → preskočená, žiadna duplicita.

**Pozývanie profesistov cez systém je dávno zrušené** (Jozef) — pôvodný `openInviteModal`/`doInvite` flow v `ponuky.html` (checkbox výber kontaktov → vytvorí `invitations` bez ceny, čaká na profesistu) sa reálne nepoužíva a **nie je odnikiaľ vo UI zavesený** (mŕtvy kód, funkcie existujú ale nič ich nevolá). Aktuálny tok: Jozef vytvorí dopyt, profesista dostane **raz** svoj trvalý `portal.html?specialist=UUID` link (`specialists.portal_token`) a odvtedy chodí naň sám kedykoľvek, vidí všetky aktívne dopyty a sám podá ponuku (`submitSpecQuote` v `portal.html` si sama vytvorí `invitation`, ak neexistuje). Preto pri manuálne zakladanom dopyte (vyššie) neexistuje žiadny medzikrok "pozvať" — buď profesista príde sám cez portál, alebo mu cenu zapíšeš ty priamo.

**Výkon — cielený refresh namiesto plného re-renderu:** `renderDopytyModal()` (plné prekreslenie: záložky + zoznam + „+ Nové dopyty" formulár + fetch harmonogramu) sa volá len pri prepnutí záložky (`switchDopytyFaza`), batch vytvorení (`saveDopytyBatch`) a zmazaní (`deleteDopyt`) — teda pri akciách čo menia *zoznam* dopytov. Bežné akcie nad jednou ponukou (rozbalenie riadku, výber/stiahnutie/zrušenie víťaza, ručné zadanie ceny) idú cez `toggleDopytRow`/`refreshDopytRow`, ktoré upravia len `#dopyt-status-{id}`/`#dopyt-detail-{id}` daného riadku priamym DOM zásahom — pôvodná verzia volala plný re-render pri každej takejto akcii (vrátane zbytočného opätovného fetchu harmonogramu), čo bolo citeľne pomalé ("dosť to seká").

**SQL migrácie:** `supabase/project-contacts-setup.sql`, `supabase/project-folders-setup.sql` — obe treba spustiť ručne v Supabase SQL Editore pred použitím.

### Vyhľadávanie projektov

`searchQuery` — globálna premenná. Search input v `phase-bar`. Keď je neprázdny, `renderProjects()` zobrazí všetky zodpovedajúce projekty naprieč všetkými fázami s farebnými fáza badges. Plné project rows s detail divmi — projekt možno rozkliknúť priamo vo výsledkoch.

### Názov projektu v title karty prehliadača (2026-07-20)

Keď je otvorený jeden projekt na viacerých kartách naraz, karty sú nerozlíšiteľné (všetky "Prehľad"). `toggleProjDetail(cislo)` preto pri otvorení detailu nastaví `document.title = p.nazov`; pri zatvorení sa vráti na `DEFAULT_TITLE` (pôvodný `<title>`, zachytený raz pri načítaní skriptu) — alebo na názov iného projektu, ak ostal otvorený iný `.proj-detail.open`.

### Gotcha — prehliadač cachuje presmerovanie na `/exec`, appka po redeployi Apps Scriptu dostáva 404 (2026-09-30)

**Symptóm:** appka volá `fetch(cfg.url, {method:'POST',...})`, po redeployi novej verzie Apps Scriptu (aj s **rovnakou, overenou správnou URL**) občas dostane `Unexpected token '<', "<!DOCTYPE "...` alebo v DevTools Network vidno `GET https://script.googleusercontent.com/macros/echo?...&lib=... 404 (Not Found)`. Ctrl+Shift+R (tvrdý refresh stránky) to nespoľahlivo opravuje.

**Príčina:** Apps Script web app na POST `/exec` odpovie 302 presmerovaním na `script.googleusercontent.com/macros/echo?...&lib=<hash aktuálnej verzie>`. Prehliadač si toto presmerovanie **cachuje** — po nasadení novej verzie sa `lib` hash zmení, ale zafixovaný starý cieľ presmerovania (z cache) už nie je platný → 404. Tvrdý refresh stránky cache presmerovania nutne nevyprázdni (viaže sa na samotný fetch, nie na načítanie HTML stránky).

**Oprava:** všetkých 16 volaní `fetch(cfg.url, {...})` v `index.html` má teraz `cache: 'no-store'` — vynúti čerstvý request (aj presmerovanie) pri každom volaní Apps Scriptu, žiadne cachovanie. Pri pridávaní **nového** volania na `cfg.url` treba `cache: 'no-store'` pridať tiež, inak sa rovnaký bug môže vrátiť pri budúcom redeployi.

**Poučenie z diagnostiky (2026-09-30, dlhá session s Jozefom):** keď appka po redeployi hlási `<!DOCTYPE`/404 na Apps Script volanie, **neriešiť to len ako "zlá URL" alebo "kód má bug"** — over si najprv v DevTools → Network → Response, čo sa reálne vracia. `<!DOCTYPE`/404 na `macros/echo` = cache presmerovania (tento gotcha), nie chyba v `Code.gs`. Skutočný beh na strane Apps Scriptu (Executions log) môže pritom ukazovať "Dokončené" v pár sekundách — to je klamlivé, lebo Google server-side beh mohol prebehnúť fajn, len prehliadač jeho výsledok nikdy nedostal (cache smerovala inam). Cloud Logging (`Logger.log` výstup vo Executions) bol pre tento projekt navyše nespoľahlivý/oneskorený aj pri opakovanom refreshi — spoľahlivejšie je nechať appku vrátiť chybové hlásenia priamo vo svojej odpovedi (`{ok, novych, errors:[...]}`) a zobraziť ich v toaste, než sa spoliehať na Apps Script logy.

### Firemné logo na klientsky-viditeľných stránkach (2026-09-30)

`portal.html`, `ifc-viewer.html`, `vyjadrenia.html` mali v tmavej hornej lište (`.top`) len text „Tornyos Architects". Jozef poslal reálne logo (`logo-tornyos-wide.png` v repe — čierny nápis „TORNYOS / ARCHITECTS" na priehľadnom pozadí, 1157×336) — nahradilo textový `<span class="top-logo">` obrázkom `<img class="top-logo-img" src="logo-tornyos-wide.png">`.

**Logo je čierne, lišta tmavá → `filter:invert(1)` v CSS** (nie samostatný svetlý súbor) — jednoduchšie a nevyžaduje udržiavať dva varianty loga. Prvá skúšaná verzia (okrúhle logo so značkou tmavého pozadia) bola zamietnutá ("toto by bolo asi lepšie") v prospech širšieho vodorovného wordmarku, ktorý sa lepšie hodí do vodorovnej lišty. Overené screenshotom (headless render) pred nasadením — biely text čitateľný na tmavom pozadí.

`index.html` má **inú** hlavičku (`.logo`, svetlé pozadie, serifové písmo „Tornyos Architects") — tam sa nič nemenilo, Jozef sa pýtal len na tmavé lišty.

### Favicon karty prehliadača (2026-09-24)

`index.html` mal v `<head>` len `apple-touch-icon` (iOS, „PM"), bežná favicon chýbala, takže v Chrome karta splývala s pozadím. Pridaný `<link rel="icon" type="image/svg+xml">` s inline SVG data URI: tmavý zaoblený štvorec `#2c2825` + tučný monogram „TA" (`#f5f3ef`) vo firemnom písme **Geomanist Bold** (nainštalované v `C:\Windows\Fonts\Geomanist-*.otf`; SVG favicon nevie načítať vlastné písmo, preto sú písmená prevedené na krivky cez `opentype.js` — `getPath('TA')` → `toPathData`, `fill-rule='evenodd'` kvôli otvoru v „A"), overené renderom v 16/32/128 px. Pôvodná verzia bola Georgia serif. Ak sa má favicon inde alebo v inej farbe, treba krivky vygenerovať znova. Na stránke neexistuje obrázkové logo (`.logo` v hlavičke je len text „Tornyos Architects"), preto monogram. Rovnaký `<link rel="icon">` (identický riadok) je aj v `ponuky.html`, `portal.html`, `suhrn.html`, `harmonogram.html`, `ifc-viewer.html`, `geodet-revit.html` a `planovanie.html`, hneď pod `<title>` — pri **novej HTML stránke** ho treba skopírovať z `index.html`. `archiv/index.html` (stará kópia) ho nemá.

### Vytváranie projektového priečinka zo šablóny + kontrola priečinkov (🌳, „Priečinky", 2026-09-29)

**Kontext:** projekty dovtedy vznikali len v Caflou, priečinok na Drive si Jozef zakladal ručne — overené naživo cez Google Drive: nový projekt vznikol pár minút pred touto zmenou a jeho podpriečinky mali presne rovnaké `modifiedTime` ako zodpovedajúce podpriečinky šablóny `__strom_suborov` (id `1fkTbATRtHIj4zQHuIsuEHQ1GZkPAYviY`, priamy potomok `PROJECTS_DRIVE_ROOT_ID`) — teda ju niečím doslovne duplikoval. Appka teraz vie (a) vytvoriť rovnaký priečinok jedným klikom a (b) skontrolovať naprieč všetkými projektmi, či priečinok existuje a sedí mu číslo/názov s Caflou.

**Zistená štruktúra šablóny** (overené rekurzívnym prechodom cez Google Drive MCP — listy obsahujú len `.keep` 0 B placeholder súbory, tie sa nekopírujú; v `30_FAZY` je aj jeden cudzí `.lnk` shortcut, zjavne omylom, tiež ignorovaný):
```
00_RIADENIE/                (prázdny)
10_MODEL/  01_BIM/ 03_DOCS/ 04_VIZ/
20_KOORDINACIA/
  00_PODKLADY/  01_GEODEZIA/ 02_PRIESKUMY/ 03_SIETE/ 04_UZEMIE_A_PRAVO/ 05_OD_KLIENTA/ 06_FOTO/ 07_INSPIRACIA/
  ARCHITEKTURA/ ELEKTRO/ STATIKA/ TZB/   (TZB tu plochý — rozdelenie na UK/VZT/ZTI/PLYN robí až sledujPrilohy za behu)
30_FAZY/
  FS2A_STUDIA/
  FS3A_ZAMER_STAVBY/     01_PROJEKT/(R001/ R002/)  02_INZINIERING/(01_ZIADOST/ 02_VYJADRENIA/)
  FS3A_PROJEKT_STAVBY/   01_PROJEKT/(R001/ R002/)  02_INZINIERING/(01_ZIADOST/ 02_VYJADRENIA/)
  FS5A_VYBER_ZHOTOVITELA/  FS7A_ODOVZDANIE/
40_PREZENTACIA/              (prázdny)
90_ARCHIV/  02_EXPORT_PROJEKTU/
```

**Vytvorenie priečinka (🌳, `index.html`, na všetkých 3 miestach šablóny riadku vedľa 📁/🔗/🧊):**
- `createProjectFolderFromTemplate(cislo)` → Apps Script `createProjectFolder` (`{cislo, nazov}`) → `akcia_createProjectFolder` (`Code.gs`): cez zdieľaný `najdiProjektFolder` over, či priečinok s daným číslom už existuje (idempotentné — nikdy neduplikuje); ak nie, vytvorí `root.createFolder('20YY-NNN-Nazov')` a rekurzívne skopíruje **len adresárovú štruktúru** šablóny (`skopirujStromPriecinkov`, žiadne súbory).
- Pri úspechu appka upsertne `project_folders.folder_name` (rovnaký vzor ako `copyProjectFolderPath`), takže 📁 ikona hneď pozná názov bez ďalšieho klikania.
- Názov nového priečinka má vždy pomlčku po čísle (`20YY-NNN-Nazov`) — časť starších priečinkov má namiesto nej medzeru, appka pri zakladaní nových vždy použije pomlčku.

**Kontrola priečinkov („🗂 Priečinky" v hlavičke vedľa Financií → `openFolderAuditModal()`):**
- Živý scan pri každom otvorení (žiadna priebežná cache/badge, zámerne — rovnaký vzor ako iné "spusti na klik" akcie): `akcia_listProjectFolders` vypíše priame podpriečinky `1_PROJEKTY` (vynechá `__strom_suborov` a `_Fazy`), klientsky sa regexom `^(\d{4})-(\d{3})[\s_-]*(.*)$` rozparsuje na dashboard `cislo` + názov a porovná so `projects`.
- Tri kategórie: **chýba priečinok** (tlačidlo „Vytvoriť" priamo v riadku, volá tú istú `createProjectFolderFromTemplate`), **iný názov ako v Caflou** (`normFolderName` — lowercase, bez diakritiky/medzier/pomlčiek/podčiarkovníkov, kvôli rôznym historickým konvenciám oddeľovačov; len zobrazené, **žiadne automatické premenovanie** — konzistentné s opatrnosťou pri Drive mutáciách inde v appke, opravu necháva na Jozefa), **osirelé priečinky** (na Drive existujú, žiadny zodpovedajúci projekt v Caflou — len informatívny zoznam).
- Porovnáva sa naprieč **všetkými** fázami vrátane Archívu.

**Gotcha:** obe nové Apps Script akcie vyžadujú Jozefov ručný redeploy (Deploy → Manage → nová verzia) predtým, než začnú fungovať naostro — do vtedy 🌳 aj „Priečinky" hlásia chybu z `doPost` („Neznáma akcia"). Skutočné vytvorenie priečinka nebolo pri tejto zmene overené naostro (vyžaduje redeploy) — len headless testom s podvrhnutým `fetch`.

**Hromadné automatické overenie existencie (2026-09-29, Jozef: „aplikácia overí či existuje daný folder"):** pôvodne 🌳 aj 📁 vedeli, že priečinok existuje, len ak ho Jozef predtým sám vyhľadal klikom (`projectFolderNameMap` sa plnilo len zo Supabase cache alebo lenivo na klik) — pre väčšinu projektov teda 🌳 ukazovala „vytvoriť", aj keď priečinok v skutočnosti dávno existoval. `bulkCheckProjectFolders()` sa teraz volá **automaticky na konci `syncData()`** (fire-and-forget, ako `syncResponsibleContacts`) — jedno `listProjectFolders` volanie (rovnaká akcia ako pri Kontrole priečinkov) naraz zistí stav pre všetky projekty, doplní `projectFolderNameMap` a rovno prekreslí `#tmplf-{cislo}`/`#fpath-{cislo}` ikony pre projekty, ktoré sú práve v DOM — **nikdy nevolá `renderProjects()`/`renderAll()`** (to by kolabovalo otvorené detaily, zdokumentovaná gotcha vyššie), len cielený `outerHTML` na konkrétne ikony, rovnaký vzor ako `dropDoneTaskFromPlan`. Zdieľaný parser `parseProjectFolders(folders)` (regex `^(\d{4})-(\d{3})[\s_-]*(.*)$`) používa aj `openFolderAuditModal` aj tento bulk scan, aby sa logika nemusela dvakrát udržiavať. Novo zistené názvy sa hromadne upsertnú do `project_folders.folder_name` v jednom volaní (pole objektov, nie cyklus). Overené headless testom: otvorený detail projektu ostane otvorený, ikona sa prekreslí na „existuje" (modrá), Supabase dostane upsert.

**Výkon — vytváranie trvalo dlho, opravené na paralelné vytváranie po úrovniach (2026-09-29):** šablóna má 39 priečinkov vo vetvenej štruktúre, pôvodná verzia (`skopirujStromPriecinkov`) ich vytvárala jeden po druhom cez `DriveApp.createFolder()` — ~39 sekvenčných round-tripov, Jozef nahlásil že to trvá dlho. Nahradené `skopirujStromPriecinkovParalelne` — BFS po úrovniach cez priamy **Drive API v3** s `ScriptApp.getOAuthToken()` (rovnaký vzor ako existujúci PDF OCR upload): na každej úrovni sa najprv jedným `files.list` volaním (`q: "'id1' in parents or 'id2' in parents ..."`) zistia deti všetkých uzlov danej úrovne naraz, potom sa všetky vytvoria **naraz paralelne cez `UrlFetchApp.fetchAll`** (Drive API, na rozdiel od Caflou, súbežnosť toleruje bez problému — rovnaký princíp ako paralelné `GET /tasks/{id}` v `index.html`). Namiesto 39 sekvenčných volaní tak stačí ~5 úrovní × 2 volania = ~10. Logika (BFS, priradenie dieťaťa k správnemu cieľovému rodičovi cez `parents` pole) overená v Node simulácii nad presnou zistenou štruktúrou šablóny (39/39 priečinkov, správne cesty) — **skutočný beh na Drive nebol pri tejto zmene otestovaný** (vyžaduje Jozefov redeploy). `warnings` v odpovedi (zoznam podpriečinkov, ktoré sa nepodarilo vytvoriť) sa zobrazia v toaste ako chyba, ak nejaké vzniknú — zvyšok stromu sa napriek tomu vytvorí (jedna zlyhaná vetva neblokuje ostatné).

**Ikona sa pri existujúcom priečinku vôbec nezobrazuje (2026-09-29, Jozef: „ak priečinok už existuje, nedávaj mi možnosť znova ho vytvoriť").** Pôvodne `templateFolderIconHtml` len prefarbila 🌳 na modro s tooltipom „už existuje", tlačidlo ale ostávalo klikateľné (create akcia je síce idempotentná, žiadna duplicita by nevznikla, ale Jozef nechcel vidieť akciu, ktorá už nedáva zmysel). Teraz keď `projectFolderNameMap[cislo]` niečo obsahuje, funkcia vráti prázdny `<span id="tmplf-{cislo}">` namiesto tlačidla — element ostáva v DOM (s rovnakým `id`) len prázdny, aby `document.querySelectorAll('#tmplf-{cislo}')` v `bulkCheckProjectFolders`/`createProjectFolderFromTemplate` mal vždy čo nahradiť pri ďalšom prekreslení.

### Odkaz na projektový priečinok (📁, 2026-07-20, prerobené 2026-09-14)

**Pôvodné riešenie (`search-ms:` URI otvárajúce Windows Search) bolo nefunkčné a je odstránené.** Dôvod (potvrdené 2026-08-31 Jozefom — "otvorí Explorer ale nič nenájde", diagnostikované 2026-09-14): `H:\Spoločné disky\...` je Google Drive for Desktop mount v "Stream" režime — virtuálny súborový systém bez lokálneho change journalu, ktorý Windows Search **principiálne** nevie indexovať. Overené priamo: PowerShell dopyt cez `Search.CollatorDSO` (ADODB) na daný path vrátil 0 výsledkov; registry `HKLM:\SOFTWARE\Microsoft\Windows Search\CrawlScopeManager\Windows\SystemIndex\WorkingSetRules` nikdy neobsahoval H:; v Indexing Options (`control.exe /name Microsoft.IndexingOptions`) sa H: nedá pridať ako zdroj vôbec (len C: a D: sú ponúkané) — nie je to teda otázka konfigurácie, len permanentné obmedzenie Drive Stream disku.

**Zvažovaná alternatíva (Drive web link, rovnaký princíp ako 🔗 nižšie) bola zamietnutá** — Jozef potrebuje reálnu lokálnu cestu, aby vedel projekt otvoriť priamo v Autodesk desktopových aplikáciách (AutoCAD, Revit), čo webový Drive link neumožňuje.

**Finálne riešenie — kopírovanie presnej cesty priečinka do schránky:** klik na 📁 skopíruje `H:\Spoločné disky\1_PROJEKTY\{presný názov priečinka}` do schránky (`navigator.clipboard.writeText`) — Jozef si ju vloží do Prieskumníka/Autodesk aplikácie sám (Ctrl+V), obchádza tak nefunkčné vyhľadávanie úplne.

- `projectFolderNameMap` — `{cislo: presný_názov_priečinka}`, bulk-loadovaná v `syncData()` z `project_folders.folder_name` (tá istá cache tabuľka ako 🔗/🧊)
- `folderPathIconHtml(cislo)` / `copyProjectFolderPath(cislo)` — rovnaký vzor ako `koordIconHtml`/`findKoordFolder`: ak je meno v cache → modré 📁 tlačidlo, klik rovno kopíruje; inak sivé 📁, prvý klik zavolá Apps Script akciu `findProjectFolderName` (`akcia_findProjectFolderName`, `Code.gs`, vzor `akcia_findKoordinaciaFolder` — prefix-zhoda `20YY-NNN` na priamych potomkoch `1_PROJEKTY`), výsledok sa uloží do `project_folders.folder_name` a rovno skopíruje. SQL: `supabase/project-folder-name-setup.sql`
- `PROJECTS_LOCAL_ROOT = 'H:\\Spoločné disky\\1_PROJEKTY\\'` — konštanta v `index.html`

**Šablóna riadku projektu existuje na 3 miestach** (`projRowHtml`, výsledky vyhľadávania a Archív v `renderProjects()`) — akúkoľvek zmenu tlačidiel v riadku (📁...) treba spraviť na všetkých troch, inak zmizne len v niektorých pohľadoch (stalo sa pri prvom pridaní 📁 — chýbalo vo vyhľadávaní aj Archíve). **Pozor: `projRowHtml` je zdieľaná pre Štúdiu/Projekciu/Inžiniering aj Archív** (všetky 3 call sites v `renderProjects()` volajú tú istú funkciu) — reálne samostatná duplicitná šablóna existuje len vo výsledkoch vyhľadávania, takže zmenu treba spraviť na **2 miestach v kóde** (nie 3 samostatných šablón, len 3 call sites, z toho 2 zdieľajú kód).

**„Lopta" (kto má loptičku na projekte) a ✎ "Upraviť projekt" odstránené (2026-10-02, Jozef):** `pd-section` s dropdownom „Lopta" (`saveProjLopta`, hodnoty PM/Šéf/Klient) a tlačidlo ✎ pri každom projekte (`openEdit` → modal s číslom/názvom/projektantom/deadline, `saveProject`) boli odstránené z `projRowHtml` aj z duplicitnej šablóny vo vyhľadávaní. Dôvod: `saveProject` len mutoval lokálny `projects` array v pamäti (žiadny zápis do Caflou ani Supabase) — zmena sa stratila pri najbližšom `syncData()`, keďže appka reálne funguje len cez Caflou (Jozef: "aj možnosť upraviť projekt, kedže to funguje iba cez Caflou"). Odstránené: `#modal` HTML overlay, funkcie `openEdit`/`closeModal`/`saveProject`/`openAddModal` (posledná bola mimochodom už predtým mŕtva — nemala žiadne volanie), `saveProjLopta`, premenná `lopta` v `buildDetailHtml`, pole `lopta` v `parseCaflouProject` a demo datách (`loadDemo`). **Stav/aktivita select (Pripravovaný/Aktívny/Pozastavený, `saveProjStav`) v tej istej `pd-section` zostáva nedotknutý** — je to aktívne používaná a s Caflou zosynchronizovaná funkcia (`custom_column_produkt`, pozri "Aktivita (stavMap)" vyššie), nemá nič spoločné s "loptou". **Task-level "lopta" v internom Úlohy-trackeri (`u.lopta`, `openEditUloha`, ikony 🏠👔👤✏️📐🔧📋🏛️) ostáva nedotknutý** — Jozef sa pýtal výhradne na projekt, nie na tento samostatný starší mechanizmus.

### Evidencia vyjadrení/stanovísk od úradov a správcov sietí (📄, 2026-09-30)

**Cieľ (Jozef):** stanoviská/vyjadrenia od úradov a správcov sietí (zvyčajne sken/foto/PDF priamo od úradu) sledovať bez ručného status-workflow — appka má sama zistiť, od koho dokument je a hlavne dokedy treba reagovať (dátum platnosti vyjadrenia alebo termín na doloženie úprav PD), a zobraziť to v modáli pri projekte. Pôvodné rozhodnutie „žiadny stĺpec so stavom" bolo **neskôr (ešte ten istý deň) prekonané** — pozri „Stav a pripomienky + zdieľanie s klientom" nižšie, Jozef chcel súhlasné/zamietavé rozlíšenie kvôli klientskemu zdieľaniu.

**Zdrojový priečinok:** `20_KOORDINACIA/VYJADRENIA` v priečinku každého projektu (Jozef ho už ručne založil aspoň v jednom projekte). Appka ho pri prvom scane **sama založí, ak chýba** (`ziskajAlebaVytvorPodpriecinok`, get-or-create) — staršie projekty (~55) ho nemusia mať vopred, netreba ho zakladať ručne všade.

**Automatická detekcia — Apps Script trigger `sledujVyjadrenia`** (`Code.gs`, time-driven, **treba nastaviť ručne** rovnako ako `sledujMaily`/`sledujKomentare`/`sledujPrilohy`, odporúčaná perióda hodinovo):
- Prejde priame podpriečinky `PROJECTS_DRIVE_ROOT_ID` (vynechá `__strom_suborov`/`_Fazy`), pre každý odvodí dashboard `cislo` cez novú `folderNameNaCislo(name)` (reverzná funkcia k `cisloNaPrefix`, predtým v repe nikde neexistovala: `20YY-NNN...` → `YY-NNN`).
- Jadro `spracujProjektVyjadrenia(cislo, projFolder, budget)` — zdieľané aj s manuálnou akciou nižšie — cursor `spracovane_vyjadrenia` v `PropertiesService` (identický vzor ako `spracovane_prilohy` pri `sledujPrilohy`: ID list, capped na posledných 1000), pre každý nespracovaný súbor vo `VYJADRENIA`: `fileToText(fileId, mimeType)` (existujúci OCR helper z `extractMetadata` — funguje aj na fotky, keďže Drive konverzia na Google Doc OCR-uje čokoľvek, nielen PDF), potom `volajGemini` s promptom na JSON `{organ, cislo_vyjadrenia, kontakt, datum_dokumentu, termin_reakcie, zhrnutie}` (`cislo_vyjadrenia`/`kontakt` pridané 2026-09-30, deň po prvom nasadení, na Jozefovu žiadosť — spisová značka dokumentu a meno/kontakt osoby, ktorá ho vypracovala/podpísala; `termin_reakcie` pokrýva obe možnosti čo Jozef spomenul — platnosť vyjadrenia ALEBO termín na doloženie úprav PD, Gemini vyberie ktorý je v texte), zápis cez nový `zapisDoSupabaseVyjadrenie` (rovnaký REST insert vzor ako `zapisDoSupabaseDennik`, `?on_conflict=file_id&resolution=ignore-duplicates` kvôli `file_id unique` — chráni pred duplicitou pri race manuálny-scan/trigger).
- `budget.zostava` (trigger: 15 naprieč všetkými projektmi v behu, manuálny scan: 20 na jeden projekt) — strop na jeden beh kvôli Apps Script time limitu (OCR+Gemini na súbor trvá rádovo sekundy), rovnaký princíp ako `maxPages=15` pri `sledujKomentare`.
- Jedna zlyhaná extrakcia (try/catch okolo spracovania súboru) nezhodí zvyšok behu — chyba len `Logger.log`, súbor sa **aj tak** označí ako spracovaný (rovnaká tichá-zlyhania konvencia ako `sledujPrilohy`/`sledujMaily` — pri opakovanej chybe treba pozrieť Apps Script logy, appka ju nikde neukazuje).

**Manuálny scan (`akcia_scanVyjadreniaProjekt`, `{cislo}`)** — tlačidlo "🔄 Skontrolovať teraz" v modáli, nečaká sa na hodinový trigger (hlavne na overenie po redeployi).

**Supabase `project_vyjadrenia`** (SQL: `supabase/project-vyjadrenia-setup.sql`, treba spustiť ručne — súbor je idempotentný, `add column if not exists` funguje aj keď tabuľka existuje zo staršej verzie): `id, cislo, file_id (unique), file_name, file_url, organ, cislo_vyjadrenia, kontakt, datum_dokumentu, termin_reakcie, stav, pripomienky (jsonb), zhrnutie, created_at`.

**`index.html`:**
- `vyjadreniaMap` — `{cislo: [{termin_reakcie}]}`, bulk-loadovaná fire-and-forget v `syncData()` (`loadVyjadreniaMap()`, vedľa `bulkCheckProjectFolders`) — len na odznak, detail sa fetchuje lazy pri otvorení modálu. Po načítaní **nevolá `renderAll()`** — targeted `outerHTML` refresh existujúcich `#vyjad-{cislo}` elementov (rovnaká gotcha ako `bulkCheckProjectFolders`).
- `vyjadreniaIconHtml(cislo)` — odznak `📄N`, farba podľa najbližšieho `termin_reakcie` naprieč záznamami projektu (červená = uplynulo, oranžová = do 14 dní, inak neutrálna — rovnaká škála ako `dlCls`/`prow-days`). Vložené na **všetkých 3 miestach šablóny riadku** hneď za `templateFolderIconHtml`.
- Tlačidlo **"📄 Vyjadrenia"** v `buildDetailHtml` vedľa `📨 Dopyty` → `openVyjadreniaModal(cislo)` → `#vyjadreniaModal` (skeleton podľa `#dopytyModal`), zoznam: organ (+ číslo vyjadrenia vedľa neho), dátum dokumentu, farebný termín, kontakt (👤), zhrnutie, odkaz na súbor, ✕ mazanie (`deleteVyjadrenie` — splice-then-rerender-then-persist, rovnaký vzor ako `deleteFinancieEntry`/`deleteDopyt`).

**Gotcha na redeploy:** nová `doPost` akcia (`scanVyjadreniaProjekt`) aj nový trigger vyžadujú Jozefov ručný redeploy Apps Scriptu (Deploy → Manage → nová verzia) + ručné nastavenie time-driven triggeru pre `sledujVyjadrenia`.

**Overené naostro (2026-09-30) — dva reálne bugy nájdené a opravené pri prvom ostrom teste:**
1. **`cfg.url` v appke ukazoval na starú/neplatnú URL nasadenia** (nie kód tejto funkcie) — Jozef si medzičasom vytvoril nové nasadenie Apps Scriptu, ale pole „Gemini Apps Script URL" v ⚙ Nastaveniach appky ostalo na starej hodnote. Prejavilo sa ako `Unexpected token '<', "<!DOCTYPE "...` (Google vracia HTML chybovú stránku bez CORS hlavičky na neplatnú `/exec` URL namiesto JSON-u), diagnostikované cez DevTools → Network → konkrétny `access-control-allow-origin` CORS error v konzole, ktorý ukázal presnú (nesprávnu) volanú URL na porovnanie s aktuálnou z Apps Script „Manage deployments". **Poučenie:** keď appka hlási `<!DOCTYPE` namiesto JSON pri Apps Script volaní a **iné** Apps Script akcie v appke fungujú normálne, najprv porovnať `cfg.url` s aktuálnou nasadenou URL — nie automaticky predpokladať bug v kóde.
2. **Skutočný kódový bug — „otrávený" cursor pri zlyhaní (1. vrstva):** `spracujProjektVyjadrenia` označovala súbor ako spracovaný (`spracovane.push(id)`) **pred** OCR+Gemini pokusom, nie po ňom — pri akomkoľvek zlyhaní sa súbor natrvalo vylúčil z ďalších pokusov bez toho, aby sa čokoľvek zapísalo. Opravené presunutím `spracovane.push(id)` dovnútra `try` bloku, hneď po úspešnom `zapisDoSupabaseVyjadrenie`.
3. **Skutočná príčina — `zapisDoSupabaseVyjadrenie` tichoľogovala chyby namiesto toho, aby ich hádzala (2. vrstva, skutočný koreň problému):** aj po oprave #2 appka naďalej hlásila „Žiadne nové súbory" aj s vyčisteným kurzorom. Priamy test (`curl POST` na Supabase s presne rovnakým payloadom ako Apps Script) potvrdil, že **samotný zápis funguje** (201 Created) — problém bol, že `zapisDoSupabaseVyjadrenie` pri neúspešnom HTTP kóde (≥300) len zalogovala chybu a **vrátila sa normálne, bez `throw`** — volajúci kód to preto vyhodnotil ako úspech (`novych++`, súbor označený za spracovaný), aj keď sa do Supabase nič neuložilo. Opravené pridaním `throw new Error(...)` pri zlyhaní — teraz sa chyba správne dostane do `errors[]` poľa v odpovedi.
4. **Debug diagnostika ako posledná záchrana:** keď ani po opravách #2 a #3 stále nebolo jasné, prečo appka nič nenachádza, dočasne pridané pole `debug` do odpovede (`projFolderId`, `koordFolderId`, `vyjFolderId`, `cursorSize`, `cursorIds`, `filesSeen`) — priamo ukázalo, že `filesSeen` aj `cursorIds` obsahujú presne tie isté 4 súbory (t.j. Drive/priečinky boli vždy nájdené správne, len sa opakovane „otrávil" kurzor cez staré neúspešné pokusy, ktoré napriek zlyhaniu v prehliadači dobehli na serveri úspešne — pozri bod 5).
5. **Nespoľahlivé doručenie HTTP odpovede pri dlhšie bežiacich Apps Script volániach:** aj po opravách #2-#3 appka opakovane hlásila `Failed to fetch`/`<!DOCTYPE` — ale **len** pri samotnom skenovaní (OCR+Gemini pre viac súborov, môže trvať 1-4 minúty), nikdy pri rýchlych akciách (napr. nový „🗑 Reset" prešiel vždy okamžite). Apps Script Executions log pritom ukazoval, že beh na serveri **dokončí prácu správne** (potvrdené priamymi Supabase/Drive kontrolami po „zlyhanom" pokuse — dáta tam boli). Záver: `/exec → macros/echo` presmerovací mechanizmus Apps Scriptu je nespoľahlivý špecificky pri dlhších behoch (pravdepodobne časovač na strane Google medzi infraštruktúrnymi vrstvami kratší než skutočná doba behu skriptu) — `cache:'no-store'` na `fetch()` (viď gotcha vyššie) ani 3× klientský retry s pauzou toto nevyriešili. **Finálne riešenie:** appka sa na HTTP odpoveď z dlhého scanu **vôbec nespolieha** — `scanVyjadreniaTeraz()` spustí `fetch()` fire-and-forget (výsledok len zaloguje pre prípad chyby, `.catch()` ticho ignorovaný — očakávané zlyhanie doručenia), a namiesto čakania na odpoveď si výsledky **periodicky dotiahne priamo zo Supabase** (`oneskorenia = [8000,15000,20000,25000,30000,30000]` ms, ~8s až ~130s od kliknutia, `refresh()` po každom kroku), kam Apps Script zapisuje priebežne súbor po súbore. **Poučenie pre budúce dlho bežiace Apps Script akcie v tejto appke:** ak akcia trvá viac než pár sekúnd (OCR, viacnásobné Gemini volania), nespoliehať sa na to, že `fetch()` odpoveď dorazí — navrhnúť rovno ako fire-and-forget + polling cieľového úložiska (Supabase), nie ako synchrónne request/response.
6. **Tlačidlo „🗑 Reset"** (`resetVyjadreniaCursor` v `index.html` → nová akcia `akcia_resetVyjadreniaCursor` v `Code.gs`) — pridané, lebo ručné mazanie `spracovane_vyjadrenia` cez Apps Script Project Settings → Script Properties sa v praxi opakovane ukázalo nespoľahlivé/mätúce (JSON.stringify hodnota v malom textovom poli, ľahko sa nevidí že sa zmena neuložila). Tlačidlo priamo zavolá `PropertiesService.getScriptProperties().deleteProperty(...)` — trvalo zostáva v appke ako rýchla záchranná možnosť, nielen na túto diagnostiku.

**Kvalita Gemini extrakcie overená naostro (2026-09-30) na 4 reálnych naskenovaných dokumentoch** (StVPS, 2× Okresný úrad životné prostredie, OR HaZZ) — organ, spisová značka, kontaktná osoba (meno + telefón/email), dátumy aj `stav`/`pripomienky` (pozri nižšie) vyplnené správne a vecne.

**Oprava hranice „podmienečné" vs „neutrálne" (2026-10-01):** jednoduché mailové vyjadrenie od RÚVZ (projekt `25-027`, „žiada o doplnenie a spresnenie informácií v PD") dostalo `stav:"neutrálne"` — Jozef to opravil: **neutrálne patrí len vyjadreniam, ktoré nám čisto dávajú podklady/informácie bez toho, aby od nás niečo žiadali** (napr. vyjadrenie k existencii sietí, technické podmienky na pripojenie); žiadosť o doplnenie dokumentácie je `podmienečné` (na našej strane ešte zostáva krok, rovnako ako súhlas viazaný na splnenie podmienok). Prompt v `spracujProjektVyjadrenia` (`Code.gs`) upravený, aby túto hranicu presnejšie formuloval. **Existujúci chybne klasifikovaný záznam opravený priamo v Supabase** (`id 9f67238f-99b6-4e39-82f6-941eccdf80c0`, jednorazový `curl PATCH` — nie cez appku, keďže appka nemá UI na ručnú zmenu `stav`) — **vyžaduje Jozefov redeploy**, aby sa nová formulácia promptu uplatnila na budúce vyjadrenia; staré nesprávne klasifikované záznamy (ak nejaké ešte sú) sa neopravia automaticky, len cez „🗑 Reset" + opätovné spracovanie (prehodnotí **všetky** vyjadrenia naprieč projektmi, nie len jeden) alebo ručný `curl PATCH` ako pri tomto.

### Stav a pripomienky + zdieľanie s klientom (📄, rozšírené 2026-09-30, ešte ten istý deň ako prvé nasadenie)

**Požiadavka (Jozef):** vedieť zdieľať tento zoznam s klientom, a mať pri každom zázname aj to, či je stanovisko súhlasné/zamietavé (Gemini nech to sám vyhodnotí), s tým že prípadné pripomienky nech sú v bodoch, ale schované za rozkliknutím, aby zbalený pohľad nebol preplnený.

**Nové Gemini polia** (`spracujProjektVyjadrenia` prompt, `Code.gs`):
- `stav` — presne jedna z hodnôt `"súhlasné"` (bezpodmienečný súhlas) / `"podmienečné"` (súhlas viazaný na splnenie podmienok) / `"zamietavé"` (nesúhlas) / `"neutrálne"` (len informatívne, bez jasného áno/nie). **Zámerne 4 hodnoty, nie len 3** — bežný prípad je stanovisko s pripomienkami, ktoré nie je ani čisté „súhlasné", ani „zamietavé".
- `pripomienky` — pole krátkych textových položiek (Gemini ich vecne preformuluje z textu dokumentu, nie doslovný odsek), prázdne pole `[]` ak dokument žiadne konkrétne podmienky neuvádza.

**Supabase:** `project_vyjadrenia` doplnená o `stav text`, `pripomienky jsonb default '[]'::jsonb` (`supabase/project-vyjadrenia-setup.sql`, idempotentné `alter table add column if not exists`, **treba spustiť ručne** ak tabuľka vznikla pred týmto rozšírením).

**`index.html` (interný modál):**
- `vyjadrenieStavBadge(stav)` — farebný odznak (zelená/oranžová/červená/sivá pre súhlasné/podmienečné/zamietavé/neutrálne), vedľa organu v hlavičke záznamu.
- Pripomienky zbalené default (`vyjadrenieOpenSet`, rovnaký vzor ako iné `Set`-based toggle stavy v appke), klik na „▸ Pripomienky (N)" rozbalí `<ul>` zoznam, `toggleVyjadrenieOpen(id)` prekreslí len modál (`renderVyjadreniaModal`), nie celú appku.

**Zdieľanie s klientom (`vyjadrenia.html`, nová samostatná stránka, root repa):**
- Tlačidlo **„🔗 Zdieľať s klientom"** v modáli (`shareVyjadreniaLink(cislo)`) skopíruje `vyjadrenia.html?cislo=...&nazov=...` do schránky — rovnaký vzor ako `shareIfcLink`/`ifc-viewer.html` (`base = location.origin + location.pathname.replace(/[^/]*$/, '')`).
- Stránka je **bez loginu** (rovnaký princíp ako `ifc-viewer.html`/`portal.html`), so Supabase klientom na priamy read-only `select` z `project_vyjadrenia` podľa `cislo` z URL (RLS je otvorená, rovnaké anon kľúče ako všade inde v repe).
- **Zámerne needituje/nemaže nič** (žiadne ✕, žiadny Reset/Skontrolovať).
- **Odkaz na oficiálny dokument (2026-09-30, doplnené hneď po prvom nasadení na Jozefovu spätnú väzbu — pôvodne zámerne vynechaný, lebo priečinok VYJADRENIA nie je verejne zdieľaný):** `spracujProjektVyjadrenia` teraz pri spracovaní každého súboru zavolá `file.setSharing(DriveApp.Access.ANYONE_WITH_LINK, DriveApp.Permission.VIEW)` — rovnaký princíp ako `akcia_findIfcFile` pri 🧊 IFC náhľade — takže `file_url` uložené v `project_vyjadrenia` je od tej chvíle funkčné aj pre niekoho bez prístupu do firemného Drive. Odkaz „📎 Otvoriť oficiálny dokument" sa zobrazuje aj v `vyjadrenia.html`. **Staré, už spracované súbory nemajú zdieľanie nastavené retroaktívne** — dostanú ho až pri ďalšom „🗑 Reset" + opätovnom spracovaní.
- Vlastné minimalistické CSS (rovnaká farebná paleta/DM Sans ako `ifc-viewer.html`/`portal.html`), badge farby a zbaľovanie pripomienok duplikujú logiku z `index.html` (samostatný, jednoduchší súbor bez zdieľaného JS — konzistentné s tým, ako `ifc-viewer.html`/`portal.html` tiež nezdieľajú kód s `index.html`).
- Overené headless testom s podvrhnutými dátami (bez reálneho Supabase volania): badge farba, zbalenie/rozbalenie pripomienok, žiadne JS chyby.

**Rozšírenie (2026-09-30, ešte ten istý deň) — email v kontakte, odkaz na jedno konkrétne vyjadrenie, odškrtávanie a komentovanie pripomienok:**
- **`kontakt_email`** — samostatné pole (oddelené od textového `kontakt`, ktorý ostáva meno+telefón), Gemini prompt upravený aby ho extrahoval explicitne. Zobrazuje sa ako klikateľný `mailto:` odkaz vedľa mena/telefónu, v `index.html` aj `vyjadrenia.html`. Supabase stĺpec `kontakt_email text` (`project-vyjadrenia-setup.sql`, idempotentné, treba spustiť ručne).
- **Odkaz na jedno konkrétne vyjadrenie** (Jozef: zdieľať pre úradníka, ktorý to vybavuje) — „🔗 Zdieľať toto vyjadrenie" pri každom zázname v `index.html` (`shareVyjadrenieItem(cislo, id)`) skopíruje `vyjadrenia.html?cislo=...&nazov=...&id=RECORD_ID`. `vyjadrenia.html` pri prítomnosti `id` parametra načíta (`eq('id', singleId)`) a zobrazí **len ten jeden záznam**, s pripomienkami **vždy rozbalenými** (žiadne „▸ Pripomienky (N)" na rozkliknutie — Jozef: „nech sa nerozklikáva, nech je všetko hneď vidno") — na rozdiel od zoznamového pohľadu (`?cislo=...` bez `id`), kde pripomienky ostávajú zbalené default kvôli prehľadnosti pri viacerých záznamoch naraz.
- **Odškrtávanie a komentovanie jednotlivých pripomienok (len `index.html`, interné — zámerne needitovateľné vo verejnom `vyjadrenia.html`, ktorá zostáva čisto na čítanie):** `pripomienky` teraz Apps Script ukladá ako pole **objektov** `{text, done, komentar}` namiesto holých reťazcov (Gemini stále vracia len pole textov — `spracujProjektVyjadrenia` ich obalí na objekty tesne pred zápisom, `done`/`komentar` sú čisto UI stav, Gemini o nich nevie). Checkbox pri každej položke (`togglePripomienka(id, idx)`, prečiarknutý text keď `done`) a „+ komentár"/„upraviť komentár" (`komentarPripomienka(id, idx)`, `prompt()` dialóg) — obe funkcie upravia lokálny `_vyjadreniaCtx.rows`, hneď prekreslia modál, a zápis do Supabase (`update({pripomienky}).eq('id', recordId)`) bežia až potom, fire-and-forget (optimistic update, rovnaký vzor ako `deleteFinancieEntry`).
- **Spätná kompatibilita so starým formátom:** záznamy spracované pred touto zmenou majú `pripomienky` ako pole holých reťazcov — `normPripomienka(p)` (duplikovaná v `index.html` aj `vyjadrenia.html`, keďže si nezdieľajú JS) normalizuje `string → {text:p, done:false, komentar:''}` za behu pri renderovaní; pri prvej interakcii (odškrtnutie/komentár) sa **celé pole** danej vyjadrenia prepíše na nový objektový formát v Supabase (nie len dotknutá položka).
- Overené headless testami (podvrhnuté `sb.from`, žiadny reálny zápis): checkbox render aj toggle, `prompt()`-based komentár aj jeho uloženie, spätná kompatibilita (string položka sa vykreslí bez pádu), `mailto:` odkaz, „🔗 Zdieľať toto vyjadrenie" prítomný v HTML. `vyjadrenia.html?id=...` samostatne otestované (žiadny toggle v HTML, obe pripomienky rovno viditeľné, `mailto:` aj checked-mark `☑` prítomné).

**Komentár per pripomienka zrušený (2026-10-01, Jozef: „tie komenty ku každej pripomienke netreba, stačia komenty ku celému vyjadreniu"):**
- `pripomienkaRowHtml` stratila `komentarPripomienka(id,idx)`/„+ komentár" UI — pripomienka nesie len checkbox (`done`) + text (+ od tej istej session aj `typ` odznak, pozri nižšie). Funkcia `komentarPripomienka` je odstránená.
- Staré dáta v `pripomienky[].komentar` (string per pripomienka, zo staršej verzie) ostávajú v Supabase nedotknuté, appka ich už nikde nečíta/nezobrazuje.

**Poznámky k vyjadreniu — zoznam, nie jedno pole (2026-10-01, ešte v ten istý deň ako zrušenie komentára per pripomienka):** prvý pokus (jedno prepisovateľné pole `project_vyjadrenia.poznamka`, cez `prompt()`) Jozef hneď nahradil požiadavkou „štýlom ako máme pri projektoch" — teda rovnaký vzor ako `task_notes` (poznámky k externým Caflou úlohám): zoznam dátovaných záznamov, nie jedno prepisované pole. **Pôvodný stĺpec `poznamka` bol v tej istej session zrušený** (nikdy nebol reálne nasadený cez SQL migráciu), nahradený:
- Nová tabuľka `vyjadrenie_poznamky (id uuid, vyjadrenie_id uuid references project_vyjadrenia(id) on delete cascade, text text, created_at timestamptz)` — `supabase/vyjadrenie-poznamky-setup.sql`, treba spustiť ručne.
- `vyjadrenieNotesCache = {}` (`{vyjadrenie_id: [{id,datum,text,created_at}]}`), bulk-loadovaná v `openVyjadreniaModal` (jeden `in('vyjadrenie_id', ids)` dotaz pre všetky záznamy projektu naraz, rovnaký vzor ako `task_notes` bulk-load v `loadCaflouTasks`) — čistí sa pri `syncData()`.
- `buildVyjadrenieNotesHtml`/`toggleVyjadrenieNotes`/`addVyjadrenieNote` — kópia `buildTaskNotesHtml`/`toggleTaskNotes`/`addTaskNote` vzoru: posledná poznámka inline (skrátená, klik rozbalí), „📝 Poznámky (N)" prepína, vo vnútri zoznam + input + „Pridať" (žiadny `prompt()`).
- **Zdieľané aj s klientom (2026-10-01, rozšírené pár hodín po nasadení — Jozef: „chcel by som aby boli komentáre resp. poznámky vidno aj v zdieľanom linku"):** pôvodne boli zámerne len v `index.html`; `vyjadrenia.html` teraz pri `init()` tiež bulk-loadne `vyjadrenie_poznamky` (rovnaký `in('vyjadrenie_id', ids)` vzor) a zobrazí ich **read-only** — žiadny formulár na pridanie, len dátum+text. V zoznamovom pohľade (`?cislo=...`) zbalené za „▸ Poznámky (N)" (rovnaký `pr-toggle`/`openSet`-ekvivalent vzor ako pripomienky, vlastný `noteOpenSet`), v pohľade jedného záznamu (`?cislo=...&id=...`) vždy rozbalené (rovnaká logika ako pri pripomienkach — „nech sa nerozklikáva"). `index.html` zdieľa `formatTaskNote(n)` helper (dátum z `created_at`) s `task_notes` systémom, `vyjadrenia.html` má vlastný `fmtDate`/`poznamkyHtml` (nezdieľa JS s `index.html`, rovnako ako zvyšok stránky).
- Overené headless testom: bulk-load, zobrazenie poslednej poznámky inline, otvorenie zoznamu, pridanie novej (insert → lokálna cache → re-render), žiadne JS chyby.

**Pripomienky — rozlíšenie "týka sa PD" vs "týka sa realizácie" + odznak a triedenie podľa toho (2026-10-01, Jozef):**
- Gemini teraz pri extrakcii (`spracujProjektVyjadrenia` prompt, `Code.gs`) vracia `pripomienky` ako pole objektov `{text, typ}` (nie len holý text) — `typ` je `"projekt"` (pripomienka sa týka projektovej dokumentácie, treba ju zapracovať/zohľadniť **teraz**, pred ďalším krokom/stupňom) alebo `"realizacia"` (týka sa až fyzickej výstavby, dodrží sa pri realizácii, nevyžaduje zmenu PD teraz). `done` ostáva čisto UI stav, dopĺňa ho až `index.html`.
- `pripomienkaTypBadge(typ)` — malý odznak „PD" (modrý) / „Realizácia" (sivý) vedľa textu pripomienky, v `index.html` aj `vyjadrenia.html` (duplicitná implementácia, rovnako ako zvyšok pripomienka-UI).
- **`vyjadreniePdStatus(r)`** (`index.html`) / **`pdStatus(r)`** (`vyjadrenia.html`, rovnaká logika) — `null` ak vyjadrenie nemá žiadnu `typ:'projekt'` pripomienku, `'pending'` ak aspoň jedna nie je odfajknutá, `'done'` ak sú všetky odfajknuté. Žiadny samostatný stĺpec v Supabase — počíta sa vždy naživo z `pripomienky` poľa.
- **Výrazný odznak vpravo v hlavičke karty** (`pdStatusBadge`, `margin-left:auto` v riadku s organom/`stav` odznakom): `'pending'` → červené „⚠ Vyžaduje dopracovanie PD", `'done'` → zelené „✓ Pripomienky zapracované". Zobrazuje sa aj v `vyjadrenia.html` (čisto informatívne, bez možnosti niečo odškrtnúť — pripomienky tam ostávajú needitovateľné).
- **Automatické triedenie zoznamu** (`sortVyjadrenia`): `pending` (zoradené podľa **najbližšieho `termin_reakcie`**, chýbajúci termín na koniec skupiny) → `done` → ostatné (bez PD pripomienok, podľa `datum_dokumentu` zostupne ako predtým). Jeden zoznam, žiadne samostatné sekcie — odfajknutie poslednej PD pripomienky vyjadrenie okamžite preradí z červenej skupiny do zelenej.
  - `index.html`: volá sa po načítaní aj po každej akcii čo môže zmeniť poradie — `togglePripomienka`, `toggleVyjadreniePin`, `scanVyjadreniaTeraz` refresh.
  - **`vyjadrenia.html` (opravené 2026-10-01, Jozef: „v linku s vyjadreniami všetkými nesedí poradie ako v modáli"):** pôvodne triedila len `.order('datum_dokumentu', desc)` cez Supabase dopyt, bez pin/PD-stavu — teraz má vlastnú kópiu `sortVyjadrenia(list)` (identická logika, číta `pdStatus(r)` namiesto `vyjadreniePdStatus(r)`), aplikovanú na `rows` hneď po `init()` fetchi. **Obe kópie musia ostať zhodné** — pri zmene logiky triedenia upraviť obe miesta, rovnaký gotcha ako pri `computePlanStatus`/`layoutQueue`.

**Pripnutie vyjadrenia na vrch (📌, 2026-10-01, Jozef: „niektoré sa viac riešia a niektoré sú nepodstatné"):**
- Nový stĺpec `project_vyjadrenia.pripnute boolean default false` (`project-vyjadrenia-setup.sql`, treba spustiť ručne).
- 📌 ikona pri každom zázname (stĺpec vpravo spolu s ✕ mazaním) — `toggleVyjadreniePin(id)`, optimistic update + `sortVyjadrenia` + fire-and-forget `update`.
- **Pin je v `sortVyjadrenia` absolútna najvyššia priorita** — pripnuté záznamy sú vždy prvé (zoradené medzi sebou podľa `datum_dokumentu` zostupne), nad automatickou PD-pending/PD-done/ostatné skupinou vyššie. Jeden zoznam, žiadne dve sekcie — presne ako si Jozef vyžiadal.
- `vyjadrenia.html` (klientske zdieľanie) pripnutie nezobrazuje/nepoužíva — čisto interný organizačný nástroj.

Všetky tri rozšírenia (poznámky-zoznam, typ pripomienok + odznak/triedenie, pripnutie) overené spolu jedným headless testom: triedenie (pending podľa termínu → done → pin má prioritu nad všetkým), živé prekreslenie poradia po odfajknutí poslednej PD pripomienky, odznaky „PD"/„Realizácia" aj „Vyžaduje dopracovanie PD"/„Pripomienky zapracované" v HTML, pridanie poznámky cez insert+cache.

### Koncepčný zoznam dokumentácie (AI návrh, 📋, krok 1, 2026-09-30)

**Kontext/vízia (Jozef, 4 kroky):** pri každom stupni projektovej dokumentácie (Štúdia, Stavebný zámer, Projekt stavby...) Jozef dnes ručne (v hlave/na papieri) zostavuje koncepčný zoznam dokumentácie — rozdelený na stavebné objekty (SO) a prevádzkové súbory (PS) — na základe Zmluvy o dielo (ZoD) a rozhodnutí hlavného architekta. Celková vízia: (1) **AI navrhne** koncepčný zoznam zo ZoD + predošlého stupňa, (2) appka z neho vytvorí **kostru priečinkov** pre PDF export PD, (3) keď sa strom priečinkov v praxi upraví (pridá/premenuje/vymaže položka), AI to prečíta a **zosynchronizuje** oficiálny zoznam späť, (4) zoznam sa napokon použije ako **SSOT** vo viacerých výstupoch PD naraz (príloha „A – Zoznam dokumentácie" v `suhrn.html`, koordinačná situácia, titulná strana). **Táto session rieši výhradne krok 1** — AI vygeneruje návrh, projektant/architekt/Jozef ho v appke vidí a upraví (pridá/zmaže/premenuje/preradí). Kroky 2–4 (vytváranie priečinkov, spätná synchronizácia zo stromu, prepojenie na výstupy PD) sú **zámerne mimo rozsahu**, nič z nich nie je implementované.

**Zdroje pre AI návrh (overené naostro cez Drive, nie predpoklad):**
- **ZoD** — vždy v `00_RIADENIE/01_ZMLUVY/` v priečinku projektu (Jozef, po spresnení — pôvodne som sa pýtal príliš uzavretou otázkou, ktorá mu nedovolila normálne odpovedať). Overené, že tento podpriečinok v aktuálnej šablóne reálne existuje vedľa `02_EKONOMIKA`/`03_ZAPISY`/`04_KORESPONDENCIA`; na testovanom projekte bol zatiaľ prázdny okrem `.keep` — appka preto musí vedieť zrozumiteľne pokračovať aj bez ZoD (flag `zodChyba`), nie tvrdo zlyhať.
- **Dokumentácia z predošlého stupňa** — `30_FAZY/{predošlý stupeň}/`. „Z toho vyplýva, že každý stupeň má vlastný zoznam" (Jozef) — zoznam sa teda generuje a ukladá **per stupeň**, nie raz za celý projekt.

**`DOKUMENTACIA_FAZY`** — ďalšia nezávislá fáza-taxonómia (rovnaký zámerný vzor paralelných, nezlučovaných fáza-názvoslovní ako `PONUKY_FAZY`/`TASK_FAZA_TAGS`, pozri „Dopyty" vyššie), presné mená priečinkov pod `30_FAZY/`, overené naostro na `2026-026-Hotel-Belvue-BJ`, v tomto presnom poradí (poradie = aj poradie stupňov, index-1 = „predošlý stupeň"): `FS1A_ZADANIE, FS2A_STUDIA, FS3A_ZAMER_STAVBY, FS3A_PROJEKT_STAVBY, FS4A_REALIZACNY, FS5A_VYBER_ZHOTOVITELA, FS6A_REALIZACIA_AD, FS7A_ODOVZDANIE`. Definované duplicitne v `index.html` a `Code.gs` (nezdieľajú modul) — **musia ostať zhodné**, pri zmene upraviť oboje.

**Staršie projekty** (napr. `2025-027-REK-BD-BBela`, overené naostro) majú starú štruktúru (`1-STUDIA`, `2-DUR`...) bez `30_FAZY` — appka to zrozumiteľne nahlási cez `showToast` (`d.error`), nepadá. Žiadny fallback/migrácia pre ne — mimo rozsahu.

**Supabase `zoznam_dokumentacie`** (SQL: `supabase/zoznam-dokumentacie-setup.sql`, treba spustiť ručne): `id, cislo, faza, kategoria ('SO'|'PS'), kod, nazov, poradie, zdroj ('ai'|'rucne'), created_at`. Žiadny `unique` constraint — poradie a obsah rieši výhradne appka.

**Apps Script — `akcia_navrhniZoznamDokumentacie(req)`** (`{cislo, faza}`), **nič nezapisuje do Supabase** (to robí až `index.html` po zobrazení návrhu):
1. `najdiProjektFolder` → `30_FAZY` (**len nájsť, nevytvárať** — na rozdiel od `ziskajAlebaVytvorPodpriecinok` inde v appke; ak chýba, jasná chyba „starší projekt?").
2. ZoD v `00_RIADENIE/01_ZMLUVY` cez nový `najdiPrveSubor(folder)` (preskočí `.keep`, vráti prvý reálny súbor alebo `null`) → `fileToText` (existujúci OCR helper, zvláda `.docx` aj PDF/foto rovnako ako pri Vyjadreniach). Ak sa nenájde/zlyhá čítanie → `zodChyba:true`, **pokračuje ďalej** bez ZoD (nie hard-fail).
3. Predošlý stupeň (`DOKUMENTACIA_FAZY[idx-1]`, ak `idx>0`) → nový `vypisStromSuborov(folder, maxHlbka, maxPolozky, prefix, acc)` — rekurzívny plochý zoznam **len názvov** súborov (žiadny obsah, cap hĺbka 4 / 300 položiek kvôli veľkosti promptu). **Samostatný, jednoduchší helper než existujúci `buildFolderTree`** (ten je viazaný na `suhrn.html`-špecifický formát a je dokumentovaný ako v praxi nepoužívaný) — nová funkcia naň nezávisí.
4. Gemini prompt (SK) — kontext stupňa + ZoD text (ak je) + zoznam súborov predošlého stupňa (ak je), žiada JSON pole `{kategoria:'SO'|'PS', kod, nazov}`.
5. Vráti `{ok:true, items, zodChyba, predoslyStupenNajdeny}`.

Registrované v `doPost` ako `'navrhniZoznamDokumentacie'`.

**`index.html`:**
- `DOKUMENTACIA_FAZY`/`DOKUMENTACIA_FAZA_LABEL` — vlastná kópia (nie zdieľaná s `Code.gs`, iný runtime).
- Tlačidlo **„📋 Zoznam dokumentácie"** v `buildDetailHtml(p)` vedľa `📄 Vyjadrenia` → `openDokumentacieModal(cislo)` → `#dokumentacieModal` (skeleton podľa `#dopytyModal`).
- `_dokumentacieCtx = {cislo, faza, items}` — `<select>` s `DOKUMENTACIA_FAZY` prepína stupeň (`switchDokumentacieFaza`, znova načíta zo Supabase, **predvolená hodnota sa neodvodzuje** od dashboard `faza`/`podfaza` — iná taxonómia, necháva sa na užívateľovi).
- **„✦ Navrhnúť AI"** (`navrhnutZoznamAI`) — zavolá Apps Script, výsledné `items` **rovno bulk-insertne** do Supabase (`poradie` = index v poli, `zdroj:'ai'`) a prekreslí — jeden krok „navrhni a ulož", žiadne samostatné schvaľovanie (úprava/mazanie potom je bežná operácia). Pri `zodChyba` sa do toastu pridá upozornenie, že návrh je bez ZoD.
- Render zoskupený podľa `kategoria` („Stavebné objekty" / „Prevádzkové súbory"), riadok = `kod`+`nazov` inline inputy (`onchange` persist cez `editDokumentacieItem`), ▲▼ (`moveDokumentacieItem` — `poradie` swap medzi susedmi **v rámci tej istej kategórie**, vzor `moveTask` z `planovanie.html`), ✕ (`deleteDokumentacieItem`, splice-then-rerender-then-persist vzor), „+ Pridať položku" na konci každej kategórie (`addDokumentacieItem`, `zdroj:'rucne'`).
- **Žiadny odznak na riadku projektu v tejto session** (vedomé rozhodnutie — funkcia ešte nie je hotová/preverená naostro, netreba kvôli nej dotýkať „3 miesta šablóny riadku" gotchu predčasne).

**Gotcha na redeploy:** nová `doPost` akcia vyžaduje Jozefov ručný redeploy Apps Scriptu (Deploy → Manage → nová verzia) + spustenie `zoznam-dokumentacie-setup.sql` v Supabase predtým, než začne fungovať naostro.

**Neoverené v tejto session:** kvalita AI návrhu (SO/PS rozsah primeraný danému stupňu, správne parsovanie reálnej ZoD `.docx`) — nebol k dispozícii žiadny Apps Script beh zo session, overená len logika (nájdenie priečinkov, ukladanie/preradenie/mazanie, prepínanie fáz) headless Puppeteer testom s podvrhnutým `fetch`/`sb.from`. Po redeployi + SQL migrácii treba reálny test na projekte s vyplnenou ZoD v `01_ZMLUVY` a podľa výsledku doladiť Gemini prompt.

**PENDING (2026-09-30, ešte ten istý deň):** Jozef nahlásil „nefunguje to dobre" bez upresnenia — **presný symptóm ešte nebol zistený**, čaká na ďalšiu session s konkrétnym popisom (ktorý krok, aká chyba/toast, čo sa stalo namiesto očakávaného). Keďže v tejto session ešte neprebehol Jozefov redeploy Apps Scriptu ani SQL migrácia (pozri gotcha vyššie), prvé podozrenie je jedna z týchto dvoch vecí (rovnaká „Neznáma akcia"/schema-chýba chyba ako pri iných čerstvo pridaných funkciách v repe), nie nutne bug v novom kóde — over najprv toto, než hľadať ďalej.

Súvisiaca, zatiaľ neriešená požiadavka: Jozef sa pýtal aj na „zoznam priečinkov vo 30_FAZY" (či už diagnostický výpis reálneho stavu na Drive, alebo aby appka rovno vytvárala priečinky zo schváleného zoznamu — krok 2 z pôvodnej 4-krokovej vízie vyššie) — pri spresňujúcej otázke odpovedal „nechaj ma to zatiaľ tak", takže **zámer nebol upresnený ani implementovaný**, len zaznamenané ako otvorené na budúcu session.

### Nahratie vyjadrenia priamo investorom/projektantom cez zdieľaný link (📤, 2026-10-01)

**Cieľ (Jozef):** na `vyjadrenia.html` (klientsky zdieľaný link — URL sa nesmie meniť, posiela sa investorovi/projektantom) pridať tlačidlo, ktorým vie investor/projektant sám nahrať ďalšie vyjadrenie priamo do Drive priečinka projektu, bez toho aby musel posielať mail Jozefovi. Zároveň sa má nahraný súbor **hneď** spracovať (OCR+Gemini), nie len čakať na najbližší hodinový trigger.

**`akcia_uploadVyjadrenie`** (`Code.gs`, `{cislo, fileName, mimeType, fileBase64}`): nájde priečinok projektu → `20_KOORDINACIA/VYJADRENIA` (get-or-create cez existujúci `ziskajAlebaVytvorPodpriecinok`, rovnaký vzor ako `spracujProjektVyjadrenia`) → `Utilities.base64Decode` + `createFile` → **hneď zavolá `spracujProjektVyjadrenia(cislo, projFolder, {zostava:3})`** (zdieľaná funkcia, rovnaká ako pri „🔄 Skontrolovať teraz"/hodinovom triggeri) — cursor (`spracovane_vyjadrenia`) zabezpečí, že sa spracuje len tento nový súbor, nie znova staré. Registrované v `doPost` ako `'uploadVyjadrenie'`.

**`vyjadrenia.html`:**
- Nová karta „Nahrať nové vyjadrenie" hneď pod hlavičkou (mimo `#main`, ktoré sa pri každom `render()` celé prepíše — keby bola karta vnútri, zmizla by), viditeľná vždy keď je v URL `cislo` (list aj single-item pohľad).
- `<input type="file" accept=".pdf,.jpg,.jpeg,.png,.heic,.heif" capture="environment">` — `capture="environment"` na mobile otvorí rovno fotoaparát (investor môže odfotiť papierový dokument), na desktope sa ignoruje a funguje ako bežný file picker.
- `onUploadFile()` — limit **15 MB** (klientská kontrola pred odoslaním, zrozumiteľná chyba namiesto zlyhania na serveri), `fileToBase64` cez `FileReader.readAsDataURL`, POST na Apps Script.
- **Rovnaký fire-and-forget + polling vzor ako `scanVyjadreniaTeraz` v `index.html`** (zdieľaný gotcha — dlhší Apps Script beh cez `/exec` presmerovanie nespoľahlivo doručuje odpoveď, pozri sekciu vyššie „Gotcha — prehliadač cachuje presmerovanie na `/exec`"): `fetch()` sa nečaká, výsledok sa len zaloguje; namiesto toho sa po `[8000,15000,20000,20000]` ms postupne znova načíta `project_vyjadrenia`+`vyjadrenie_poznamky` (zdieľaná `loadData()`, refaktorovaná z pôvodného `init()` tak aby ju vedel zavolať aj upload flow) a prekreslí.
- `loadData()`/`init()` refaktor: `init()` teraz len volá `loadData()` + `render()`, obalené v `try/catch` (predtým bola chybová vetva duplikovaná priamo v `init()`).

**Gotcha — natvrdo zapísaná Apps Script URL (`VYJADRENIA_APPS_SCRIPT_URL`):** táto stránka nemá (a nesmie mať) prístup k appke ⚙ Nastaveniam (`cfg.url` je len v `localStorage` prehliadača, ktorý appku spravuje) — investor ho logicky nemá. URL je preto natvrdo v zdrojovom kóde, rovnaký vzor ako Google API kľúč v `ifc-viewer.html` — doplnená Jozefom (rovnaká hodnota ako „Gemini Apps Script URL" v `index.html` ⚙ Nastaveniach). Kým tam ostane placeholder `'PLACEHOLDER_SET_BY_JOZEF'` (nemalo by nastať po tejto zmene), tlačidlo zobrazí zrozumiteľnú chybu namiesto tichého zlyhania. Keďže URL sa pri bežnom redeployi (Manage deployments → New version) nemení, treba ju dopĺňať len raz/pri zmene nasadenia na "New deployment".

**Bezpečnostná poznámka (vedomé rozhodnutie, konzistentné so zvyškom appky):** kto pozná `cislo`, môže nahrať súbor do príslušného priečinka bez akéhokoľvek loginu — rovnaká „link = jediná brána" filozofia ako všade inde (otvorená RLS, anon key). Neoverené v tejto session naostro (vyžaduje doplnenie URL + Jozefov redeploy) — len headless testom s podvrhnutým `fetch`/`sb.from` (base64 enkódovanie, tvar POST tela, placeholder-guard, polling → nové vyjadrenie sa objaví v zozname, tlačidlo sa odblokuje).

### Odkaz na priečinok s podkladmi (🔗, 2026-08-31)

Pri každom projekte v zozname (na všetkých 3 miestach šablóny riadku, pozri vyššie) je vedľa 📁 ďalšia ikona — priamy link na Drive priečinok `20_KOORDINACIA` (spoločný priečinok pre podklady všetkých profesií, pozri "Realita overená naživo" v sekcii o štruktúre priečinka nižšie). Zámerne **nie** automatický scan naprieč všetkými projektmi (bolo by to príliš veľa Apps Script/Drive volaní naraz) — objavuje sa lenivo, projekt po projekte, na Jozefov klik.

- `koordinaciaFolderMap` — `{cislo: url}`, bulk-loadovaná v `syncData()` z existujúcej cache tabuľky `project_folders` (tá istá, čo používa batch vytváranie dopytov — pozri "Dopyty" vyššie)
- `koordIconHtml(cislo)` — ak je `cislo` v mape → modrý `🔗` odkaz priamo na Drive (`target="_blank"`); inak `🔍` tlačidlo. **Klik zároveň skopíruje link do schránky (2026-09-14)** — pôvodne len otváral priečinok v novej karte, Jozef potreboval link priamo poslať profesistovi (nie len si ho sám pozrieť), takže `onclick` teraz popri navigácii aj `navigator.clipboard.writeText(url)` + toast. Appka pri tomto linku nemení Drive zdieľanie (na rozdiel od IFC modelu nižšie) — funguje, lebo tento istý link (`requests.folder_url`) sa už profesistom bežne posiela cez `portal.html`, takže zdieľanie priečinka je na strane Drive už vyriešené.
- `findKoordFolder(cislo)` — klik na `🔍` zavolá existujúci `getKoordinaciaFolderUrl(cislo)` (Apps Script `findKoordinaciaFolder`, s rovnakým upsertom do `project_folders` ako pri Dopytoch), po úspechu/neúspechu prepíše len daný `#koord-{cislo}` element (`outerHTML`) — žiadny plný re-render
- **Farba/ikona zámerne odlišná od 📁** (modré orámovanie + 🔗, namiesto podobného 🗂️ z prvej verzie) — Jozef: pôvodné dve ikony boli vizuálne príliš podobné na to, aby vedel na prvý pohľad rozlíšiť, ktorá otvára čo

### IFC 3D viewer — shareable link (🧊, HOTOVO 2026-09-04)

**Cieľ (Jozef):** vedieť poslať odkaz na 3D náhľad IFC modelu (klientovi, kolegovi), bez toho aby príjemca potreboval prístup do firemného Google Drive alebo appky — otvorí link, uvidí model priamo v prehliadači. Zámerne nie hotový SaaS viewer (Aspose/GroupDocs/BIMdata) — dôvod: projektové dáta klientov by inak videla tretia strana na svojich serveroch. IFC súbor ostáva na Drive presne tam, kde už je — nič sa nekopíruje ani neuploaduje inam.

**Konvencia umiestnenia súboru (rozšírená 2026-10-21):** appka hľadá `.ifc` súbor **najprv priamo v `20_KOORDINACIA/`**, a až keď tam žiadny nie je, padá na pôvodné miesto `20_KOORDINACIA/ARCHITEKTURA/` (Jozef — súbor niekedy vznikne priamo v `20_KOORDINACIA`, nie vždy v podpriečinku). `najdiNajnovsiIfc(folder)` (zdieľaný helper, `Code.gs`) prejde priečinok (neREKURZÍVNE — nezanára sa do podpriečinkov) a vráti **naposledy upravený** (`getLastUpdated()`) `.ifc` súbor, nie prvý nájdený v poradí; `akcia_findIfcFile` ho zavolá raz na `20_KOORDINACIA` a len pri `null` výsledku znova na `ARCHITEKTURA`. Overené Node simuláciou (4 prípady: súbor priamo v koordinácii, fallback na architektúru, žiadny súbor nikde, výber najnovšieho z viacerých) — nie naostro na reálnom Drive.

**Link je viazaný na projekt (`cislo`), nie na konkrétny Drive súbor (opravené 2026-09-10):** pôvodná verzia embedovala priamo Drive `fileId` do linku (`ifc-viewer.html?fileId=...`) — keď Jozef IFC súbor v priečinku vymenil za nový (nové Drive ID), starý odkaz zostal ukazovať na starý/zmazaný súbor a nový sa musel poslať znova. Teraz link nesie len **`cislo`** (`ifc-viewer.html?cislo=26-026&nazov=...`) a `ifc-viewer.html` si aktuálny `fileId` naživo dotiahne zo Supabase (`project_folders.ifc_file_id`, `sb.from('project_folders').select('ifc_file_id').eq('cislo',cislo)`) pri každom otvorení — stránka preto teraz embeduje Supabase klienta (`SB_URL`/`SB_KEY`, rovnaké hodnoty ako `portal.html`), pôvodne bola úplne bez backendu. **Dôsledok pre Jozefa:** raz poslaný link zostáva platný navždy; po výmene IFC súboru stačí **raz kliknúť 🧊** v dashboarde (zaeviduje nový súbor + nastaví naň zdieľanie, prepíše `project_folders`) — link sa nemusí generovať ani posielať znova. **Staré (pred-opravové) linky s `?fileId=...` už nefungujú** — treba ich nahradiť novým klikom na 🧊.

**Tok:** klik na 🧊 pri projekte (`index.html`, `ifcIconHtml`/`shareIfcLink`, rovnaký vzor a rovnaké 3 miesta šablóny riadku ako 🔗) → **vždy** (nie len pri cache-miss — pôvodná verzia cache-hit prípad preskakovala, čo bola priama príčina "stále starý súbor" bugu) zavolá Apps Script akciu `findIfcFile` (`akcia_findIfcFile`, `Code.gs`, vzor `akcia_findKoordinaciaFolder`) → tá nájde najnovší súbor a **nastaví naň `DriveApp.setSharing(ANYONE_WITH_LINK, VIEW)`** (prvý prípad v appke, kde sa programovo mení zdieľanie Drive súboru), vráti `{fileId, name}`, uloží sa do `project_folders.ifc_file_id/ifc_file_name` (SQL: `supabase/ifc-viewer-setup.sql`) → appka poskladá stály link `ifc-viewer.html?cislo=...&nazov=...` a skopíruje ho do schránky (`navigator.clipboard.writeText`, vzor `genTeamLink`).

**`ifc-viewer.html`** — nová samostatná stránka (root repa, vedľa `portal.html`), **bez loginu** (na rozdiel od `ponuky.html`/`harmonogram.html`), ale **so Supabase** klientom na read-only lookup (pozri vyššie) — rovnaká CSS paleta/font (DM Sans) ako `portal.html`. Číta `cislo`+`nazov` z URL parametrov.

- **Knižnice bez bundlera:** `three`, `web-ifc`, `@thatopen/components`, `@thatopen/fragments`, `camera-controls` cez `<script type="importmap">` z jsDelivr `/+esm` CDN endpointov (presné vzájomne kompatibilné verzie **musia byť pinnuté** — zistené cez `npm view <pkg> peerDependencies`, nie odhadom: `three@0.185.1`, `web-ifc@0.0.77`, `@thatopen/fragments@3.4.7`, `@thatopen/components@3.4.8`, `camera-controls@3.1.2`). WASM (`web-ifc.wasm`) sa nedá servovať cez `+esm` — `ifcLoader.setup({autoSetWasm:false, wasm:{path:'https://unpkg.com/web-ifc@0.0.77/', absolute:true}})`.
- **Sťahovanie súboru:** `https://www.googleapis.com/drive/v3/files/{fileId}?alt=media&supportsAllDrives=true&key={API_KEY}` — **NIE** priamy `drive.google.com/uc?export=download` link (ten nemá CORS hlavičky pre `fetch()` z cudzej domény, navyše pri väčších súboroch zobrazí "nedá sa skenovať na vírusy" medzistránku namiesto bajtov). `supportsAllDrives=true` je **povinné** — projekty sú na firemnom Shared Drive, bez tohto parametra Drive API v3 vráti 404 aj pre verejne zdieľaný súbor. Overené naostro na reálnom 38MB IFC modeli (Hotel Bellevue) — CORS hlavička sa vracia korektne, žiadny "vírusový" medzikrok, celý súbor prišiel v ~3s.
- **Google API kľúč** (samostatný, nie ten istý čo Gemini) — vytvorený v tom istom GCP projekte ako Gemini kľúč, obmedzený na Drive API + HTTP referrer `https://architt-ctrl.github.io/*`. Embedovaný priamo v zdrojovom kóde `ifc-viewer.html` (verejný, ale nie tajný — to je bežný a správny vzor pre prehliadačové API kľúče, chránené len referrer/API obmedzením, nie utajením).
- **Rezy:** `components.get(OBC.Clipper)`, `clipper.create(world)` na dvojklik do modelu, `clipper.delete(world)` na Delete/Backspace, `clipper.deleteAll()` na tlačidlo.
- **Hrubá rezová čiara — SKÚŠANÉ A ZAMIETNUTÉ (2026-09-11):** Jozef chcel architektonický štandard: výraznú hrubú čiaru presne tam, kde rovina rezu reže konštrukciu (`Clipper` sám osebe je len holé WebGL orezanie, `material.clippingPlanes`, žiadny built-in cap/fill/outline). Implementované ručne — prienik roviny s každým trojuholníkom cez `THREE.Plane.intersectLine()` nad rovnakými per-položkovými dátami ako hranové čiary (`model.getItemsGeometry`), vykreslené cez `Line2`/`LineMaterial` (`three/examples/jsm/lines/`) pre skutočnú hrúbku v pixloch. Postupne opravené dva reálne bugy: (1) numerická nestabilita pri trojuholníkoch takmer rovnobežných s rovinou (1cm tolerancia predtým než sa počíta prienik), (2) rovina rezu je matematicky nekonečná — cez otvorený priestor (schodisko/atrium) sa premietali aj rezy vzdialenými podlažiami (obmedzenie na oblasť okolo `planeEntry.origin`). **Napriek oboch opravám Jozef zamietol** — v mieste hustej konštrukcie (veľa tenkých nosníkov/stĺpikov/prvkov, každý dostal vlastnú čiaru) bola čiara stále vizuálne neprehľadná, čo je architektonicky "správne" (reálne existujúce prvky), ale prakticky nepoužiteľné bez ďalšieho kroku (napr. vynechanie tenkých konštrukčných kategórií — BEAM/COLUMN/MEMBER — z výpočtu, alebo skutočné 2D hidden-line-removal). **Kód odstránený** (revert v `ifc-viewer.html`), `Clipper` ostáva len ako holý rez bez čiary. Ak sa k tomu bude chcieť Jozef vrátiť, toto je miesto na pokračovanie — dátový zdroj (`model.getItemsGeometry`) aj prienikový algoritmus fungovali správne, len chýba filtrovanie/zjednodušenie pre husté oblasti.
- **Hranové čiary, outline pre každý predmet/objem (2026-09-11, opravené 2026-09-11):** Jozef chcel outline na **úplne každom** predmete (nielen ostré rohy) — okná, zábradlia, rohy stien, panely strechy — s výnimkou plôch tak husto tesselovaných (zaoblenia/oblúky), že by outline nedával zmysel (tie sa preskočia).
  - **KRITICKÝ gotcha — raw mesh geometria nefunguje:** prvý pokus počítal `THREE.EdgesGeometry` priamo z `position`/`index` dát zlúčeného `THREE.Mesh` (per mesh v `model.object`, cez traverse). Vizuálne to vyzeralo OK v testovacom scenári, ale Jozef nahlásil naostro: "hrany tam sú ale neohraničujú objekt, len vytvárajú nejaký nezávislý rám, ktorý tam iba zavádza". **Príčina:** Fragments zlučuje množstvo IFC položiek do jedného `THREE.Mesh` (typicky ~90-115 meshov na model s ~2000+ IFC položkami) a skutočnú pozíciu/rotáciu/mierku každej položky aplikuje až v **custom vertex shaderi cez `material.onBeforeCompile`** (material je navonok bežný `MeshLambertMaterial`, `isShaderMaterial=false`, ale `onBeforeCompile` je nastavený; geometria má extra atribúty `id`+`color` použité v tom shaderi na per-instance transformáciu). Surové `position` dáta v mesh geometrii sú teda v **"šablónovom" priestore pred touto transformáciou** — `EdgesGeometry` z nich vypočíta topologicky správne, ale priestorovo nezmyselné hrany.
  - **Správne riešenie:** `await model.getItemsIdsWithGeometry()` → `await model.getItemsGeometry(ids)` — vráti pre každé `localId` pole kusov `{positions, indices, normals, transform, representationId}` (rovnaký zdroj dát, čo interne používa aj knižnicou postavený "hidden line drawing" nástroj — trieda s `addEdges`/`getGroupData`/`visibleEdges`/`hiddenEdges` v `@thatopen/components`, určená na generovanie 2D výkresov, príliš ťažká pre tento účel, ale potvrdzuje správny dátový zdroj). Pre každý kus: postaviť čistú `THREE.BufferGeometry` z `positions`/`indices`, spočítať `EdgesGeometry(g, 1)` (**1° prah** — nie 25°, aby sa zachytila každá zmena plochy, nielen ostré rohy), až **potom** `eg.applyMatrix4(piece.transform)` (transformácia sa aplikuje na hotovú EdgesGeometry, nie na vstupnú geometriu pred výpočtom hrán — poradie nezáleží topologicky, ale takto sa transform aplikuje len raz na menší výsledný dátový set), pridať ako `THREE.LineSegments` priamo do `model.object` (nie ako child konkrétneho mesh-u — položka nemá vlastný mesh).
  - **Density cap** (`EDGE_DENSITY_CAP = 4000` segmentov na kus): pri 1° prahu husto tesselované zaoblené plochy vyprodukujú tisíce mikroskopických hrán — ak `eg.attributes.position.count / 2` prekročí limit, kus sa preskočí celý (žiadny outline pre tú položku), namiesto zobrazenia vizuálneho chaosu.
  - **Z-fighting (blikanie/miznutie čiar podľa uhla kamery na reálnom GPU — headless test prostredie ho nezachytáva spoľahlivo):** čiary ležia presne na povrchu geometrie → `polygonOffset=true, polygonOffsetFactor=1, polygonOffsetUnits=1` na materiáloch všetkých meshov (traverse `model.object`, nastaviť pred pridaním hrán) posunie plochy v hĺbkovom bufferi mierne dozadu, aby čiary vždy vyhrali.
  - Farba/opacity: `#1a1614` (tmavšia než pôvodná `#2c2825`) @ 0.6 opacity (pôvodná 0.35 bola v praxi na reálnom displeji takmer nebadateľná, hoci v headless screenshotoch vyzerala dostatočne viditeľná — **headless/screenshotový test nie je spoľahlivý proxy pre reálnu viditeľnosť na GPU**, treba nechať reálne overiť).
- **Vrstvy (IFC kategórie):** `classifier.byCategory({models:[model]})` (**pozor** — parameter je `{models:[...]}`, nie holý model) len zaregistruje dopyt (`classifier.list.get('Categories')` dá zoznam názvov kategórií, napr. `IFCWALL`, `IFCROOF`, `IFCDOOR`...), samotné položky sa vyhodnotia až lenivo — treba zavolať `classifier.getGroupData('Categories', kategoria).get()` (async), výsledok (`{modelId: [itemIds]}`) sa až potom pošle do `hider.set(visible, resolvedMap)`. Priame čítanie `.map` na `getGroupData()` výsledku vracia vždy prázdny objekt — `.map` je len interný placeholder, reálne dáta sú za `.get()`.
- **Geometria dotečie asynchrónne** — `model.object.children.length` je hneď po `ifcLoader.load()` stále `0` (Fragments worker posiela mesh dáta postupne cez `postMessage`), treba počkať (pollovať kým sa počet detí ustáli) pred výpočtom bounding boxu a nastavením kamery (`world.camera.controls.setLookAt(...)` na roh bounding boxu — natívne `world.camera.fitToItems()` existuje tiež, ale bbox prístup bol prakticky overený a ostal).
- **Gotcha — API metódy sa medzi verziami knižnice líšia od dokumentácie**, dokumentáciu treba brať len ako orientačnú, reálne mená metód si overiť priamo na nainštalovanej verzii (`Object.getOwnPropertyNames(Object.getPrototypeOf(instance))`), prípadne priamo v minifikovanom source `+esm` bundle (`grep` na názov metódy). Príklady rozdielov oproti dokumentácii nájdeným pri implementácii: `Classifier.getGroupData()` nie je `async` a nevracia dáta priamo (vracia objekt s `.get()`), `Camera.fitToItems` (nie `.fit()`), `Hider.set(visible, map)` očakáva `map` ako `Object.entries()`-ovateľný objekt `{modelId: iterable}`.
- Testované mimo tejto appky — headless Chrome cez `puppeteer-core` (nainštalovaný ad-hoc, nie súčasť repa) ovládajúci lokálne nainštalovaný Chrome, keďže Chrome DevTools MCP nebol v danej session k dispozícii; skript s `page.on('console'/'pageerror'/'response')` + `page.screenshot()` na vizuálne overenie (skryté kategórie/rezy sa dajú overiť len vizuálne, nie len absenciou JS chýb).

**Apps Script — `akcia_findIfcFile`** (`Code.gs`, vzor `akcia_findKoordinaciaFolder`): nájde koreňový priečinok projektu (rovnaká prefix-zhoda `20YY-NNN`), v ňom `20_KOORDINACIA/ARCHITEKTURA`, najnovšie upravený `.ifc` súbor, nastaví zdieľanie, vráti `{fileId, name}`. Existujúci `drive` OAuth scope appky (`https://www.googleapis.com/auth/drive`) pokrýva aj `setSharing()`, netreba nový scope ani redeploy s novými permissions (redeploy je ale potrebný pri zmene samotného kódu akcie, ako pri opravách vyššie).

### Automatické ukladanie príloh od profesistov (`sledujPrilohy`, 2026-09-15)

**Cieľ (Jozef):** prílohy od profesistov (podklady, revízie) prichádzajúce mailom sa majú automaticky uložiť do správneho podpriečinka `20_KOORDINACIA` daného projektu, bez ručného preklikávania/sťahovania/ukladania.

**Zdroj dát na identifikáciu — žiadne nové zadávanie, appka si to sama ťahá zo Supabase `specialists`** (tá istá tabuľka čo `ponuky.html`/Dopyty): email odosielateľa → `profession` (môže byť viac naraz, čiarkou oddelené, napr. `"ELI, PLYN, ZTI"`).

**Trigger `sledujPrilohy`** (`Code.gs`, time-driven, treba nastaviť ručne rovnako ako `sledujMaily`/`sledujKomentare`) sleduje **Jozefovu vlastnú schránku** (účet, pod ktorým beží Apps Script):
1. **Profesia** — primárne podľa odosielateľa (`specialists.email → profession`). Ak má len jednu, hotovo. Ak viac naraz, hľadá sa zhoda skratky v predmete mailu (`najdiProfesiuVPredmete`, len medzi profesiami, ktoré má daný odosielateľ — nie celý globálny zoznam).
2. **Kód projektu** — VŽDY len z predmetu mailu (`najdiKodProjektuVPredmete`), akceptuje oba reálne používané formáty: `24-032` aj `2025-020` (4-číslicový rok), oba sa normalizujú na dashboard `YY-NNN` formát pre `najdiProjektFolder`.
3. Ak sa podarí určiť oboje → priečinok sa nájde/mapuje (`PROFESIA_FOLDER_MAP`), vo vnútri sa get-or-create podpriečinkom dátumu spracovania (`formatDatumPriecinka(new Date())`, `YYYY-MM-DD`, zámerne sortovateľný formát — pridané 2026-10-27, Jozef: prílohy od profesistov nech nejdú priamo do profesijného priečinka, ale do podpriečinka s dátumom, nech je hneď vidno čo a kedy prišlo) a tam sa uložia všetky prílohy mailu (`folder.createFile(attachment)`), vlákno sa označí Gmail štítkom `PM/Spracovane`. Dátum je dátum **spracovania triggerom**, nie dátum samotného mailu — pri viacerých mailoch pre tú istú profesiu v ten istý deň sa podpriečinok zdieľa (get-or-create), nevzniká jeden na email.
4. Ak sa nepodarí (chýba profesia alebo kód, alebo sa nenašiel priečinok projektu) → **mail sa NEUKLADÁ automaticky**, len sa označí štítkom `PM/Neroztriedene` — Jozef si ho nájde a založí ručne. Zámerne žiadna push notifikácia (Jozef, 2026-09-15: "len Gmail štítok, jednoduchšie") — netreba ďalšiu infraštruktúru len na toto.

**Mapovanie profesia → priečinok (`PROFESIA_FOLDER_MAP`)** — overené naživo na 2 reálnych projektoch (`mcp__claude_ai_Google_Drive__search_files`), `20_KOORDINACIA` má vždy rovnakú pevnú šablónu 5 podpriečinkov: `00_PODKLADY`, `ARCHITEKTURA`, `ELEKTRO`, `STATIKA`, `TZB` (TZB bol pôvodne jeden plochý priečinok pre UK+VZT+ZTI+PLYN dohromady):
- `ELI`, `VN` → `ELEKTRO`
- `STATIKA`, `STATIKA_A+` → `STATIKA`
- `UK` → `TZB/UK`, `VZT` → `TZB/VZT`, `ZTI` → `TZB/ZTI`, `PLYN` → `TZB/PLYN` — **rozdelené na podpriečinky (2026-09-15, Jozef)**, pôvodne by boli spolu v jednom TZB priečinku
- `PBS`, `DOPRAVA`, `technologie`, `"specialne profesie"` — **nemajú v šablóne vlastný priečinok vôbec** — `najdiCielovyPriecinokPreProfesiu` im pri prvom výskyte založí nový priamo v `20_KOORDINACIA` pod názvom profesie (Jozef, 2026-09-15: rozhodol sa pre auto-vytvorenie, nie presun do `00_PODKLADY` ani len upozornenie)

**Cursor — zoznam message ID, nie Gmail štítok na vylúčenie z vyhľadávania** (rovnaký vzor ako `sledujMaily`, `PropertiesService`, kľúč `spracovane_prilohy`, orezáva sa na posledných 1000): štítok slúži LEN na vizuálne triedenie pre Jozefa, nie ako mechanizmus "už spracované, nehľadaj znova" — keby sa použil štítok na vylúčenie z `GmailApp.search()`, appka by ignorovala nové prílohy prišlé ako odpoveď v už raz spracovanom vlákne (bežné pri revíziách podkladov, keď profesista odpovedá do rovnakého vlákna).

**Filter na irelevantné prílohy (`jePrilohaRelevantna`)** — vynecháva typické vzory embedded loga/ikonky z mailového podpisu (`image001.png` a pod., aj súbory pod 5 KB), ktoré Gmail niekedy vráti ako bežnú prílohu aj pri `includeInlineImages:false`.

**Zdieľaný helper `najdiProjektFolder(root, cislo)`** — pri tejto príležitosti vytiahnutý z 3× nezávisle skopírovanej prefix-hľadajúcej slučky (`akcia_findKoordinaciaFolder`, `akcia_findProjectFolderName`, `akcia_findIfcFile`), teraz zdieľaný aj so `sledujPrilohy`.

**Netreba nová SQL migrácia** — číta sa len existujúca `specialists` tabuľka (read-only, anon key). **Netreba nový OAuth scope** — `https://mail.google.com/` a `https://www.googleapis.com/auth/drive` appka už má.

**Viac e-mailov na jedného profesistu — `specialist_emails` (2026-11-11, Jozef: niektorí profesisti majú viacero pracovníkov, každý s vlastnou adresou):** `specialists.email` je jeden hlavný kontakt (používaný aj inde v appke — `mailto:`, `sendOfficialMail` adresát, atď., nedotknuté), ale `sledujPrilohy` predtým rozpoznávalo odosielateľa **len** podľa tejto jedinej adresy — mail od kolegu z tej istej firmy (iný e-mail) skončil v `PM/Neroztriedene`.
- Nová tabuľka `specialist_emails (id uuid, specialist_id uuid references specialists(id) on delete cascade, email text unique, created_at timestamptz)` — SQL `supabase/specialist-emails-setup.sql`, **treba spustiť ručne**. `email unique` naprieč celou tabuľkou (nie len per specialist) — chráni pred tým, aby jedna adresa omylom patrila dvom rôznym profesistom naraz.
- **`ponuky.html`** — modal profesistu (`#modalSpec`) má nové pole „Ďalšie e-maily" (textarea, čiarkou oddelené). `loadAll()` bulk-loadne `specialist_emails` do `specialistExtraEmails = {specialist_id: [email,...]}` (rovnaký `in`/bulk vzor ako inde v appke — žiadny per-specialist lazy fetch). `openSpecModal` predvyplní textarea z cache. `saveSpec()` — pri **novom** profesistovi musí insert vrátiť `id` (`.select('id').single()`, pôvodne insert nič nevracal), pri edite sa použije `editSpecId`; `saveSpecialistExtraEmails(specialistId, rawText)` potom diffne textarea proti cache (len skutočná zmena sa zapíše — delete odobraných, insert pridaných). Zlyhanie uloženia extra e-mailov (napr. duplicitná adresa u iného profesistu → unique constraint) nezhodí uloženie samotného profesistu, len sa zobrazí v chybovej hláške.
- **`Code.gs` — `nacitajSpecialistov()`** — teraz fetchuje `specialists` s `id` (predtým len `email,profession`) a postaví aj `profesieById` mapu; druhým REST volaním na `specialist_emails` doplní do výsledného `email → profesie` dictionary aj ďalšie adresy, zdedia profesiu svojho `specialist_id`. Chýbajúca tabuľka (pred migráciou) → `respExtra.getResponseCode() >= 300`, funkcia tichou nedoplní nič (rovnaká tichá-degradácia konvencia ako inde v appke) — zvyšok `sledujPrilohy` funguje ďalej na primárnych e-mailoch.
- Overené Node simuláciou zlúčenia (`email→profesia` mapa s 2 extra adresami zdedenými od firmy, edge-case chýbajúceho `specialist_id` ignorovaný) + syntax-check oboch upravených súborov — **nie naostro** (vyžaduje SQL migráciu, appka inak extra e-maily tichou ignoruje, žiadny pád).

**Fallback na kód projektu podľa NÁZVU v predmete, keď číslo chýba (2026-11-11, Jozef: "často sa stáva, že sa nepoužije číslo len názov keď profesisti niečo posielajú"):** `najdiKodProjektuVPredmete` doteraz vedela nájsť projekt len cez číselný kód (`24-032`/`2025-020`) v predmete — pri emaile bez čísla (len s názvom projektu, napr. "RD Cupka") mail skončil v `PM/Neroztriedene` bez ohľadu na to, že názov by projekt jednoznačne identifikoval. Jozef upresnil (AskUserQuestion), že profesisti píšu názov **nepredvídateľne** — raz celý, raz len jedno slovo (priezvisko klienta, miesto), takže riešenie nemohlo predpokladať pevný formát.
- **`vytvorNazvovyIndex(projekty)`** (`Code.gs`) — namiesto hardkódovaného stoplistu všeobecných slov (RD, dom, interiér...), ktorý by sa musel ručne udržiavať pri každom novom projekte, sa pre každý projekt vyberú len **distinktívne** slová z jeho názvu (dĺžka ≥ 4, diakritika-stripnutá cez existujúci `fazaStripDiakritika`) — tie, ktoré sa v **celom** portfóliu vyskytujú v názve práve **jedného** projektu. Všeobecné slová (opakujúce sa vo viacerých názvoch) sa tak vylúčia **samy**, bez údržby.
- **`najdiProjektPodlaNazvu(predmet, distinktivneSlova)`** — ak predmet obsahuje distinktívne slovo(á) patriace presne jednému projektu → zhoda; ak nič, alebo slová z **viacerých** rôznych projektov naraz → `null` (rovnako bezpečné ako doteraz — ide do `PM/Neroztriedene`, nie risk uloženia do nesprávneho projektu).
- `sledujPrilohy()` — `cislo = najdiKodProjektuVPredmete(subject) || najdiProjektPodlaNazvu(subject, distinktivneSlova)` (číslo má prioritu, názov je len fallback). `distinktivneSlova` sa postaví **raz na celý beh** (`vytvorNazvovyIndex(nacitajProjektyNazvy())`), nie per mail — jedno paginované Caflou volanie navyše (rovnaký vzor ako `nacitajProjektyCaflou`, ale s `name` poľom aj).
- `nacitajProjektyNazvy()` — nová funkcia, vracia `[{cislo, nazov}]` všetkých netrash/nontemplate/**nearchivovaných** (`!p.finished`) projektov — Jozef: "v archíve nemusí hľadať", archivované projekty by navyše mohli zbytočne "spotrebovať" jedinečnosť slova, ktoré by inak jednoznačne identifikovalo aktívny projekt (rovnaká paginácia ako existujúca `nacitajProjektyCaflou`, tá vracia len `{id→order_number}` pre iný účel — netrúfalo sa jej meniť návratovú hodnotu, aby sa nerozbil jej existujúci volajúci `sledujKomentare`).
- Overené Node simuláciou nad **reálnym** portfóliom (149 aktívnych projektov z Caflou): 118 projektov má aspoň jedno jednoznačné slovo v názve a dá sa tak rozpoznať aj bez čísla; zvyšných 31 (duplicitné/generické názvy ako dva rôzne "BD Veľké Kozmálovce" alebo tri "Krupina" projekty) ostáva bezpečne nerozpoznaných — žiadna falošná zhoda, len menšie pokrytie u projektov so zdieľaným názvom.

### Plánovanie práce kolegov (`planovanie.html`, 2026-09-21)

**Prečo vzniklo:** Jozef uznal, že rozdelenie na fázy/bloky s alokáciou v `harmonogram.html` je zbytočne zložité — reálna potreba je **jednoduchá**: kolegovia už majú v Caflou zadané úlohy a treba určiť, **čo budú kedy robiť** (poradie + odhad). Začalo sa "od piky" novou stránkou; starý `harmonogram.html` (fázy, ⚡ automatický plánovač, prideľovanie) **zatiaľ ostáva nedotknutý** — nerozhodnuté, či sa zruší.

**Rozhodnutia (Jozef):** (1) plánuje sa **poradie + odhad dní**, nie voľné ťahanie pruhov; (2) plánujú sa **len úlohy s tagom `harmon`**; (3) má to byť **jednoduché a prehľadné**; (4) plán vidia všetci kolegovia, upravuje len prihlásený (rovnaký model ako harmonogram: zobrazenie bez prihlásenia, `isEditor`/`body.is-editor`, magic link, UI-only ochrana).

**Ako to funguje:**
- **Tag:** v prehľade projektov je v edit forme úlohy tlačidlo **📅 Plánovať** (pridá/odoberie tag `harmon`), úloha s tagom má v riadku ikonu 📅. **Dôležité:** `saveCaflouTaskEdit`, `bulkSetFaza` aj `bulkSetExtInt` predtým prepisovali `tags` len z `ext` + fáza-tagu, čím by každé uloženie úlohy potichu zmazalo `harmon` (a akýkoľvek iný cudzí tag) — teraz sa cez `otherTaskTags(t)` zachovávajú všetky tagy okrem `ext`/fáza-tagov.
- **Tabuľka `plan_ulohy`** (SQL `supabase/plan-ulohy-setup.sql`, **treba spustiť ručne v Supabase SQL Editore**): `task_id` (PK, Caflou ID), `projektant`, `poradie`, `odhad_dni` (= **zostáva** pracovných dní) a **kópia** z Caflou (`nazov`, `cislo`, `projekt`, `termin`), aby plán videli aj kolegovia bez Caflou prístupu v prehliadači (Caflou kľúč je len v localStorage). Vlastné dáta plánu sú len poradie a odhad.
- **Tlačidlo „↻ Načítať z Caflou“** (`syncFromCaflou`, len editor s Caflou prístupom `pmCfg3`): prejde všetky Caflou úlohy (`/tasks?per=100`, ~16 strán) a projekty, vyberie `!trash && !finished && tags∋harmon` s riešiteľom z tímu. Existujúce zachová (poradie aj odhad), nové pridá na **koniec radu riešiteľa s odhadom 1 deň**, pri zmene riešiteľa v Caflou úlohu presunie na koniec radu nového kolegu, zmiznuté/dokončené/odtagované zmaže a úlohy **bez riešiteľa** vypíše v stavovom riadku (nezaraďuje). Pri prázdnom pláne sa spustí samo (raz, `autoSyncTried`, aby nevznikla slučka).
- **Rozvrh (`layoutQueue`/`advance`/`skipWeekend`):** os začína pondelkom aktuálneho týždňa (deň = index, `index % 7 >= 5` je víkend); pre každého kolegu sa úlohy skladajú **za sebou od dnes** v poradí `poradie`, práca sa počíta len v pracovných dňoch (víkendy sa preskakujú, sviatky **nie**), odhad môže byť aj 0,5 dňa. Pruhy jedného kolegu sa preto **nikdy neprekrývajú** (žiadne lane-y ako v starom harmonograme). `odhad_dni` je „zostáva“ — bez sledovania postupu ho treba ručne znižovať, inak sa rad každý deň posúva od nového „dnes“.
- **Nestíha termín:** ak posledný deň práce > `termin` z Caflou, pruh má červený obrys a ⚠, v zozname „termín … · ⚠ o N d neskôr“ a pri kolegovi odznak „N nestíha termín“. Farby projektov sú zámerne v odtieňoch 40–320 ° (nie červené), aby sa nepomýlili s výstrahou.
- **UI:** stavový riadok (počet úloh, kedy naposledy z Caflou), **Časová os** (riadok na kolegu, dnešok červená čiara, víkendy šedé; hlavička s pevnými šírkami `flex:0 0 auto` — rovnaké poučenie ako pri harmonograme) a **Poradie a odhady** (karta na kolegu: ▲▼ na zmenu poradia = `moveTask` prečísluje rad, políčko „zostáva N dní“ = `setOdhad`, plánované dátumy, termín). Kolegovia vidia všetko okrem ovládacích prvkov.
- **Navigácia:** odkaz „Plánovanie práce“ v module-nav všetkých stránok + tlačidlo „Plánovanie“ v hlavičke prehľadu projektov.
- **Neimplementované / vedome vynechané:** zmena riešiteľa/termínu/názvu úlohy z tejto stránky (robí sa v Caflou alebo v prehľade projektov a potom „Načítať z Caflou“), zápis plánovaných dátumov späť do Caflou, slovenské sviatky, sledovanie postupu práce, automatické pravidelné načítavanie (dáta sú z posledného kliknutia editora).
- **Overené** headless testami s podvrhnutými `fetch`/`sb.from` (žiadny reálny zápis): rozvrh (štart cez víkend, polovice dňa), ▲▼ a odhad, viewer bez ovládacích prvkov, celá synchronizácia (nové/existujúce/preradené/zmazané/bez riešiteľa). Tabuľka `plan_ulohy` je v Supabase spustená (Jozef, 2026-09-21) a overená naostro throwaway insert/delete probom.

**Odznak 📅 pri projekte v `index.html` (2026-09-22):** Jozef chcel hneď vidieť, ktorý projekt má úlohu v Plánovaní práce, nielen pri rozkliknutí detailu (tam to už ukazuje ikona 📅 v riadku úlohy, `isHarmon`/`toggleTaskHarmonBtn`), ale aj v samotnom zbalenom riadku projektu. `planBadgeSet` (`{cislo,...}`) sa **bulk-loaduje v `syncData()`** priamo z `plan_ulohy.cislo` (jeden `select('cislo')`, žiadny scan Caflou úloh) — je to teda odraz posledného „↻ Načítať z Caflou“ na `planovanie.html`, nie live stav. `planBadgeHtml(cislo)` je zdieľaný helper, pridaný na **všetky 3 miesta šablóny riadku projektu** (`projRowHtml`, vyhľadávanie, Archív v `renderProjects()`) — všimnuté pri tejto príležitosti, že existujúce odznaky `hasDennikBadge`/`hasPonukyBadge` boli predtým len v `projRowHtml`, chýbali vo vyhľadávaní aj Archíve (nedotýkané, mimo rozsahu tejto zmeny, len poznamenané pre budúcnosť). Na rozdiel od dennik/ponuky odznakov (ktoré zmiznú pri otvorení detailu — "videl si to") tento **nezmizne pri otvorení** — je to trvalý stavový indikátor "má úlohu v pláne", nie notifikácia o niečom novom.
- **Ikona zmenená z 📅 na veľké hrubé „P" (2026-09-24, Jozef):** zelené = úloha/projekt stíha termín, červené = nestíha, sivé = úloha má tag `harmon`, ale ešte nie je v `plan_ulohy` (pred „Načítať z Caflou"). Stav sa **počíta v `index.html`** (`computePlanStatus(rows)`, volá sa v `syncData()`) z `plan_ulohy` (`task_id,cislo,projektant,poradie,odhad_dni,termin`) rovnakým rozvrhom ako `layoutQueue` v `planovanie.html` — **oba musia ostať zhodné**, pri zmene logiky rozvrhu treba upraviť oboje. Výsledok: `planTaskLate {task_id: bool}`, `planLateSet` (projekty s aspoň jednou nestíhajúcou úlohou → červené P pri projekte), `planBadgeSet`. `planPHtml(state,title,margin)` je zdieľaný render P. Úloha bez `termin` sa berie ako stíhajúca. Tlačidlo v edit forme úlohy má tiež „P" namiesto 📅. Farby sú odraz posledného „Načítať z Caflou" (snapshot), nie live.
- **Hotová úloha sa v pláne nepočíta (2026-09-25, Jozef: „keď je marknutá ako hotová, prečo píšeš že nestíha?"):** plán pôvodne vyraďoval len `finished=true`, ale stav **„Hotové" ≠ ukončená** (úloha ostáva aktívna, pozri „Important distinction"), takže hotová úloha ďalej zaberala čas v rade a mohla svietiť ako „nestíha". Teraz: (1) `syncFromCaflou` v `planovanie.html` vynecháva aj úlohy so `task_status_name === 'Hotové'`; (2) v `index.html` pri zmene stavu na „Hotové" (`setCaflouTaskStatus`) aj pri ✓ (`finishCaflouTask`) volá `dropDoneTaskFromPlan(cislo, task_id)` — zmaže riadok z `plan_ulohy`, prepočíta `computePlanStatus(planRowsCache)` (`planRowsCache` = riadky z posledného `syncData`) a hneď prekreslí P pri projekte (span `.plan-p` v `.prow-name`). Úloha v stave Hotové má v riadku sivé P „v pláne sa nepočíta". **Návrat zo stavu Hotové** úlohu do plánu automaticky nevráti — pribudne až pri ďalšom „↻ Načítať z Caflou" (na koniec radu, odhad 1 deň). Už existujúce hotové úlohy v `plan_ulohy` zmiznú tiež až po jednom „↻ Načítať z Caflou". **Stav „Akceptované" sa zámerne stále počíta ako rozrobená práca** (nie je to hotovo). Overené headless testom (projekt červený → po „Hotové" zelený, riadok zmazaný).
- **Gotcha pri práci s CLAUDE.md z shellu:** text s backtičkami nikdy nevkladať cez `node -e "..."` v dvojitých úvodzovkách — bash ich berie ako command substitution a potichu ich vymaže (stalo sa pri prvom zápise tejto sekcie). Dlhší text zapísať nástrojom Write/Edit.

**PENDING (2026-10-01): „P" odznak sa nezobrazuje pri niektorých projektoch v Štúdiu.** Jozef nahlásil, že pri projekte v Štúdiu s úlohou zaradenou do plánu sa mu "P" pri projekte nezobrazuje. **Kód rendrovania je fázovo-nezávislý** — `projRowHtml`/vyhľadávanie/Archív všetky volajú rovnaký `planBadgeHtml(p.cislo)` a `planBadgeSet` sa plní čisto z `plan_ulohy.cislo` (žiadna podmienka na `faza`/`podfaza` nikde v tomto reťazci) — overené prečítaním `renderProjects()` pre Štúdiu aj Projekciu, obe vedú na identický `projRowHtml`. Najpravdepodobnejšie vysvetlenie (nepotvrdené, Jozef ešte neodpovedal na upresňujúce otázky): úloha má tag `harmon`, ale **ešte nebolo spustené „↻ Načítať z Caflou" na `planovanie.html`** po otagovaní (odznak je len snapshot posledného načítania, nie live), alebo úloha nemá priradeného rozpoznaného riešiteľa (`CAFLOU_ID_TO_NAME`), takže `syncFromCaflou` ju vynechá úplne (pristane v `bezRiesitela`, nie v `plan_ulohy`). **Treba overiť v ďalšej session**: (1) bol spustený „Načítať z Caflou" po otagovaní danej úlohy, (2) má úloha priradeného riešiteľa, (3) ak oboje platí a „P" sa stále nezobrazuje, ide o reálny bug vyžadujúci ďalšie vyšetrovanie (nie predpoklad o fáze).

### Termíny úloh, plán a cashflow — filozofia (2026-09-24, ROZPRACOVANÉ, nič neimplementované)

Vzniklo z otázky „keď nastavím termín v pláne, zmení sa aj v úlohe?" — odpoveď dnes **nie**: `planovanie.html` len číta `termin` (kópia Caflou `end_time`, `syncFromCaflou`), nič nezapisuje späť (ani termín, ani plánovaný koniec). Červené/zelené P porovnáva vypočítaný koniec (poradie + odhad dní) s týmto termínom. Jozef upozornil, že filozofia je nedotiahnutá — zhrnutie zistení:

- **Termíny sa zadávajú len v prehľade projektov**, Caflou ich len preberá. Termín úlohy je väčšinou **odhad**, len niekedy záväzok.
- **Príjmy/výdavky (Caflou `transfers`) majú vlastný dátum**, nesúvisia s termínom úlohy (hoci transfer nesie `task_id`). Tri dátumy pre „kedy bude hotové/zaplatené" (termín úlohy, plánovaný koniec, dátum transferu) sú nešťastné.
- **Zistenie:** `createCaflouExpense` (`ponuky.html`, pri výbere víťaza) zakladá výdavok s dátumom **„dnes"** — nesedí s reálnou platbou.
- **Profesisti (externé úlohy):** platí sa **po dokončení externej úlohy, do ~2 týždňov**; **zmluvy s profesistami nie sú**, lehota je čisto na dohode (14 dní je len predvolená hodnota, môže sa líšiť).
- **Príjmy** idú podľa ZoD, môžu byť na viac splátok počas projektu (míľniky/etapy, nie jednotlivé úlohy) → zostávajú samostatné, ručne zadané.
- **Interné úlohy:** termín nemá peňažný dopad, je to odhad → plán ho môže navrhovať/posúvať bez rizika pre cashflow.

**Navrhovaný smer (dohodnutý s Jozefom len ako smer, bez finálneho súhlasu na implementáciu):**
1. Pri výbere víťaza v `ponuky.html`/Dopytoch pole **„splatnosť (dní po odovzdaní)"**, predvyplnené 14; výdavok dostane dátum = **termín externej úlohy + splatnosť** (namiesto „dnes"); počet dní sa uloží k úlohe/výdavku.
2. Pri zmene termínu externej úlohy v prehľade sa posunie dátum jej výdavku (s potvrdením).
3. Úloha bez termínu → výdavok ako doteraz + upozornenie, že termín chýba.
4. Interné úlohy/plán a príjmy až potom (možnosť: „prevziať plánovaný koniec ako termín" jedným klikom v prehľade).

**Otvorené otázky:** čo s už zaplateným výdavkom (označený hotový v Caflou) pri posune termínu — nechať dátum? Kam ukladať dohodnutú splatnosť (Supabase tabuľka vs. Caflou pole)? Má sa plánovaný koniec interných úloh zapisovať do termínu automaticky, alebo len na klik?

## Other files

### harmonogram.html + harmonogram-logic.js/harmonogram-data.js — VYRADENÉ (2026-09-22), nahradené `planovanie.html`

Celá dokumentácia starého harmonogramu (fázy/bloky, alokácia %, ⚡ automatický plánovač, Gantt so simuláciou súbehu, prideľovanie/prepájanie na Caflou úlohy — nahradené `planovanie.html`, súbory zámerne nezmazané len odpojené) je presunutá do **[HARMONOGRAM-LEGACY.md](HARMONOGRAM-LEGACY.md)** — čítať len ak treba siahnuť po histórii tohto nástroja, netreba to mať v hlavnom kontexte pri bežnej práci.

### ponuky.html

Profession quotes management module. Accessible at `ponuky.html` (linked from `index.html` via `module-nav`).

**Supabase backend** (`cfjkomqxzqflotrqxfyl.supabase.co`):
- `requests` — quote requests (project, profession, phases, notes, `folder_url`, `folder_url_work`, `deadline` date, `podklady_datum` date, `hotovo_datum` date, `caflou_task_id` bigint)
  - `deadline` = "Termín odovzdania fázy" (kedy klient dostane PD)
  - `podklady_datum` = "Kedy dodáme podklady" (kedy firma odovzdá podklady profesistovi)
  - `hotovo_datum` = "Kedy chceme výsledok" (kedy profesista odovzdá výsledok)
- `specialists` — professionals (name, profession, email, phone, `portal_token` UUID, `reg` text)
- `invitations` — links request↔specialist, has `token` (UUID) and `status`: `sent|viewed|submitted|selected|rejected`
- `quotes` — submitted quotes (`prices` JSONB `{phase: amount}`, `notes`, `deadline` date, `submitted_at`)
- `employee_tasks` — team links per specialist: `(id uuid, specialist_id uuid unique, token uuid unique, order_data jsonb, created_at timestamptz)`

**Key patterns:**
- `_loading` guard prevents concurrent `loadAll()` calls
- `loadAll()` — single render pass, všetky 4 Supabase queries súčasne, `Promise.race` timeout 30s → zobrazí chybu s "Skúsiť znova"
- **Optimistic auth**: IIFE číta `sb-cfjkomqxzqflotrqxfyl-auth-token` z localStorage priamo (bez čakania na token refresh ktorý trvá ~20s). `_initialLoadDone` flag zabraňuje dvojitému `loadAll()` keď optimistic + `onAuthStateChange` oba nastanú.
- `loadCaflouProjects()` uses `d.results` (not `d.data`), filter `!p.trash && !p.template`
- `searchProjects()` uses `p.order_number` (not `p.number`)
- Save functions (`saveReq`, `saveSpec`) set `_loading = false` before calling `loadAll()`
- Toast notifications via `showToast(msg)`
- Caflou project search in request modal — dropdown appears after typing
- `openFromUrl()` — číta URL param `?task_id=`, nájde request podľa `caflou_task_id`, otvorí ho a scrollne naň (volané z task badge v index.html)

**Lazy render dopytov:**
- `renderRequests()` vkladá `buildReqDetail(r)` len pre otvorené riadky (nie pre všetky)
- `openReq(id)` — pridá triedu `on` + naplní innerHTML ak prázdny
- `toggleReq(id)` — toggle open/close
- `refreshReqDetail(reqId)` — prebuduje detail in-place z lokálneho stavu bez `loadAll()`; volá `openReq` na záver

**request modal fields:** project (Caflou search), profession, Caflou úloha (voliteľné — `#mRTaskWrap`), phases (checkboxes), notes, `folder_url`, `folder_url_work`

**Caflou úloha v modali nového dopytu:**
- `loadTasksForModal(cislo, selectedTaskId)` — načíta ext úlohy projektu z Caflou, naplní `#mRTaskSel` dropdown
- `selectProject(cislo, name)` volá `loadTasksForModal(cislo)` automaticky po výbere projektu
- `openReqModal(id)` pri editácii volá `loadTasksForModal(r.project_cislo, r.caflou_task_id)` → predvyberie aktuálnu úlohu
- `saveReq()` ukladá `caflou_task_id: parseInt(mRTaskSel.value) || null`

**Zoznam dopytov (`renderRequests`):**
- Zoskupené podľa projektu — každý projekt je `<details data-proj>` (otvorené pri prvom renderi, stav sa zachováva)
- V rámci projektu: sub-skupiny podľa profesijnej kategórie (`profCat`) — napr. všetky ZTI dopyty pod nadpisom "ZTI"; nadpis sa zobrazí len ak je viac kategórií
- V rámci kategórie: zoradené abecedne podľa profesie
- `profCat(p)` — extrahuje vedúcu veľkú skratku: `^([A-Z]{2,6})\b` (napr. ZTI, UK, STR); fallback: časť pred pomlčkou
- Open state dopytov (`.row-expand.on`) sa zachováva cez re-rendery

**Zoznam profesistov (`renderSpecialists`):**
- Zobrazuje len profesistov so zadanou profesiou (`s.profession`) — klienti a nezaradení sú skrytí
- `s.profession` môže obsahovať viacero štítkov oddelených čiarkou (napr. `"ZTI, technologie"`) — každý štítok = samostatná skupina; profesista s viacerými štítkami sa zobrazí vo viacerých skupinách
- Skupiny sú abecedne zoradené, každá je `<details>` (zatvorené by default, kliknutím sa rozbalí)
- V rámci skupiny: abecedne podľa mena
- Kontakty z Google (contacts pole) sa pre tento zoznam ignorujú — kontakty sa používajú len v invite modáli
- **Vyhľadávanie**: `#specSearch` input nad `#specList`; `renderSpecialists()` číta jeho hodnotu, filtruje podľa mena/profesie/emailu. Pri aktívnom vyhľadávaní → plochý abecedný zoznam (bez skupín, bez `<details>`)

**Sync kontaktov (`syncSpecProfessions`):**
- Fetchne kontakty z Google cez Apps Script `getKontakty`
- **Aktualizuje** profesiu u existujúcich špecialistov (match podľa emailu): `c.labels.join(', ')` → `s.profession`
- **Pridá** nových špecialistov z kontaktov, ktorí ešte nie sú v DB (match emailom) a majú aspoň jeden non-klient label
- Toast: `"aktualizovaných: N, pridaných: N"`

**Mazanie:** `deleteReq(e, id)` — kaskádovo zmaže quotes + invitations + request (s confirm). `deleteSpec(id)` — zmaže špecialistu.

**Uzatváranie/otváranie dopytov:** `closeReq(e, id)` → status `closed`. `reopenReq(e, id)` → status `active`. Tlačidlo sa prepína podľa aktuálneho stavu.

**Manuálne zadanie cien:** tlačidlo "✎ Ceny" v každom riadku tabuľky profesistov → `openCenyModal(invId, reqId)` → modal s inputmi pre každú fázu + poznámka → `saveCeny()` INSERT/UPDATE do `quotes`, status → `submitted`. Stav modalu v `_cenyInvId`, `_cenyReqId`.

**Správa ponúk:**
- `withdrawQuote(e, invId, reqId)` — stiahne ponuku: zmaže `quotes`, status → `sent`; local state + `refreshReqDetail`
- `selectWinner(e, invId, reqId)` — vyberie víťaza: selected/rejected + zapíše do `task_specialists`; **auto-uzavrie request** (status → `closed`); local state + `refreshReqDetail`
- `cancelWinner(e, invId, reqId)` — zruší výber: všetci selected/rejected → `submitted`, zmaže `task_specialists`; local state + `refreshReqDetail`
- `selectWinner` **nevytvára** Caflou úlohu (bolo odstránené — úloha sa vytvára pred dopytom)

**Team link (odkaz pre tím špecialistu):**
- `genTeamLink(e, specId)` — upsertne `employee_tasks` pre daného špecialistu (jeden link na špecialistu), skopíruje `portal.html?task=TOKEN` do schránky
- Tlačidlo **📋 Tím** sa zobrazí pri vybranom špecialistovi v tabuľke ponúk
- Jozef posiela link manuálne zamestnancom firmy

**Prepojenie dopytu s Caflou úlohou:**
- `openTaskLink(reqId, cislo)` — načíta Caflou projekty, nájde podľa order_number, načíta úlohy (ext prvé), zobrazí dropdown
- `saveTaskLink(reqId)` — uloží vybrané `caflou_task_id` do Supabase `requests`
- Pre ručne vytvorené dopyty (bez `caflou_task_id`) — tlačidlo "🔗 Pripojiť k úlohe" v detail dopytu

**Portál pre profesistov:**
- `specialists.portal_token` — permanentný UUID token pre každého profesista
- `generatePortalToken(specId)` — vygeneruje `crypto.randomUUID()`, uloží do Supabase, skopíruje link do schránky
- V záložke Profesisti: tlačidlo **🔗 Vytvoriť portál** (bez tokenu) alebo **🔗 Portál** (s tokenom, kliknutím skopíruje link)
- `getKontakty` Apps Script vracia len **osobné Google Kontakty** (`people/me/connections`) — nie firemný Workspace Directory

**Pozvanie profesistov (invite modal):**
- Zoznam kontaktov z Google Contacts je rozdelený do sekcií podľa tagov (`<details>` expandable)
- Sekcia zodpovedajúca profesii dopytu sa automaticky otvorí
- Selector pre vybrané checkboxy: `#mInvList input[data-email]:checked:not(:disabled)`
- Pri upserte do `specialists`: `profession = (c.labels||[])[0] || ''` — len prvý tag, nie join

**`specialists` tabuľka má stĺpec `reg`** (reg. číslo oprávnenia, napr. `1234 AA`). Zobrazuje sa v modali profesistov. `saveSpec()` ho ukladá spolu s ostatnými poliami.

### portal.html

Specialist-facing portal. Tri módy podľa URL parametra:

**Mód 1 — pozvánka:** `portal.html?token=UUID`
- `init()` → načíta invitation by token → `selected`/`rejected` → `renderStatus()`, inak `renderForm()`
- `_submitCtx` global holds `{invId, phases, curPhase}` to avoid JSON.stringify in onclick attribute
- `renderForm`: price table per phase, deadline fields, notes field
  - "Termín odovzdania PD klientovi" — read-only, z `req.deadline`
  - "Váš termín odovzdania" — editable, auto-vypočítaný ako `req.deadline - 7 dní`; ukladá sa do `quotes.deadline`
- `renderStatus`: shows reqBlock (folder links, notes) + quoteBlock (submitted prices, notes)
- Both folder links shown side by side: `folder_url` (nacenenie) + `folder_url_work` (vypracovanie)
- `selected` status: zobrazí aj `folder_url_work`, `podklady_datum`, `hotovo_datum`, `r.notes`

**Mód 2 — trhisko profesista:** `portal.html?specialist=UUID`
- `initSpecialistView()` — načíta špecialistu podľa `portal_token`, načíta aktívne dopyty, pozvánky, ceny
- Aj closed requesty pre selected/rejected invitations (`srReqs`) — deduplikované voči `reqs`
- `_specCtx = {spec, reqs, srReqs, invs, qts}` — stav trhiska
- `_profFilter = 'own'|'all'` — filter: len vlastná profesia / všetky
- **Žiadne rozbaľovanie na úrovni karty** (pôvodne `_quoteOpen`+`_resultOpen`, potom `_openCards`, potom `_toggledCards` — všetky odstránené, pozri „Rozkliknutie karty úplne zrušené" nižšie): jediná rozkliknuteľná vrstva je `<details>` na úrovni projektu.

**`renderSpecialistView()`:**
- Všetky requesty (active + closed) v jednej množine, filtrované podľa `_profFilter`
- Zoskupené podľa projektu → `<details>` **bez `open`** (zbalené pri načítaní)
- **Farba názvu projektu** podľa priority:
  - Zelená `#1a6b3c` — aspoň 1 `selected` invitation v projekte
  - Modrá `#1a4a8c` — aspoň 1 `submitted` invitation (bez selected)
  - Normálna — žiadna ponuka
- **Zoradenie**: zelené → modré → normálne; v rámci skupiny podľa `podklady_datum` asc (nulls last); earliest `podklady_datum` z req skupiny projektu
- V rámci projektu: sub-skupiny podľa `profCat` (15px bold); dopyt meno (13px, `var(--text2)`) + phase badges
- **Žiadna separátna sekcia "Výsledky dopytov"** — selected/rejected sa zobrazujú priamo v projekte

**`renderReqCard(r)`** — **len result karty** (`selected`/`rejected+qt`, zelený/sivý border-left, ✅/ℹ️, ceny + info vždy viditeľné, bez rozkliknutia); otvorené dopyty (formulár na cenu) idú cez `renderOpenGroupCard` (pozri nižšie, 2026-10-01).
- `profCat(p)` — rovnaká logika ako v ponuky.html
- **Zachovanie open stavu projektov**: pred `innerHTML =` sa uloží `openProjs = Set` z `details[data-proj][open]`; po renderi sa obnoví cez `d.open = true`. Každý `<details>` má `data-proj="${cislo || name}"`. Bez toho by kliknutie na dopyt zbalilo projekt.

**Rozkliknutie karty úplne zrušené (2026-10-01, Jozef, dve kolá spätnej väzby v ten istý deň):** prvá verzia nechala result karty (`selected`/`rejected+qt`) default rozbalené, ale stále toggle-ovateľné (druhý klik ich zbalil) — Jozef upresnil, že chce **úplne odstrániť** mechanizmus rozkliknutia na úrovni karty, nie len zmeniť default: „nech sa rozklikne iba projekt a hneď vidno všetky fázy kompletne, bez nutnosti ďalšieho klikania (nie že sú defaultne rozkliknuté, ale nech to ide úplne preč)". Výsledný stav: `<details>` na úrovni **projektu** ostáva jediná rozkliknuteľná vrstva (klik na projekt → vidno úplne všetko v ňom, žiadna ďalšia vrstva skrývania).
- `_toggledCards`/`toggleCard(key)` **odstránené** (boli premenované z `_openCards`, potom celkom zrušené v tej istej session) — `renderReqCard`/`renderOpenGroupCard` už nemajú žiadny `isOpen`/`defaultOpen` výpočet, `.req-card-hdr` nemá `onclick`, žiadna ▲▼ šípka, telo karty (`.req-card-body`) je vždy v DOM bez `display:none` wrappera. `.req-card-hdr` CSS stratilo `cursor:pointer`/`:hover` (nie je už interaktívny prvok).
- `setSpecFilter(f)` už nepotrebuje čistiť žiadny toggle-set (predtým `_toggledCards.clear()`), `submitSpecQuoteGroup` už nepotrebuje `_toggledCards.delete(groupKey)` po odoslaní (karta sa nemá kam "zbaliť").
- Overené headless testom: žiadny `onclick="toggleCard(...)"` v HTML, žiadne `display:none`, žiadny znak ▲/▼, obsah (fáza odznaky, cenová tabuľka, link na podklady, „Boli ste vybraný" text) viditeľný priamo po `renderSpecialistView()` bez akejkoľvek simulácie kliku.

**Otvorené dopyty tej istej profesie naprieč fázami zoskupené do JEDNEJ karty (2026-10-01, Jozef: „link s podkladmi je jeden naprieč celého projektu všetkými fázami, netreba to tam viackrát, len raz a potom viac koloniek na ponuky za rôzne fázy"):** architektúra „jeden dopyt = jedna fáza" (pozri „Dopyty" v `index.html` vyššie) znamená, že profesia so 3 fázami má v `requests` 3 samostatné riadky — pred touto zmenou to v portáli profesistu znamenalo 3 samostatné karty, každá s rovnakým (opakovaným) linkom na podklady a vlastným rozkliknutím.
- `renderSpecialistView` teraz v rámci `cat` skupiny rozdelí `catReqs` na `resultReqs` (cez `isResultReq(r)`, samostatné karty ako doteraz) a `openReqs`, ktoré ďalej zoskupí presne podľa `r.profession` (nie podľa `profCat`, ktoré je hrubšia kategória) — sourcing dát (`folder_url` aj `folder_url_work`) je garantovane rovnaký naprieč fázami, pretože `saveDopytyBatch` v `index.html` ho pri vytváraní dopytov nastavuje raz za projekt (`getKoordinaciaFolderUrl(cislo)`), nie per fáza.
- **`renderOpenGroupCard(group)`** — jedna karta pre celú skupinu, vždy plne rozbalená (pozri „Rozkliknutie karty úplne zrušené" vyššie): `groupKey = group.map(r=>r.id).sort().join('|')` (identifikuje skupinu pri submite), `gid` je DOM-safe verzia na ID polí (`squotemsg_{gid}`, `gnotes_{gid}`). Folder linky/`notes`/`podklady_datum`/`hotovo_datum` sa berú z `group[0]` (predpoklad zhody naprieč skupinou, overené dátovým modelom vyššie) — zobrazené **raz**. Cenová tabuľka má jeden riadok **za každú (req, fáza) dvojicu** (štandardne 1 fáza na req podľa aktuálnej architektúry, ale kód podporuje aj starší prípad viacerých fáz v jednom requeste). Jedna zdieľaná poznámka (`gnotes_{gid}`, predvyplnená z prvej nájdenej existujúcej `qt.notes` v skupine).
- **`submitSpecQuoteGroup(groupKey)`** (nahradila `submitSpecQuote`, ktorá sa stala nepoužívanou) — rozparsuje `groupKey` na `reqIds`, pre každý **sekvenčne** (nie paralelne — bežne 1-3 fázy na profesiu, zložitosť paralelizácie by sa neoplatila) vytvorí/aktualizuje vlastnú `invitation`+`quote` s jeho vlastnou cenou, ale **rovnakou zdieľanou poznámkou** pre všetky.
- Overené headless testom: link na podklady sa v HTML vyskytuje len raz aj keď profesia má 2 fázy (dva samostatné `requests` riadky), obe fáza-odznaky v jednej karte, `selected` req pre tú istú profesiu/projekt ostáva samostatnou kartou mimo zoskupenia, odoslanie zapíše správnu cenu do KAŽDÉHO z dvoch requestov so zhodnou poznámkou.

**Formulár na zadanie ceny zjednodušený (2026-10-01, Jozef):** odstránené pole „Váš termín odovzdania" (pôvodne `sdl_{reqId}`, editovateľný dátum s auto-výpočtom `req.deadline - 7 dní`) a veta „Ak fázu neponúkate, nechajte pole prázdne." — `submitSpecQuoteGroup` teraz vždy ukladá `quotes.deadline = null` (komentár v kóde vysvetľuje prečo, nie tichá zmena). **Platí len pre Mód 2** (trhisko profesistu) — Mód 1 (`portal.html?token=UUID`, `renderForm`) má svoje vlastné rovnomenné pole „Váš termín odovzdania" a **ostáva nedotknuté**, Jozef sa pýtal konkrétne na profesistov modal (trhisko).

**Mód 3 — zadanie pre tím:** `portal.html?task=UUID`
- `initEmployeeView()` — nastaví `document.title = 'Zadanie pre tím'`; načíta `employee_tasks` podľa tokenu → špecialistu → všetky `selected` invitations → requests
- `_empCtx = {et, spec, invs, reqs}` — stav employee view
- `renderEmployeeView()`:
  - Projekty zoskupené podľa `project_cislo`, zoradené podľa `deadline` (najbližší termín = č.1)
  - Každý projekt je `<details data-pid>` — klik rozbalí jednotlivé úlohy (profesia, fázy, podklady, termíny, poznámky)
  - **Bez cien** — žiadne finančné dáta
  - Open state sa zachováva cez re-rendery (číta `details[data-pid][open]` pred re-renderom)

**`employee_tasks` Supabase tabuľka:**
```sql
create table employee_tasks (
  id uuid primary key default gen_random_uuid(),
  specialist_id uuid references specialists(id) on delete cascade unique,
  token uuid unique default gen_random_uuid(),
  order_data jsonb default '[]'::jsonb,
  created_at timestamptz default now()
);
```
- Jeden záznam na špecialistu (unique constraint)
- `order_data` — rezervované, momentálne sa nepoužíva (poradie projektov je podľa deadline)

### sync-fazy.ps1 — NAHRADENÉ Apps Script triggerom `syncFazy` (2026-10-14)

**Pôvodne:** PowerShell script, ktorý Jozef ručne spúšťal (desktop skratka `Sync Fazy.lnk`, `-NoExit -ExecutionPolicy Bypass`) po každej zmene fázy v Caflou — čítal projekty z Caflou a vytváral Windows `.lnk` skratky v `H:\Spoločné disky\1_PROJEKTY\_Fazy\` zoskupené podľa fázy (wildcard path `H:\Spo*disky\...` kvôli PowerShell 5.1 problémom s diakritikou v ceste).

**Prečo zmena:** Jozef chcel to isté automaticky, cez trigger, bez nutnosti ručne spúšťať skript na svojom počítači. **Priamy port do Apps Scriptu nie je možný** — Apps Script bezí na Google serveroch, nemá prístup k lokálnemu `H:` disku ani k `WScript.Shell` COM objektu, ktorý vytváral `.lnk` súbory (tie sú principiálne lokálny-filesystem koncept). Namiesto toho `syncFazy()` (`Code.gs`) vytvára **natívne Google Drive skratky** (`mimeType: application/vnd.google-apps.shortcut`, cez raw Drive API v3 s `ScriptApp.getOAuthToken()` — rovnaký vzor ako `driveApiVytvorPriecinky`) priamo v `_Fazy` priečinku na Shared Drive (nie na lokálnom mounte) — tie sa cez Google Drive for Desktop zosynchronizujú nadol a v Prieskumníkovi vyzerajú/fungujú veľmi podobne ako `.lnk` (ikona skratky, klik otvorí cieľový priečinok). Rozhodnuté s Jozefom (AskUserQuestion) — vybral Drive-natívne skratky + hodinový trigger (rovnaká perióda ako `sledujMaily`/`sledujKomentare`).

**Logika 1:1 prevzatá z pôvodného `.ps1`** (mapovanie status/typ → fáza-priečinok, diakritika-stripping, regex zhoda čísla projektu s priečinkom) — overené Node simuláciou nad 8 syntetickými prípadmi (vrátane "neznámy status"/"priečinok nenájdený" edge-case), nie naostro (žiadny Apps Script prístup v danej session).

- `FAZY_STATUS_MAP`/`FAZY_TYPE_MAP`/`FAZY_PRIECINKY` (`Code.gs`) — identické mapovanie ako pôvodné `$StatusMap`/`$TypeMap`/`$FazovePriecinky` v `.ps1`.
- `syncFazy()` — get-or-create `_Fazy` + všetkých 8 fázových podpriečinkov (`ziskajAlebaVytvorPodpriecinok`), zmaže **všetky** súbory v každom (`setTrashed(true)` na všetko z `f.getFiles()`, nie len Drive-natívne skratky — pozri gotcha nižšie), fetchne všetky Caflou projekty (rovnaká paginácia ako `nacitajProjektyCaflou`), pre každý určí fázu (`finished` → Archiv, inak `FAZY_TYPE_MAP` → `FAZY_STATUS_MAP`), nájde priečinok projektu (`cisloNaPrefix` + regex zhoda, rovnaký `\b` word-boundary vzor ako `.ps1`), vytvorí skratku (`vytvorDriveShortcut`). Chyby/preskočené projekty (neznámy status, nenájdený priečinok) len `Logger.log`, nič nehádže — appka (index.html) sa na tento trigger nijako nenapája, nemá kde zobraziť toast.
- **Gotcha — prvý ostrý beh vytvoril duplicity (2026-10-14, opravené v ten istý deň):** priečinky v `_Fazy` existovali už od pôvodného `.ps1` a obsahovali staré `.lnk` súbory (`mimeType: application/x-ms-shortcut`) — prvá verzia `syncFazy()` pri čistení kontrolovala len `mimeType === 'application/vnd.google-apps.shortcut'`, takže staré `.lnk` nikdy nezmazala. Výsledok: pre každý projekt ostali **dve** skratky vedľa seba (stará `.lnk` + nová Drive-natívna), Jozef nahlásil "teraz je tam všetko 2x" — potvrdené priamo cez Drive (`search_files` na `parentId` priečinka `Projekcia-SZ`, obe mimeTypes viditeľné pre rovnaké projekty). Opravené na mazanie **všetkých** súborov v týchto 8 priečinkoch bez rozdielu typu (sú vyhradené výlučne pre vygenerované skratky, nič iné tam nepatrí) — odstraňuje to problém trvalo, nielen pre tento jeden prípad. Jozef staré `.lnk` z prvého behu vymazal ručne (jednorazovo), ďalšie behy triggeru si už poradia sami.
- **Výkon — sekvenčné mazanie/vytváranie bolo pomalé, opravené na paralelné (2026-10-14, ešte ten istý deň):** pôvodná verzia mazala staré súbory (`file.setTrashed(true)`) a vytvárala nové skratky (`vytvorDriveShortcut`) jedno po druhom, cyklom — pri ~50-90 projektoch to znamenalo rádovo stovku sekvenčných Drive API round-tripov, Jozef nahlásil "dosť dlho to trvá" pri manuálnom behu z editora. Nahradené `driveApiTrashFiles`/`driveApiVytvorShortcuty` — zbiera sa najprv zoznam ID/položiek na spracovanie (čisto v pamäti, žiadne Drive volanie), potom sa všetko naraz pošle paralelne cez `UrlFetchApp.fetchAll` (rozdelené na dávky po 50 cez `chunkArray`, kvôli opatrnosti pri nepotvrdenom limite veľkosti jedného `fetchAll` volania) — rovnaký princíp ako `driveApiVytvorPriecinky`/`skopirujStromPriecinkovParalelne` pri vytváraní projektového priečinka (Drive API paralelizmus toleruje bez problému, na rozdiel od Caflou). Caflou fetch projektov (paginovaný) **ostáva sekvenčný** - Caflou stránkovaný `/projects` endpoint netoleruje súbežné volania (rovnaká zdokumentovaná gotcha ako pri `/tasks`), navyše je to len pár stránok, nie bottleneck. Overené Node simuláciou (123 fiktívnych položiek, 3 dávky po chunkovaní, poradie výsledkov 1:1 so vstupom zachované) - **skutočný čas behu na reálnom Drive nebol pri tejto oprave znova zmeraný**, len logika/poradie.
- **Netreba redeploy** — `syncFazy` nie je `doPost` akcia, bežná gotcha o redeployi pri zmene webapp endpointu sa netýka (rovnako ako `sledujMaily`/`sledujKomentare`/`sledujPrilohy`). **Treba ale** (1) nahradiť celý obsah Apps Script editora aktuálnym `Code.gs` (Ctrl+A → paste, rovnaký vzor ako pri iných triggeroch) a (2) ručne nastaviť nový time-driven trigger (Triggers → Add Trigger → `syncFazy` → Time-driven → Hour timer → Every hour).
- **Pôvodný `sync-fazy.ps1` a desktop skratka `Sync Fazy.lnk` ostávajú v repe/na počítači nedotknuté** (zámerne nezmazané, rovnaká opatrnosť ako pri iných "vyradených" nástrojoch v tomto repe) — po nastavení triggeru sú redundantné, Jozef ich môže ďalej nepoužívať, netreba nič aktívne odstraňovať.
- **Gotcha — mazanie starých skratiek bežalo PRED Caflou fetchom, pri zlyhaní zostali priečinky prázdne (2026-11-05, Jozef nahlásil "skratky k projektom mi zmizli"):** pôvodné poradie bolo zmazať všetko v 8 fázových priečinkoch HNEĎ na začiatku funkcie, až potom fetchnúť projekty z Caflou (paginované, viacero sekvenčných HTTP volaní) a vytvoriť nové skratky. Caflou `/projects` endpoint vie na niektorej stránke zlyhať/vrátiť chybu (rate limit, timeout — rovnaký zdokumentovaný problém ako pri `/tasks`/`/comments`) a kód to nekontroloval vôbec (žiadny `d.error` check) — pri takom zlyhaní cyklus len potichu skončil s nekompletným (alebo prázdnym) zoznamom projektov, ale staré skratky už boli preč. Pri hodinovom triggeri stačí jeden nevydarený beh a skratky zostanú chýbať až do ďalšieho úspešného behu o hodinu — presne sedí s nahláseným príznakom. **Oprava:** poradie prehodené — Caflou fetch (s explicitným `d.error` checkom, pri chybe funkcia skončí cez `return` bez toho, aby sa čohokoľvek v `_Fazy` dotkla) a zostavenie kompletného zoznamu `naVytvorenie` beží **prvé**; mazanie starých skratiek (`driveApiTrashFiles`) sa presunulo až **za** to, tesne pred `driveApiVytvorShortcuty`. Pridaná aj poistka `if (!projekty.length) return;` (podozrivo prázdna odpoveď = niečo je zle, nerobiť nič). Vyžaduje rovnaký redeploy postup ako vyššie (nahradiť celý editor + nič iné). **Neoverené naostro** (len syntax-check) — ak sa "skratky zmizli" zopakuje aj po tejto oprave, treba sa pozrieť na Apps Script Executions log pre `syncFazy` (aj s jeho zdokumentovanou nespoľahlivosťou/oneskorením, pozri gotcha "cache presmerovania" vyššie) a overiť, či fetch skutočne prešiel bez chyby.
- **`driveApiVytvorShortcuty`/`driveApiTrashFiles`/`chunkArray` sú pomocné funkcie, nedajú sa spustiť samostatne z editora** — potrebujú parametre (`items`/`fileIds`, `token`), ktoré pri manuálnom ▶ Run (vybraním funkcie v dropdowne) dostanú `undefined`, čo spadne na `arr.length` v `chunkArray` (`TypeError: Cannot read properties of undefined (reading 'length')`). Na ručné spustenie/test treba vždy `syncFazy()` (vstupný bod, žiadne parametre).
- **SKUTOČNÁ príčina "skratky mi zmizli" (2026-11-05, nájdené až po vyššie uvedenej oprave poradia, ktorá bola síce správna, ale riešila len vedľajší/teoretický prípad, nie skutočne nahlásený stav "už niekoľko dní nemám ani jednu"):** `driveApiTrashFiles` len presúvalo staré skratky do Koša (`PATCH trashed:true`), nikdy ich odtiaľ trvalo nemazalo. Google Drive má limit na počet skratiek smerujúcich na ten istý cieľový priečinok a **položky v Koši sa doň stále počítajú** — keďže `syncFazy` beží hodinovo a Kôš sa nikdy nevyprázdňoval, počet (aj trashnutých) skratiek na jeden cieľ sa časom vyšplhal na limit. Diagnostikované naostro cez manuálny test v Drive UI (Jozef skúsil Shift+Z na vytvorenie skratky ručne) → Google vypísalo presnú hlášku **"Tejto položke nie je možné vytvoriť žiadne ďalšie zástupce. Pokiaľ ju chcete neskôr ľahko nájsť, označte ju hviezdičkou."** — to isté sa dialo aj `syncFazy` behu, len cez API sa to prejavilo ako generické `403 Forbidden`/`"reason":"forbidden"` (zaznamenané v Apps Script Executions logu, potvrdilo že priečinky SA našli, len samotné vytvorenie skratky zlyhalo pre každý jeden projekt). Postup diagnostiky, ktorý na to viedol: 🌳 (vytváranie reálnych priečinkov, iný raw Drive API v3 POST s tým istým `ScriptApp.getOAuthToken()`) fungovalo bez problému → vylúčilo to všeobecné zlyhanie autorizácie/scope → zúžilo problém špecificky na vytváranie *skratiek* → ručný test v Drive UI to potvrdil.
  - **Oprava:** `driveApiTrashFiles` teraz robí **trvalé mazanie** (`DELETE`, nie `PATCH trashed:true`) — keďže tieto priečinky slúžia výhradne na vygenerované skratky (nič iné sem nepatrí, zdokumentované vyššie), trvalé mazanie je bezpečné.
  - **Jednorazový cleanup existujúceho backlogu — nová funkcia `vycistiStareSkratkyVTrashi()`:** bežný `syncFazy` beh toto sám nevyrieši ani po oprave vyššie — `DriveApp.getFiles()`/`folder.getFiles()` trashnuté položky nevracia, takže `syncFazy` ich nikdy "nevidí" a nezmaže, aj keď blokujú vytváranie nových. Táto funkcia (v `Code.gs`, **spustiť RUČNE RAZ** z editora po nahratí tejto verzie, nie je to trigger) nájde cez `files.list` (`q: trashed=true and mimeType='application/vnd.google-apps.shortcut'`, `corpora=drive&driveId={PROJECTS_DRIVE_ROOT_ID}`) všetky trashnuté Drive-natívne skratky **v celom zdieľanom disku "1_PROJEKTY"** a trvalo ich zmaže cez (teraz opravené) `driveApiTrashFiles`. Zámerne cielené len na `mimeType` skratky — nedotkne sa iných súborov, čo si Jozef zámerne vyhodil do Koša z iného dôvodu.
  - **Poradie krokov pri nasadení:** (1) nahradiť celý obsah Apps Script editora aktuálnym `Code.gs`, (2) spustiť `vycistiStareSkratkyVTrashi()` ručne raz (vyčistí backlog), (3) spustiť `syncFazy()` ručne raz na overenie, že sa skratky skutočne vytvoria (Logger.log by mal ukázať `vytvorené N skratiek` namiesto `vytvorené 0`). **Neoverené naostro v tejto session** (len syntax-check, diagnostika urobená cez Jozefov manuálny test a Executions log, nie priamym Drive prístupom) — treba potvrdiť po tomto postupe, že sa skratky reálne objavia v `_Fazy`.
  - **Skutočná príčina, prečo cleanup "nezabral" aj po viacerých spusteniach (2026-11-06, potvrdené priamou kontrolou cez Google Drive API, nie len z Apps Script logov):** Jozef nahlásil `vycistiStareSkratkyVTrashi()` spustenú viackrát bez efektu. Priama kontrola (`files.list` s `trashed=true and mimeType='application/vnd.google-apps.shortcut'` cez Drive konektor) potvrdila, že backlog je **oveľa väčší, než sa pôvodne čakalo** — pre JEDEN projekt (`24-033 RD-Mojžiš-BB`) existujú trashnuté skratky vznikajúce **hodinovo nepretržite od 2026-10-14** (deň prvého nasadenia `syncFazy` triggeru) **až do cca 2026-11-05**, kedy zabrala oprava na trvalé mazanie (potvrdené: žiadny trashnutý shortcut v celom disku nemá `createdTime` po `2026-11-05T12:00:00Z` — hodinový trigger od tej chvíle už naozaj trvalo maže, nepribúda nič nové). To je ~3 týždne × 24 behov ≈ 470+ trashnutých skratiek **na jeden cieľový priečinok**, pri ~90 projektoch rádovo **desaťtisíce** položiek v Koši naraz naprieč celým zdieľaným diskom — presne sedí s číslom „37700", ktoré Jozef videl priamo v Drive UI Koši (pôvodná obava, že väčšina z toho sú nesúvisiace zálohové súbory, sa nepotvrdila — drvivá väčšina je skutočne tento backlog skratiek).
  - **Skutočný bug v `vycistiStareSkratkyVTrashi()` — tichý timeout, nie logická chyba:** funkcia nemala žiadny časový rozpočet — pri desaťtisícoch položiek (zoznam cez `files.list` pageSize=1000 opakovane + mazanie po dávkach 50 cez `fetchAll`) ľahko prekročí Apps Script time limit (6 min free / 30 min Workspace) **uprostred cyklu**. Pri prekročení limitu Apps Script exekúciu **tvrdo zabije bez výjimky a bez posledného `Logger.log` riadku** — vyzeralo to teda ako "nič sa nestalo" (žiadna chybová hláška), hoci časť sa reálne medzitým zmazala. Keďže funkcia vždy znova vypýta čerstvý zoznam (nespolieha sa na predchádzajúci stav), opakované spúšťanie by teoreticky robilo kumulatívny pokrok — v praxi to ale nebolo vidno, lebo žiadny priebežný log neukazoval, že sa niečo deje, a pri object objeme (desaťtisíce) mohol byť pokrok za jeden 4-6 min beh len zlomok celku.
  - **Oprava (2026-11-06, neoverené naostro v tejto session — vyžaduje redeploy):** `vycistiStareSkratkyVTrashi()` má teraz **časový rozpočet 4.5 minúty** (bezpečná rezerva pod 6-min limitom) — pri jeho prekročení (počas vypisovania zoznamu alebo počas mazania) sa funkcia **čisto preruší s jasným `Logger.log`** namiesto tichého zabitia, plus priebežný log každých 2000 zmazaných.
  - **Samo-reťazenie (2026-11-06, ešte ten istý deň, Jozef: "nedá sa to jednoduchšie" — opakované ručné spúšťanie 5-15× bolo únavné):** pri desaťtisícoch položiek by Jozef musel funkciu spustiť ručne mnohokrát za sebou. Teraz si funkcia na konci **sama naplánuje jednorazový time-driven trigger o 1 minútu** (`ScriptApp.newTrigger(...).timeBased().after(60000).create()`), ktorý ju znova zavolá — pokiaľ zoznam nebol kompletný alebo mazanie bolo prerušené časovým limitom. Na začiatku vždy najprv zmaže akýkoľvek predošlý vlastný trigger (`ScriptApp.getProjectTriggers()` filter na `getHandlerFunction() === 'vycistiStareSkratkyVTrashi'`) — chráni to pred dvoma súbežnými reťazcami, ak by ju Jozef medzitým ešte raz spustil ručne. Keď je Kôš konečne čistý (`zoznamKompletny && !prerusene`), zaloguje `HOTOVO` a **žiadny trigger už nenaplánuje** — reťazenie sa sama zastaví. **Jozef teda potrebuje spustiť funkciu len RAZ** z editora, zvyšok dobehne sám na pozadí (treba len počkať, kontrolovať cez Apps Script → Triggers/Executions, či tam ešte visí trigger, alebo sa vrátiť neskôr a pozrieť Executions log na `HOTOVO`).
  - Vyžaduje rovnaký redeploy postup ako vyššie (nahradiť celý editor, spustiť raz) — až keď Executions log ukáže `HOTOVO`, má zmysel skúšať `syncFazy()`.
  - **Gotcha — samo-reťazenie potrebuje nový OAuth scope (2026-11-06):** `ScriptApp.getProjectTriggers()`/`ScriptApp.newTrigger()` vyžaduje scope `https://www.googleapis.com/auth/script.scriptapp`, ktorý projekt (manifest `appsscript.json`, udržiavaný len priamo v Apps Script editore — **nie je committed v tomto repe**) doteraz nemal — pri prvom behu Jozef dostal `Exception: Zadaná oprávnění nejsou pro volání ScriptApp.getProjectTriggers dostatečná`. **Oprava je mimo tohto repa:** v Apps Script editore ⚙ Project Settings → zaškrtnúť „Show 'appsscript.json' manifest file in editor" → v súbore doplniť do `oauthScopes` tento scope (vedľa existujúcich `mail.google.com`/`drive`/`documents`) → uložiť → znova spustiť funkciu, čo vyvolá nový OAuth consent prompt na schválenie.
  - **Skutočný dôvod, prečo počet v Koši ostával nemenný (37774) pri každom behu (2026-11-06):** `driveApiTrashFiles` posielalo DELETE požiadavky cez `UrlFetchApp.fetchAll(requests)`, ale **vôbec nekontrolovalo odpovede** — ak DELETE na niektorý súbor zlyhal (napr. 403), kód o tom nevedel a volajúci (`vycistiStareSkratkyVTrashi`) si napriek tomu pripočítal "zmazané" podľa počtu *pokusov*, nie podľa skutočného výsledku. Log tak hlásil progres ("zmazaných 2000"), hoci v Koši sa reálne nič neubralo. **Podozrenie na skutočnú príčinu zlyhania samotného DELETE** (iné než pri CREATE, kde šlo o limit na počet skratiek): trvalé zmazanie položky zo zdieľaného disku môže vyžadovať rolu **"Manager"**, nie len **"Content Manager"** — tá môže presunúť súbor do Koša, ale nie ho natrvalo vymazať/vyprázdniť Kôš, ak to admin zdieľaného disku takto nastavil.
  - **Oprava (2026-11-06):** `driveApiTrashFiles` teraz kontroluje `responseCode` každej DELETE odpovede, vracia `{zmazane, celkom, prvaChyba}` (reálny počet úspechov + ukážka prvej chyby, nie len počet odoslaných požiadaviek). `vycistiStareSkratkyVTrashi` tento výsledok používa na progres a má novú poistku: ak sa skúsilo zmazať aspoň jeden súbor a **ani jeden sa reálne nezmazal** (`zmazane===0`), funkcia sa **zastaví a zaloguje presnú chybu z Drive API** namiesto toho, aby sa ticho reťazila dookola navždy na tej istej zlyhávajúcej akcii. Pri čiastočnom zlyhaní (niektoré prejdú, niektoré nie) sa prvá chyba pripojí do bežného progres-logu.
  - **Potvrdené naostro (2026-11-06):** po tejto oprave prvý skutočný beh ukázal `404 "File not found"` (nie 403) na konkrétnom ID. Priama kontrola cez Drive konektor potvrdila, že súbor **reálne existuje** (trashnutá skratka, platný parent) — 404 bol teda zamaskovaný prejav zamietnutia prístupu (Google Drive API bežne vracia 404 namiesto 403 pri akcii, na ktorú konajúci účet nemá právo, aby nepriznal ani existenciu položky). **Priamy dôkaz:** ručný pokus v Drive UI (Kôš → "Natrvalo vymazať" na danej skratke) bol **nedostupný/zlyhal** — potvrdzuje, že ide o skutočné obmedzenie role na zdieľanom disku, nie o bug v kóde ani o API quirk.
  - **Skutočná oprava — vyhnúť sa potrebe trvalého mazania úplne (2026-11-06):** keďže limit Google Drive je **na cieľový priečinok** (koľko skratiek naň ukazuje, počítajúc aj trashnuté), nie na priečinok kde skratka leží, presun/premenovanie `_Fazy` by nepomohlo — treba sa vyhnúť *vytváraniu ďalšej* skratky na cieľ, ktorý už nejakú má. `syncFazy` je prepísaná: namiesto "zmaž všetko a vytvor všetko znova" teraz pre každý cieľ (projektový priečinok) najprv `driveApiNajdiVsetkyShortcutyPodlaTarget` nájde, či už naň **nejaká** skratka ukazuje (dvoma explicitnými dopytmi `trashed=false`/`trashed=true`, zlúčené do mapy `targetId → {id,name,trashed,parentId}`, netrashnutá má prioritu) — ak áno, tá existujúca sa len **PRESUNIE/PREMENUJE/ODTRASHNE** cez `driveApiAktualizujShortcuty` (jeden PATCH s `addParents`/`removeParents` + `{name, trashed:false}` v tele) — toto je čistý **update**, nie create ani delete, a rola, ktorá zamietla trvalé mazanie, ho bez problému dovolí (potvrdené metadátami `canMoveItemWithinDrive:true`). `driveApiVytvorShortcuty` (CREATE) sa použije **len** pre ciele, ktoré ešte nikdy žiadnu skratku nemali — tým pádom sa limit na cieľ už nikdy znova nenaplní (nehromadia sa duplicity) a staré trashnuté duplicity z obdobia pred touto opravou jednoducho ostanú navždy v Koši, nedotknuté a neprekážajúce (jedna z nich sa vždy znovupoužije).
  - **Dôsledok:** `vycistiStareSkratkyVTrashi` už nie je na kritickej ceste k fungujúcim skratkám — je to teraz len kozmetické upratovanie Koša (ak sa niekedy vyriešia práva/rola), netreba ho dobiehať/opravovať ďalej. `driveApiTrashFiles` ostáva v kóde (používa ho už len táto jednorazová funkcia).
  - **Potvrdené naostro (2026-11-06):** po nahratí opravy Jozefov reálny beh `syncFazy()` (13:05:57–13:07:26) vrátil `vytvorené 0, presunuté/aktualizované 82` — **žiadna 403/404 chyba** na cieľoch, ktoré predtým zlyhávali (všetky ciele už mali existujúcu skratku, tá sa len presunula/premenovala/odtrashla). Problém so zmiznutými/nevytvárateľnými skratkami je tým vyriešený.
  - Samostatný, nesúvisiaci problém **"priečinok nenájdený"** (zoznam ~64 starších projektov) ostáva v tom istom behu — preverené pre vzorku (`24-021`, `24-012`) priamo cez Drive konektor: priečinok pre tieto projekty reálne neexistuje/nie je nájditeľný ani podľa čísla, ani podľa názvu v `1_PROJEKTY`. Nejde o bug v regexe/kóde, len o staršie projekty, ktoré nikdy nemali založený priečinok v súčasnej konvencii — neriešené, čaká na rozhodnutie (migrovať/založiť ručne, alebo nechať tak).

**Gotcha — "Interná réžia" pseudo-projekty omylom získavali skratku na cudzí reálny projekt + nahromadené duplicity z obdobia incidentu (2026-11-11, Jozef nahlásil "réžia firma 2004 a gymnazium v Studia architektura - robia sa tam kópie, tú firmu tam ani nepotrebujeme mať"):** `syncFazy` dovtedy fetchovalo z Caflou aj projekty typu **"Interná réžia"** (`Firma 2024 - réžia`, `Firma 2025 - réžia`, `Firma 2026 - réžia` — rovnaké pseudo-projekty, aké Financie v `index.html` už dávno vynechávajú, `p.caflou_type !== 'Interná réžia'`). Ich `order_number` je len samotný rok (napr. `"2024"`, nie formát `YY-NNN`) — `cisloNaPrefix` taký vstup nechá nezmenený, takže regex v `syncFazy` (`^2024\b`) omylom zhodol HOCIJAKÝ reálny projektový priečinok začínajúci daným rokom (naostro to bol `2024-058-Zateplenie-Gymnazium Tajovskeho, BB`) — vznikla tak druhá, zavádzajúca skratka v `Studia-Architektura` s nezmyselným názvom "2024 Firma 2024 - réžia", ktorá v skutočnosti smerovala na cudzí projekt. **Oprava:** Caflou fetch v `syncFazy` teraz vynecháva `p.project_type_name === 'Interná réžia'` rovnako ako Financie — tieto pseudo-projekty žiadnu skratku nepotrebujú.
  - **Samostatne objavené pri diagnostike, širší dopad:** priamou kontrolou cez Drive sa zistilo, že "kópie" neboli len dôsledok réžia-bugu — z obdobia incidentu s mazaním skratiek (2026-11-05/06, pozri gotchy vyššie pri `driveApiTrashFiles`/`driveApiNajdiVsetkyShortcutyPodlaTarget`) ostalo aktívnych (netrashnutých) až ~10 duplicitných skratiek na jeden cieľ aj pre bežné, správne namapované projekty (napr. práve gymnázium) — `syncFazy` pred nasadením dedup logiky (2026-11-06 13:05) pri zlyhanom mazaní starých skratiek vytváral každú hodinu NOVÚ namiesto aktualizácie existujúcej.
  - **Jednorazová čistiaca funkcia `vycistiDuplicitneSkratky()`** (`Code.gs`, **spustiť RUČNE RAZ** z editora po nahratí tejto verzie, nie je to trigger): prejde všetky FAZY_PRIECINKY podpriečinky v `_Fazy`, v každom (1) natrvalo zmaže **všetky** skratky, ktorých názov obsahuje "réžia"/"rezia" (bez výjimky — nielen duplicitné, tieto tam nemajú čo robiť vôbec), (2) zvyšné skratky zoskupí podľa `shortcutDetails.targetId` a z každej skupiny s >1 aktívnou skratkou ponechá najnovšie upravenú, zvyšok natrvalo zmaže (`driveApiTrashFiles`, reálny DELETE, nie presun do Koša). Overené logikou na syntetických dátach presne podľa reálne nájdeného stavu (3 réžia skratky bez výjimky zmazané, zo skupiny 3 duplicitných gymnázium-skratiek ostala len najnovšia, nedotknutý projekt bez duplicít ostal nezmenený) — **samotné mazanie na reálnom Drive nebolo pri tejto zmene vykonané** (vyžaduje Jozefov redeploy, kód bol len syntax-checknutý).
  - **Poradie krokov pri nasadení:** (1) nahradiť celý obsah Apps Script editora aktuálnym `Code.gs`, (2) spustiť `vycistiDuplicitneSkratky()` ručne raz (vyčistí réžia-duplicity aj staré kópie), (3) spustiť `syncFazy()` ručne raz na overenie, že réžia skratky už znova nevznikajú.

Project folders are named `2024-021-NazovProjektu` (4-digit year), Caflou uses `24-021` (2-digit) — both the old script and the new trigger handle this conversion the same way (`cisloNaPrefix`).

### gml2dxf.html (2026-12-02)

**Cieľ (Jozef):** previesť `.gml` súbory parciel (zdroj: `3_Kniznice/__POSTUPY/Kataster/...`, per katastrálne územie, napr. `800015.gml`) na `.dxf` s hranicami parciel a popismi parcelných čísel, aby sa dali otvoriť priamo v AutoCADe. **Čisto klientská stránka, bez Supabase/Caflou/Apps Script backendu** — len `DOMParser` + `proj4` (CDN, `proj4@2.23.0`), žiadna nová Supabase tabuľka ani Apps Script akcia.

**Zdrojový formát (overené naostro na reálnych súboroch z `3_Kniznice/__POSTUPY/Kataster/parcely KN-C BB kraj/`):** INSPIRE `cp:CadastralParcel` (`http://inspire.ec.europa.eu/schemas/cp/4.0`), súradnice v **EPSG:4258** (ETRS89, zemepisné stupne), poradie os v `gml:posList` je **(lat, lon)** — treba otočiť na `[lon,lat]` pre `proj4`. Parcelné číslo je `cp:label`; `cp:geometry` je `gml:Surface > gml:patches > gml:PolygonPatch > gml:exterior/gml:interior > gml:LinearRing > gml:posList` — diery (`gml:interior`) sa reálne vyskytujú (overené: 65 dier v jednom testovacom súbore s 1747 parcelami), kreslia sa ako ďalší uzavretý polygón na tej istej vrstve (žiadne skutočné "donut" vyplnenie, len obrysová čiara). Parser je zámerne generický (hľadá `gml:exterior`/`gml:interior`/`gml:LinearRing` kdekoľvek v geometrii, nie pevnú cestu `Surface>patches>PolygonPatch`) — v súbore sa mimochodom vyskytuje aj `gml:MultiSurface`/`gml:Polygon`, ale to patrí k inej feature (`cp:CadastralZoning`, hranica celého katastrálneho územia), nie k `cp:CadastralParcel`, a parser ju ignoruje (iteruje striktne len `cp:CadastralParcel` elementy).

**Prevod súradníc WGS84/ETRS89 → S-JTSK (Krovak, EPSG:5514) — 7-parametrový Bursa-Wolf, nie presná mriežka:**
```javascript
proj4.defs('SJTSK', '+proj=krovak +lat_0=49.5 +lon_0=24.8333333333333 +alpha=30.2881397527778 +k=0.9999 +x_0=0 +y_0=0 +ellps=bessel +towgs84=570.8,85.7,462.8,4.998,1.587,5.261,3.56 +units=m +no_defs');
```
- **Overené naostro (2026-12-02)** porovnaním proti `pyproj`/PROJ s plnou presnou transformačnou mriežkou (nainštalované ad-hoc cez `pip install pyproj`, nie súčasť repa) na 7 bodoch rozptýlených po celom Slovensku (Bratislava, Banská Bystrica, Košice, Poprad, Snina...) — **odchýlka konzistentne ~1–2 m** naprieč celou krajinou. Dosť presné na situačný/koordinačný výkres a orientáciu v teréne, **NIE na geodetické vytyčovanie** (na to treba presnú transformáciu s mriežkou JTSK/03, ktorú ÚGKK nezverejňuje ako jednoduchý vzorec — vyžadovalo by bundlovanie binárnej NTv2 mriežky, čo je mimo rozsahu tohto nástroja).
- **Gotcha pri výbere parametrov — viacero rôznych sád `towgs84` kolovalo vo verejných zdrojoch (epsg.io/proj4js), väčšina dávala chybu ~100–120 m:** skúšané sady `589,76,480,0,0,0,0` (priamo z `epsg.io/5514.proj4`, len 3-parametrový posun) a `558.7,68.8,452.2,-8.025,-4.105,-4.295,5.74` (z iného zdroja, nesprávne znamienka rotácií pre "position vector" konvenciu `proj4`) obe dávali chybu **~100–120 m** oproti `pyproj`. Až `570.8,85.7,462.8,4.998,1.587,5.261,3.56` (plný 7-parametrový Bursa-Wolf so správnymi znamienkami) dal zhodu ~1–2 m. **Poučenie: pri prevzatí `towgs84`/Bursa-Wolf parametrov z webu vždy over proti nezávislému zdroju (napr. `pyproj`) na viacerých bodoch** — nesprávne znamienko rotácie sa na mape "javí rozumne" (bod skončí v správnom regióne Slovenska), chyba sa prejaví len ako systematický posun o desiatky–stovky metrov, ktorý sa pri letmej vizuálnej kontrole nemusí vôbec všimnúť.
- Výstup `proj4('WGS84','SJTSK').forward([lon,lat])` dáva priamo **záporné** hodnoty (napr. E≈-403000, N≈-1258000 pre okolie Banskej Bystrice) — presne zodpovedá klasickej slovenskej/českej konvencii S-JTSK súradníc tak, ako sa reálne zobrazujú v geodetických podkladoch a AutoCADe (žiadne ďalšie prehodenie osí/znamienka netreba, výstup sa priamo mapuje na DXF X,Y).

**DXF výstup — formát R12 (AC1009), zámerne najjednoduchší a najkompatibilnejší:** `POLYLINE`+`VERTEX`+`SEQEND` (nie `LWPOLYLINE`, ktorý existuje až od R14/2000 — R12 otvorí aj najstarší AutoCAD), `TEXT` pre popisy. Dve vrstvy: `PARCELY` (farba 3, zelená, hranice) a `PARCELY_POPIS` (farba 2, žltá, popisy). Minimálne sekcie `HEADER`/`TABLES`(`LTYPE`+`LAYER`+`STYLE`)/`ENTITIES`/`EOF` — žiadne `BLOCKS`/`CLASSES`/`OBJECTS` (nepovinné pre R12, bežne vynechávané aj inými DXF writerami). `$EXTMIN`/`$EXTMAX` z bounding boxu, `$INSUNITS` = 6 (metre) pre S-JTSK, 0 (bezrozmerné) pre WGS84 passthrough režim.

**UI:** drag&drop/file picker (viac `.gml` naraz, zlúčia sa do jedného DXF), voľba súradnicového systému (S-JTSK default / "bez prevodu" WGS84 stupne na kontrolu), výška popisu (m), voliteľný textový filter na podreťazec parcelného čísla (napr. `2309` nájde `2309/1`, `2309/2`, `2309/6`...), živý SVG náhľad (hranice + popisy, limit 6000 parciel kvôli výkonu vykresľovania — nad tým sa DXF aj tak vygeneruje celý, len bez náhľadu), súhrn (počet parciel/hraníc/bounding box/CRS), tlačidlo stiahnutia.

**Overené naostro (2026-12-02), end-to-end, cez `jsdom` (nie skutočný prehliadač — Chrome DevTools/Puppeteer neboli v danej session k dispozícii):** `jsdom` s `runScripts:'dangerously', resources:'usable'` reálne vykonal celú stránku vrátane načítania `proj4` z CDN cez sieť; testované na reálnych `.gml` z `Kataster/parcely KN-C BB kraj/`:
- 1 súbor (`800015.gml`, 1747 parciel) → presne 1747 `TEXT` + 1812 `POLYLINE` (1747 vonkajších + 65 dier, zhoda s počtom `gml:interior` v zdroji) + 39884 `VERTEX`, `$EXTMIN`/`$EXTMAX` v S-JTSK zodpovedajúce reálnej lokalite (BB okolie).
- Zlúčenie 2 súborov (`800015.gml`+`800040.gml`, 1747+1062) → presne 2809 parciel; opätovné pridanie už vybraného súboru sa ignoruje (bez duplicity); `removeFile()` korektne prepočíta súhrn na zostávajúce súbory.
- Filter `"2309"` → presne 4 parcely (`2309/1`, `2309/2`, `2309/3`, `2309/6`), správne `TEXT` popisy.
- Prepnutie na "bez prevodu" (WGS84) → vrátené súradnice zodpovedajú pôvodným stupňom (19.37, 48.48 — nie S-JTSK metre), `$INSUNITS`=0.
- Prvý `TEXT`/`VERTEX` bod po prevode do S-JTSK (~-403262, -1257624) sa zhoduje (do ~2 m) s nezávisle vypočítanou `pyproj` hodnotou pre presne ten istý zdrojový bod — priamy dôkaz, že reťazec parser → reprojekcia → DXF zápis je správny, nielen izolovaná matematika.
- SVG náhľad bez `NaN` hodnôt, počet `<polygon>`/`<text>` elementov zodpovedá počtu hraníc/popisov.

**Nav:** `<a href="gml2dxf.html" class="mnav-a">GML &rarr; DXF</a>` pridané do `module-nav` v `index.html`, `ponuky.html`, `suhrn.html`, `planovanie.html` (rovnaký vzor ako ostatné nástroje — `harmonogram.html` zámerne vynechané, je to vyradený nástroj).

**Mimo rozsahu / neriešené:** presná (cm-presná) transformácia s mriežkou JTSK/03 (vyžadovala by binárnu NTv2 mriežku, nie je to jednoduchý vzorec); automatické stiahnutie `.gml` priamo z Drive (appka len prijíma lokálne vybrané/pretiahnuté súbory — súbory sú na `3_Kniznice`, mimo `PROJECTS_DRIVE_ROOT_ID`, takže sa to nehodí do existujúceho Apps Script `findProjektFolder` vzoru); reálny render v AutoCADe/skutočnom prehliadači (len `jsdom` + logická kontrola DXF obsahu, nie vizuálne porovnanie v AutoCADe samotnom).

### suhrn.html

Generátor správ — vytvára dva stavebné dokumenty cez Google Apps Script + Gemini:
- **A – Zoznam dokumentácie**: zoznam PDF súborov z Drive priečinka, zoskupené podľa profesie, tech správa (`TS_*.pdf`) vždy prvá, výkresy numericky zoradené
- **B – Súhrnná správa**: 9-kapitolový dokument generovaný Gemini z obsahu tech správ

Dostupný z `index.html` tlačidlom `📄 A,B` na každom projekte (otvára sa v novom tabe).

**URL parametre (z index.html A,B tlačidla):**
```
suhrn.html?cislo=26-014&nazov=NazovProjektu&faza=Projekcia&podfaza=Projekt+stavby
           &caflouid=12345&taskids=111,222,333
```
- `cislo` → `projectKey` (Caflou `order_number`) — kľúč pre Supabase
- `caflouid` — Caflou numerické ID projektu (`p.caflou_id` = `p.id` z Caflou API, nastavené v `parseCaflouProject`)
- `taskids` — záložné task IDs; primárne sa taskIds fetchujú priamo z Caflou (`/projects/{caflouid}`)

**Kľúčové globálne premenné:**
```javascript
let projectKey = '';     // Caflou order_number – kľúč pre Supabase (suhrn_folder)
let projectTaskIds = []; // záložné task IDs z URL
```

**Postup (4 kroky v UI):**
1. **Identifikačné údaje** — vyhľadanie projektu v Caflou (alebo prefill z URL), stupeň, číslo stavby, názov, stavebník, miesto, parcely, LV, dátum, náklady, charakter. Tlačidlo **Načítať z TS_ASR** → Apps Script `extractMetadata` → Gemini prečíta tech správu ASR a vyplní polia automaticky
2. **Zodpovední projektanti** — tabuľka (rola, meno/adresa, reg. číslo). Tlačidlo **Načítať z projektu** → `loadProjektantiFromProject()` → ak sú `taskids` v URL, ide cez `loadProjektantiFromTaskIds` (Supabase only); inak `loadProjektantiFromCaflou` (vyžaduje Caflou API)
3. **Projektový priečinok na Drive** — URL priečinka stupňa (napr. `DSP/`). Ukladá sa do Supabase `suhrn_folder` podľa `projectKey`. Načíta sa automaticky pri otvorení projektu
4. **Generovať** — tlačidlá A a B → Apps Script `generateZoznam` / `generateSuhrn`

**Caflou API v `suhrn.html`** — musí používať `Authorization: Bearer` header (nie `api-key` — Caflou blokuje `api-key` cez CORS preflight).

**`loadProjektantiFromProject(silent)`:**
- Ak URL obsahuje `taskids` → `loadProjektantiFromTaskIds(taskIds)` — pýta sa len Supabase, bez Caflou
- Inak → `loadProjektantiFromCaflou(silent)` — potrebuje Caflou API

**`loadProjektantiFromTaskIds(taskIds)`** — Supabase only, žiadny fallback na Caflou

**`loadProjektantiFromCaflou(silent)`:**
1. Fetchne projekt z Caflou (`/projects/{caflouid}`) → task_ids
2. Fetchne `task_specialists` zo Supabase pre tieto task_ids
3. Fetchne všetky Caflou úlohy (paginated), filtruje ext + patriace projektu
4. Fetchne `specialists` zo Supabase podľa specialist_id → dostane meno, profesiu, reg
5. Priorita mena špecialistu: `task_specialists` → `extSpecOverride` (localStorage)
6. Deduplikuje podľa `meno+profesia`, vynechá riadky bez mena

**Supabase tabuľky (suhrn.html):**
- `suhrn_folder (id uuid, cislo text unique, folder_url text, updated_at timestamptz)` — URL priečinka per projekt (`projectKey`)
- `suhrn_projektanti (id uuid, cislo text unique, data jsonb)` — uložený zoznam projektantov (tlačidlo 💾)

**`callScript(action, payload)`** — volá Apps Script bez `Content-Type` header (inak CORS preflight zlyhá). Payload je `{action, ...payload}`, serializovaný ako string v body.

**Tech správy — konvencia názvov:** `TS_<SKRATKA>.pdf` (napr. `TS_ASR.pdf`, `TS_STR.pdf`). Detekuje `isTechReport(name)`: `name.toUpperCase().startsWith('TS_')`.

**Nav:** `<a href="suhrn.html" class="mnav-a">Správy</a>` — v `index.html` aj `ponuky.html`.

**Nedokončené / TODO:**
- Otestovať kompletný flow generovania A+B po nasadení novej verzie Apps Script s `extractMetadata` + `generateZoznam` + `generateSuhrn`
- Overiť `loadProjektantiFromTaskIds` — závisí od `task_specialists` v Supabase; ak projekt nemá priradených profesistov cez ponuky.html, tabuľka bude prázdna a funkcia zobrazí "Nenašli sa priradení profesisti"
- GitHub Pages CDN: po push počkať 2-5 min + Ctrl+Shift+R; ak stále stará verzia → F12 → Application → Clear site data

### caflou.env (gitignored)

Contains `CAFLOU_API_KEY` and `CAFLOU_ACCOUNT_ID`. Never commit this file.

---

## Caflou výdavok pri schválení ponuky (HOTOVO, potvrdené 2026-09-11)

**Cieľ:** Pri `selectWinner` v `ponuky.html` automaticky:
1. Priradiť vybraného profesionista k externej úlohe v Caflou (už funguje cez `task_specialists`)
2. Vytvoriť výdavok (náklad) v Caflou napojený na danú úlohu a dodávateľa (= externistu)

**Plán implementácie (4 kroky):**

**Krok 1 — Zistiť Caflou API endpoint pre výdavky (BLOKUJE OSTATNÉ)**
- Treba zachytiť network request (F12 → Network) pri manuálnom vytvorení výdavku v Caflou
- Hľadať `POST` na `/costs`, `/expenses`, `/project-costs` alebo podobné
- Zaznamenať: URL endpoint, štruktúru payloadu (project_id, task_id, amount, company_id, ...)
- Caflou firmy/dodávatelia = existujúce záznamy; treba zistiť aj endpoint pre ich zoznam (napr. `/contacts`, `/companies`)

**Krok 1 — VYRIEŠENÉ (2026-07-03):**

Caflou nazýva výdavky **"transfers"**. Interný web formulár (`https://app.caflou.cz/tornyos/projects/{id}/transfers`, `POST /tornyos/transfers`, param namespace `transfer[...]`) je viazaný na session+CSRF a **nepoužíva sa** — namiesto neho existuje riadny JSON REST resource v tej istej `/api/v1/...` API ako zvyšok integrácie:

- **`GET https://app.caflou.com/api/v1/{account_id}/transfers?project_id={id}&per=N`** — vracia štandardnú stránkovanú štruktúru (`results: [...]`), ale **`project_id` filter sa (rovnako ako pri `/tasks` a `/comments`) ignoruje server-side** (2026-07-14 overené: rôzne `project_id` hodnoty vrátili identický prvý záznam aj identické `total_results`) — treba fetchnúť všetky stránky (`per=100`, cca 15 strán pri ~1500 transferoch) a filtrovať `project_id` klientsky, rovnaký vzor ako `caflou_task_ids` pri taskoch. Pôvodná poznámka „overené, funguje" sa týkala len POST, nie GET filtra.
- Polia záznamu: `id, kind ("expense"), date (YYYY-MM-DD), payment_date, name, value, vat_value, real_value, currency ("EUR"), exchange_rate, user_id, invoiced, done, inactive, description, reference_number, company_id, project_id, task_id, source_id, category_id, repeatable, tags, trash, created_at, url, api_url`
- `company_id` aj `task_id` môžu byť `null` (voliteľné)
**POST (vytvorenie) OTESTOVANÉ 2026-07-03 — funguje, testovací záznam bol hneď zmazaný:**

```javascript
fetch(`https://app.caflou.com/api/v1/${cfg.caflou_id}/transfers`, {
  method: 'POST',
  headers: { Authorization: `Bearer ${cfg.caflou_key}`, 'Content-Type': 'application/json' },
  body: JSON.stringify({ transfer: {
    kind: 'expense',
    project_id: 533235,
    task_id: null,          // voliteľné
    company_id: 1375565,    // POVINNÉ zadať explicitne, inak Caflou defaultne priradí KLIENTA projektu (zlé!)
    category_id: null,      // voliteľné, zoznam kategórií zatiaľ nezistený
    name: '...',
    value: 123.45,
    currency: 'EUR',
    date: '2026-07-03',     // POVINNÉ (YYYY-MM-DD) — bez neho 422 "Datum splatnosti je povinná položka"
    description: '...'
  }})
})
```

- Telo je **nested pod `transfer:`**, presne ako `{ task: {...} }` pri task PATCH — potvrdzuje vzor zvyšku appky
- Jediné povinné pole pri POST je `date`; všetko ostatné je voliteľné
- **Kritické:** ak sa nepošle `company_id`, Caflou ho automaticky doplní na **klienta projektu**, nie na dodávateľa — treba ho VŽDY explicitne nastaviť na Caflou company_id externistu
- Mazanie: `DELETE /api/v1/{account_id}/transfers/{id}` → `200 {"id": ...}`, overené že záznam potom vracia 404
- `category_id` — zoznam kategórií nákladov zatiaľ nezistený (asi `GET /api/v1/{account}/elements?type=...`, analogicky k `elements?type=ProjectStatus` z network logu). Nie je povinné, netreba pre MVP.

**Krok 2 — HOTOVO (2026-07-03):**
- Caflou firmy = `GET /api/v1/{account}/companies` (336 záznamov), podporuje `filter[search]=` pre live search (rovnaký vzor ako project search)
- SQL migrácia `supabase/caflou-company-setup.sql` — `alter table specialists add column if not exists caflou_company_id bigint;` — **treba spustiť ručne v Supabase SQL Editore**
- `ponuky.html`: v modali profesistu (`#modalSpec`) pribudlo pole "Caflou firma (pre výdavky)" s live-search dropdownom (`searchCaflouCompanies`, `selectCaflouCompany`, debounce 300ms) — rovnaký `.suggest-box` vzor ako pri Caflou projekte
- `openSpecModal` pri edite dotiahne názov firmy cez `GET /api/v1/{account}/companies/{id}` (id je uložené, meno sa nezrkadlí v Supabase)
- `saveSpec()` ukladá `caflou_company_id` (parseInt alebo null)
- Mimochodom opravené: `specialists` select v `loadAll()` nemal `reg` ani teraz pridaný `caflou_company_id` v zozname stĺpcov — bez toho by sa pri opätovnom otvorení edit modálu vždy zobrazovalo prázdne pole reg. čísla
- Pole v UI funguje (potvrdené Jozefom); manuálna zhoda cez `ponuky.html` funguje
- **Hromadné priradenie (2026-07-03):** skúšal som to najprv dorobiť externým Node skriptom cez Supabase REST s anon key — skript nahlásil úspech, ale nič sa reálne neuložilo (RLS na `specialists` očividne blokuje zápis mimo prihlásenej session, anon key na čítanie stačí, na zápis nie). Namiesto toho pribudlo tlačidlo **"🔗 Auto-priradiť Caflou firmy"** v záložke Profesisti (`autoAssignCaflouCompanies`, `normCompanyName`, `fetchAllCaflou` v `ponuky.html`) — beží v prihlásenom prehliadači, takže zápis prejde cez RLS. Zhoda v poradí: e-mail profesistu ↔ Caflou kontakt → jeho `company_id`; presná zhoda normalizovaného názvu firmy; meno profesistu ↔ Caflou kontakt (meno) → `company_id`. Pri teste na 60 profesistoch: 41 cez e-mail, 1 cez meno, 16 bez zhody (firmy v Caflou vôbec neexistujú — overené live-search)

**Krok 3 — HOTOVO (2026-07-03):**
- Suma = `Object.values(qt.prices).reduce((a,b) => a + (Number(b)||0), 0)` — súčet všetkých fáz v `quotes.prices` pre víťaznú invitation

**Krok 4 — HOTOVO (2026-07-03, opravené 2026-07-03):**
- `createCaflouExpense(taskId, companyId, amount, description)` v `ponuky.html` — najprv `GET /tasks/{taskId}` na zistenie `project_id`, potom `POST /transfers` s `{transfer: {kind:'expense', project_id, task_id, company_id, name, value, currency:'EUR', date: dnes}}`
- Volané v `selectWinner` po existujúcej task_specialists/closed logike — **nie úplne fire-and-forget ako pôvodne plánované**: beží asynchrónne bez blokovania UI, ale výsledok sa hlási cez toast (úspech aj neúspech), keďže ide o finančné dáta a tichý fail by bol zavádzajúci
- Ak profesista nemá `caflou_company_id`, výdavok sa nevytvorí a zobrazí sa upozornenie namiesto tichého no-op
- **OPRAVA:** pôvodne sa sčítali všetky fázy z `quotes.prices` do jedného výdavku — nesprávne, Jozef to zachytil pri prvom teste. Teraz sa **pre každú fázu v `prices` vytvára samostatný `transfer`** (`description` obsahuje aj názov fázy), volané sekvenčne v cykle
- **ID výdavkov sa ukladá**: `quotes.caflou_transfer_ids` (jsonb mapa `{faza: transfer_id}`, nie `caflou_transfer_id` bigint ako pôvodne — ten je teraz nepoužívaný pozostatok). SQL `supabase/caflou-transfer-id-setup.sql` — treba spustiť ručne. **Zámerne sa zatiaľ nepoužíva na nič ďalšie** — `cancelWinner` transfer nezmaže, len máme ID pripravené na budúce použitie. Rozhodnuté s Jozefom: túto medzeru zatiaľ neriešiť.

**Stav:** Kroky 1-4 implementované, **živo otestované a potvrdené Jozefom (2026-09-11)** — celý flow (výber víťaza → vznik výdavku v Caflou) funguje.

---

## ROZPRACOVANÉ: Nová štruktúra projektového priečinka

**Kontext:** Súčasná štruktúra v `H:\Spoločné disky\1_PROJEKTY\YYYY-NNN-Nazov\` má fázu ako základ a profesie vnútri (`3-PS/ASR`, `3-PS/statika`...). To fragmentuje prácu jednej profesie naprieč fázami (DUR→PS→RP) a mieša "naše" a "zdieľané s profesistom" súbory v jednom priečinku (starý `profesistom` priečinok). Rieši sa od základu, nie len doladenie.

**Finálny koncept** (zatiaľ len návrh — **nič sa v existujúcich priečinkoch nemenilo**, žiadna migrácia neprebehla):

```
YYYY-NNN-Nazov/
├── 0-PODKLADY/                    spoločné vstupy (klient, geodet) — pred rozdelením na profesie
│   └── geo/ foto/ inz-siete/
├── PROFESIE/                      základ = profesia (aj architekt), fáza vnútri — platí od Štúdie po koniec
│   ├── ARCHITEKT/
│   │   ├── 1-STUDIA/              aktuálny súbor bez dátumu v názve + voliteľný ARCHIV/
│   │   ├── 2-DUR/
│   │   ├── 3-PS/
│   │   ├── 4-RP/
│   │   ├── 7-INZINIERING/
│   │   └── 8-PREZENTACIA/
│   ├── ASR/
│   │   ├── 3-PS/
│   │   │   ├── A-PODKLADY-NACENENIE/     zdieľané s profesistom, link = requests.folder_url
│   │   │   ├── B-PODKLADY-VYPRACOVANIE/  zdieľané, link = folder_url_work (aj ich odovzdaný výsledok sem)
│   │   │   └── C-INTERNE/                NEzdieľané — naša revízia/poznámky
│   │   ├── 4-RP/          rovnaká trojica A/B/C
│   │   └── 7-INZINIERING/ (ak profesia rieši pripomienky)
│   ├── STATIKA/  ZTI/  UK/  ELI/  EHB/  PBS/   rovnaká logika — vytvára sa len fáza, kde reálne pracujú
├── 5-ODOSLANE/                    prierezový výstup — čo odišlo klientovi/úradu, kombinuje viac profesií
├── 6-FINAL-PDF/                   finálny kombinovaný PDF balík danej fázy
└── 9-ARCHIV/                      celý projekt uzavretý
```

Top-level mimo `PROFESIE/` ostáva len to, čo nepatrí jednej disciplíne: `0-PODKLADY` (vstup), `5-ODOSLANE`/`6-FINAL-PDF` (prierezový výstup), `9-ARCHIV` (uzavretie).

**Verzovanie:** namiesto ručných dátumovaných kópií (`2026-07-01-Projekt-1.skp`, `-2.skp`...) sa má spoliehať na natívnu históriu verzií v Shared Drive (pravý klik → Spravovať verzie). Manuálny `ARCHIV/` podpriečinok len pri vedomom odložení starej verzie bokom.

**Zdieľanie s profesistami:** priečinky `A-PODKLADY-NACENENIE` a `B-PODKLADY-VYPRACOVANIE` sú presne tie dva Drive linky, ktoré `ponuky.html` ukladá do `requests.folder_url` / `folder_url_work`. To je jediné, čo profesista vidí — žiadne miešanie s internými súbormi (`C-INTERNE`).

**Otvorené body:**
- `suhrn.html` balík na odoslanie (`buildFolderTree`) dnes očakáva jeden fyzický priečinok stupňa — pri profesijnej štruktúre to neplatí. Zatiaľ sa neriešime (Jozef: "aj tak to nepoužívame, lebo to nefunguje").
- Nápad do budúcna: aplikácia/skript s AI na automatické vytváranie odkazov (shortcuts) na priečinky s PDF pri poskladaní balíka na odoslanie — nerozpracované.
- Migrácia existujúcich ~55 projektov na novú štruktúru sa zatiaľ nerieši.

**Stav:** Koncept uzavretý, čaká na rozhodnutie o migrácii a reálne nasadenie.

**Realita overená naživo (2026-08-28, projekt 2026-026):** nasadená štruktúra je jednoduchšia než pôvodný koncept vyššie — plochá, bez `PROFESIE/`/A-B-C trojice:
```
YYYY-NNN-Nazov/                    (priamy potomok Shared Drive "1_PROJEKTY", id 0AAim-BTmMDGAUk9PVA)
├── 00_RIADENIE/
├── 10_MODEL/
├── 20_KOORDINACIA/                 JEDEN spoločný priečinok pre všetky profesie naraz
│   ├── 00_PODKLADY/
│   ├── ARCHITEKTURA/  ELEKTRO/  STATIKA/  TZB/  ...
├── 30_FAZY/
├── 40_PREZENTACIA/
└── 90_ARCHIV/
```
Rozdiel oproti pôvodnému konceptu: **žiadne A/B/C rozlíšenie nacenenie/vypracovanie/interné** — celý `20_KOORDINACIA` sa zdieľa profesistom ako jeden odkaz (pozri "Dopyty" nižšie, `findKoordinaciaFolder` v Apps Scripte). `requests.folder_url` (nacenenie) a `folder_url_work` (vypracovanie) — dva samostatné odkazy — sú teda relevantné len pre **staršie/ručne vytvorené** dopyty; nové (batch, cez `index.html`) majú jeden spoločný `folder_url`.

---

## ROZPRACOVANÉ: Nacenovanie projektov (cenové ponuky, CP)

**Kontext:** Jozef chce vedieť robiť konkrétne cenové ponuky pre nové projekty na základe podkladov od klienta, zmluvných vzorov a histórie v Caflou. Zatiaľ žiadny nástroj v dashboarde, len postup + jeden rozpracovaný draft ako príklad (`podklady k CP/Navrh_CP_REVIVA.md`, gitignored priečinok — obsahuje citlivé cenové/klientske dáta).

### Zdroj historických CP v Caflou

Cenové ponuky (slovensky "CP", nie subdodávateľské dopyty z `ponuky.html`) sú v Caflou vlastný typ dokladu, nie kombinácia transfers/tasks:

- **`GET /api/v1/{account}/invoices?kind=offer&per=100`** — vráti všetky vystavené CP (2026-07-14: 83 záznamov), číslované `CP-YY-NNN`
- Štruktúra záznamu (rovnaká ako `invoices`, len `kind`/`global_kind` = `"offer"`): `text_before` (voľný HTML text — oslovenie, rozpis rozsahu prác po fázach, spôsob/termín dodania), `text_after` (platobné podmienky, poznámky, podpis), `total_cache`/`vat_cache`/`total_vat_cache`, `invoice_items` (skoro vždy prázdne — cena nie je rozpísaná po položkách, len jedna celková suma za fázu/CP), `project_id`, `to_company_id/name`
- Typický vzor platobných podmienok pri malých/stredných CP (rodinné domy, interiéry): **"50 % pred začatím fázy / 50 % po odovzdaní"**, opakuje sa per fáza
- Pri väčších/komplexnejších CP (napr. `CP-26-016`/`CP-26-015` VITA PARK, 340-350k€) je vzor prepracovanejší: bullet-list "V cene je zahrnuté" per fáza, platba **35 %/35 %/30 %** (pred začatím / po ASR / po odovzdaní), poznámky o vylúčeniach (inžinierska činnosť, geodet, IG/HG prieskum...), explicitná väzba ceny na rozsah AŠ ("ceny platia pri zachovaní rozsahu..."), podpis "Spracoval: Ing. arch. Tomáš Tornyos". **Toto je najbližší štýl. vzor pre väčšie/komplexnejšie CP.**

### Zmluvný rámec — Master_ZoD_architt_2026.docx

`podklady k CP/zmluvy o dielo/Master_ZoD_architt_2026.docx` — univerzálny vzor Zmluvy o dielo pre architektonický ateliér (verzia 2026.1, docx, treba unzipovať a čítať `word/document.xml` — Read tool neotvára `.docx` priamo). Kľúčové pre nacenovanie:

- Čl. VI: **Dielo sa realizuje v etapách**, každá etapa sa samostatne odovzdáva, schvaľuje (čl. XI, 10 prac. dní na pripomienky, inak fikcia akceptácie) aj **fakturuje** (čl. VIII) — Príloha č. 1 definuje rozsah/etapy, Príloha č. 2 cenu a platobné podmienky per etapa
- Čl. VIII: cena je pevná per etapa (pokiaľ nie je dohodnutá hodinovka), **záloha 20–30 %** pred začatím etapy, čiastková fakturácia po odovzdaní/míľnikoch, **splatnosť faktúr 14 dní**, indexácia ceny ak medzi podpisom a fakturáciou etapy uplynie >12 mesiacov
- Čl. IX: zmeny rozsahu = "Dodatočné služby", cena/rozsah/termín sa dohodne osobitne (Change Request); limit kumulatívnych zmien 30 % pôvodnej ceny
- Čl. III 3.2: bežné etapy Diela — AŠ, DÚK/ZON (DÚR), DSP/PSP, RP/DRS, tendrová dokumentácia, AD, DSVS, inžinierska činnosť, BIM — odkaz na **Sadzobník UNIKA** ako referenčný honorárový základ (3.3)

**Praktický dopad na CP:** táto zmluva už počíta s postupným zazmluvňovaním etapa po etape (Príloha č. 1 sa dá na začiatku obmedziť len na prvú etapu, ďalšie sa doplnia dodatkom) — postupné oceňovanie projektu (nižšie) nie je odchýlka od vzoru, len sa využíva táto vlastnosť zmluvy naplno.

### Honorárový benchmark — honorar.sk

`podklady k CP/orientacny vypocet so stranky honorar.pdf` (per-projekt, treba prerobiť na www.honorar.sk pre každý nový projekt) — oficiálna kalkulačka slovenského "Honorárového poriadku": vstup = **započítateľné náklady stavby** (odhad) + **honorárová zóna** (I.–V. podľa náročnosti, investor si ju spravidla určuje sám) + prípadné prirážky (modernizácia +10 %, rekonštrukcia +20 %, kultúrna pamiatka +30 %). Výstup = % z nákladov rozpísané po fázach (Prípravná 1+1 %, Návrhová 13 %, Územné konanie 15+2 %, Stavebné konanie 23+2 %, Výber zhotoviteľa 5+1 %, Realizačná-RP 28+1 %, Realizačná-spolupráca výber 1 %, Realizačná-spolupráca výstavba 6+1 %; prvé číslo = základné/projektové výkony, druhé = manažérske služby). Tento honorár pokrýva **celý multiprofesijný honorár** (architekt + subdodávané profesie dokopy, nie len architektonickú časť — čl. 3.3 Master ZoD naň odkazuje ako na "honorár za projektové práce a inžinierske činnosti").

### Rozdelenie honoráru medzi profesie (per-item cenník)

Keď treba CP rozpísať po jednotlivých profesiách (nie jedna lump suma za fázu ako VITA PARK, ale itemizovaný výkaz ako `PR 04 ORIENTACNY VYKAZ VYMER.xlsx` pri type projektu REVIVA), nemáme (zatiaľ) spoľahlivý zdroj reálnych historických cien per profesia:

- **Caflou `transfers` (výdavky) nie sú dobrý zdroj naprieč projektmi** — `project_id` filter na `GET /transfers` sa ignoruje server-side (viď oprava vyššie), treba fetchnúť všetkých ~1500 záznamov a filtrovať klientsky; navyše nové/rozbehnuté projekty (napr. VITA PARK, `project_id=576860`) môžu mať v Caflou **nula** transferov, ak sa CP ešte len rieši a subdodávatelia neboli zazmluvnení/fakturovaní
- **`ponuky.html` Supabase `quotes.prices`** (jsonb `{fáza: suma}` od skutočných profesistov) je principiálne najlepší zdroj skutočných trhových cien per profesia+fáza, ale zatiaľ nebolo preverené naprieč historickými dopytmi pri veľkom projekte podobnom REVIVA — treba doriešiť v ďalšej session, ak bude treba presnejšie čísla než hrubý odhad
- **Dočasné riešenie (draft REVIVA, 2026-07-14):** honorár.sk % súčet per fáza sa rozdelí medzi položky podľa **typických odborových pomerov** (architektúra ~38 %, statika ~14 %, TZB profesie spolu ~26 %, PO ~9 %, ostatné ~13 %) — toto sú všeobecné znalosti, **nie** dáta z Caflou/Supabase tejto firmy, treba označiť ako hrubý odhad a nechať Jozefa poopraviť podľa reálnych cien od jeho subdodávateľov

### Filozofia postupného oceňovania (Jozef, 2026-07-14, kľúčová spätná väzba)

Neoceňovať a nezazmluvňovať veľký viacfázový projekt (DÚR+DSP a ďalej) naraz vopred — pri projektoch typu nadstavba/rekonštrukcia existujúcej budovy (napr. REVIVA: nadstavba +3 podlažia = 2× pôvodné zaťaženie na existujúci skelet) reálne hrozí, že sa **prieskumy ukážu, že zámer vôbec nedáva zmysel** (doprava lokalitu nezvládne, existujúci skelet/základy neunesú nadstavbu) — vtedy je zbytočné mať vopred spočítanú a ponúknutú cenu na DÚR/DSP za stovky tisíc eur.

**Namiesto toho — postupné zadávanie po etapách, cena sa rieši len pre najbližšiu etapu:**
1. **Zásadné/vylučovacie prieskumy** — tie, ktorých negatívny výsledok môže projekt úplne zastaviť (pri REVIVA: diagnostika nosných konštrukcií, dopravno-kapacitné posúdenie). Cenia a zazmluvňujú sa **prvé, samostatne**.
2. **Ostatné prípravné práce** — potrebné pre DÚR/DSP, ale ich výsledok projekt zásadne neohrozí (pri REVIVA: svetlotechnika, hluková štúdia, IGP prieskum). Cenia sa tiež hneď, ale **štartujú až po vyhodnotení bodu 1**.
3. **DÚR** — cení sa (podľa honorár.sk princípov v danom čase) až po vyhodnotení 1+2, keď je jasné že zámer je realizovateľný.
4. **DSP** — cení sa až po DÚR.

Súčty za DÚR/DSP sa do CP môžu uviesť len ako **orientačný rozsah pre klienta** (aby vedel rádovo o akých číslach sa bavíme), nie ako záväzná/ponúkaná cena, kým sa k danej etape reálne nedôjde.

**Korekcia (2026-07-16):** v praxi sa Jozef pri REVIVA napokon rozhodol pre **jednu súhrnnú % cenu voči klientovi** (3 % z celkových investičných nákladov, zahŕňa predprojektovú prípravu + DÚR + DSP naraz — pozri nižšie), nie postupné oceňovanie len najbližšej etapy. **Poradie prác (zásadné prieskumy prvé) ostáva zachované operačne/pri fakturácii** (odporúčanie: fakturovať postupne v tomto poradí, aj keď je cena navonok jedno číslo) — mení sa len to, že klient dostane rovno celkový rámec, nie čakanie na cenu po každej etape. T.j. postupné oceňovanie z predchádzajúceho odseku bol pôvodný návrh/default, reálne rozhodnutie na konkrétnom projekte môže byť iné (bundled % namiesto stage-by-stage) — netreba to brať ako rigidné pravidlo, len ako jednu z možností na zváženie per projekt.

### Stanovenie predbežného investičného nákladu (vstup pre honorár.sk)

Bežné metódy na úrovni architektonickej štúdie (keď ešte nie je výkaz výmer/rozpočet):
1. **€/m³ obostavaného priestoru (OP)** — klasický rozpočtový ukazovateľ podľa typu/štandardu stavby (ÚRS/RTS tabuľky, treba aktualizovať o index cien stavebných prác)
2. **€/m² hrubej podlažnej plochy (HPP)** — dnes bežnejšie než m³; orientačne (SR, 2026): RD štandard 1 200–1 600, RD vyšší štandard 1 800–2 500+, bytový dom 1 400–2 000, polyfunkcia/administratíva 1 600–2 500+, priemyselná hala 500–900 €/m². Presnejšie sú vlastné realizované referencie firmy než všeobecné tabuľky.
3. **Porovnávacia (analogická) metóda** — z 1-2 nedávnych porovnateľných realizácií, prepočítané o index a rozdiely v štandarde/lokalite; vhodné pri netypických stavbách, kde tabuľky nesedia (napr. nadstavba nad existujúcim objektom).
4. **Objektová skladba** — pri väčších/komplexnejších stavbách rozdeliť na SO (hlavný objekt, spevnené plochy, prípojky, oporné múry...) a každý oceniť vlastným ukazovateľom, súčet = celkový náklad. Presnejšie než jedno číslo na celú stavbu.

**Pri rekonštrukcii/nadstavbe** (ako REVIVA): búracie práce sa oceňujú samostatne; nadstavba/vstavba do existujúceho objektu má spravidla **vyššiu** jednotkovú cenu než novostavba rovnakého typu (komplikovanejšia logistika, napojenie na existujúci skelet) — bežne +15–30 %.

**Presnosť podľa stupňa dokumentácie** (dobré komunikovať aj klientovi): architektonická štúdia ±25–35 %, DÚR ±20–25 %, DSP ±15 %, RP+rozpočet ±5–10 %. Toto je hlavný dôvod, prečo nemá zmysel záväzne oceňovať DÚR/DSP na základe čísla so štúdiovou presnosťou.

**Dôležitá nuansa — čo NIE JE v €/m² ceny budovy:** jednotkový ukazovateľ (m²/m³) pokrýva len samotný hlavný objekt. **Parkoviská/spevnené plochy a oporné múry sú samostatné SO**, treba ich oceniť vlastným ukazovateľom (spevnené plochy: €/m² podľa typu povrchu a dopravného zaťaženia, orientačne 60–220 €/m² pri parkovisku/obslužnej komunikácii; oporné múry: €/m² pohľadovej plochy, prudko rastie s výškou, pri múre okolo 5 m orientačne 700–1200+ €/m² kvôli hrubšiemu prierezu/väčšej pätke/prípadnému kotveniu — závisí od geológie z IGP) a **pripočítať ich zvlášť k cene budovy**. Do honorárového základu ("započítateľné náklady") ale napriek tomu patria, ak sú v rozsahu architektovej zákazky — definícia honorár.sk explicitne hovorí "...vrátane exteriérov".

**REVIVA konkrétne čísla (2026-07-16):** budova + parkoviská/obslužná komunikácia (~4 713 m²) + hlavný oporný múr (55×5 m) → **celkový investičný náklad prepočítaný na 16,3 mil. €** (pôvodný honorár.sk PDF bol robený pri 10 mil., treba prerobiť). Na tomto základe dohodnuté **3 % = 491 000 €** za predprojektovú prípravu + DÚR + DSP spolu, rozpísané do `PR 04 ORIENTACNY VYKAZ VYMER - vyplnene.xlsx` (17 000 € prieskumy + 474 000 € DÚR/DSP profesie, pomer profesií = rovnaký hrubý odhad ako v predchádzajúcom odseku).

### Technická poznámka — úprava .xlsx bez knižníc

Toto prostredie nemá Python ani žiadny `xlsx`/zip balík pre Node, a Bash má len `unzip` (nie `zip`). Postup na vyplnenie `PR 04...xlsx`:
1. `unzip` súboru → nájsť `xl/worksheets/sheet1.xml`, cieľové bunky sú self-closing (`<c r="C5" s="8"/>`) → nahradiť za `<c r="C5" s="8"><v>5500</v></c>`; ak stĺpec má súčtový `<f>SUM(...)</f><v>0</v>`, aktualizovať aj cachovanú `<v>` hodnotu (Excel ju pri otvorení prepočíta, ale je dobré mať konzistentné aj bez prepočtu)
2. **Nepoužívať PowerShell `Compress-Archive`** na spätné zabalenie — vytvára cesty so spätnými lomkami (`docProps\app.xml`), OOXML/Excel vyžaduje `/`, hrozí "repair" chyba pri otvorení
3. Vlastný minimalistický ZIP writer v Node (`store`/bez kompresie, `zlib.crc32()` je v Node 24 zabudované) — funguje spoľahlivo, overené round-trip testom (rozbaliť späť a skontrolovať hodnoty/SUM vzorce)

**Stav:** Postup zdokumentovaný, jeden rozpracovaný príklad (REVIVA) v `podklady k CP/Navrh_CP_REVIVA.md` + vyplnený `PR 04...vyplnene.xlsx`. Žiadny nástroj v dashboarde zatiaľ nevzniká — zatiaľ manuálny proces (Claude pripraví draft na základe podkladov, Jozef doladí a ručne vloží do Caflou ako `offer`). Nedorobené: presnejší zdroj per-profesijných cien (`ponuky.html` quotes.prices?), honorár.sk PDF prerobiť na 16,3 mil. €, rozhodnutie či/ako toto zautomatizovať v dashboarde (pozri skorší koncept "nástroj na tvorbu CP" v histórii konverzácie — Caflou historické CP ako referencia + Gemini draft).

---

## Kontakt na zodpovedného projektanta v portáli profesistov (HOTOVO, 2026-08-28)

**Požiadavka (Jozef):** systém ponúk pre profesistov má fungovať tak, že Jozef ho nastavuje sám (zakladá dopyty), bez toho aby profesisti museli niekde vypĺňať niečo navyše — ale zároveň chce, aby sa profesisti vedeli sami prihlásiť do portálu, videli tam aktuálne voľné zákazky a mohli dať ponuku, a pri už dohodnutých zákazkách videli zoznam s odkazmi na podklady, **kontaktom na nášho projektanta/architekta, ktorý má daný projekt na starosti**, a dátumami.

**Zdroj kontaktu — Caflou úloha "Príprava ASR":** každý projekt v projekčnej fáze má internú Caflou úlohu, ktorej názov **obsahuje** (nie presne rovná sa — historicky existujú varianty ako "Príprava ASR_rekonštrukcia") reťazec "príprava ASR" (case-insensitive). Jej `target_user_id` = zodpovedný projektant. Email sa ťahá priamo z Caflou (`GET /api/v1/{account}/users` — vracia aj pre interný tím email, na rozdiel od doteraz ručne udržiavanej `CAFLOU_USERS` mapy, ktorá má len mená; telefón Caflou nevracia).

**`index.html` — `syncResponsibleContacts()`:** fire-and-forget na konci `syncData()`. `fetchCaflouUsers()` načíta `{id: {name, email}}` raz za session. Postaví `projByTaskId` mapu (rovnaký vzor ako `openVytazenieModal`), paginovane prejde všetky Caflou úlohy, pre zhodu s "príprava asr" v názve vezme `target_user_id` → email, a upsertne do Supabase `project_contacts (cislo, name, email, updated_at)` — SQL: `supabase/project-contacts-setup.sql`. Toto je nutné, lebo `portal.html` nemá (a nesmie mať) Caflou API kľúč.

**`portal.html`:** kontakt sa zobrazuje **len pri `selected` (už dohodnutých) dopytoch**, vedľa termínov podkladov — v móde 1 (`renderStatus`, dotiahne sa cez `sb.from('project_contacts')` priamo v `init()`) aj v móde 2 (`renderReqCard`, batch-loadnuté v `initSpecialistView` pre všetky projekty s aspoň jednou `selected` invitation, uložené v `_specCtx.contacts`).

---

## Priebeh projekcie — procesná mapa (2026-09-01)

Jozef si postupným, viackolovým dopĺňaním (nie naraz — po malých krokoch, s priebežnými opravami) vydiktoval detailný priebeh toho, čo sa reálne deje medzi schválením štúdie a podaním žiadosti o stavebný zámer, plus samostatný klientský sprievodca celým procesom. Vznikli dva dokumenty:

1. **Klientský sprievodca "Od nápadu po kolaudáciu"** — 9-krokový proces pre klienta stavajúceho rodinný dom, postavený na aktuálnom zákone č. 25/2025 Z. z. o výstavbe (účinný od 1. 4. 2025) — ten nahradil bývalé samostatné územné rozhodnutie a stavebné povolenie jediným **rozhodnutím o stavebnom zámere**, po ktorom nasleduje ešte úradné **overenie projektu stavby** (30 dní zo zákona, výsledok = overovacia doložka, bez ktorej sa nesmie legálne začať stavať). Existuje len ako **Claude Artifact** (hosted na claude.ai, **nie je committed ako súbor v repe**).
2. **Interný pracovný prehľad "Priebeh projekcie"** — pôvodne 3-stranová A4 procesná mapa (Claude Artifact, tlačiteľná, so schémami a farebným rozlíšením kto čo robí), obsahovo zhrnutá aj do súboru `priebeh-projekcie.md` v repe (bez schém, len text/markdown).

**Kľúčové poznatky zachytené v internom prehľade (užitočné aj mimo dokumentu samotného, napr. pre budúce prepojenie s `harmonogram.html` alebo `ponuky.html`):**

- **Pred štúdiou:** geodetické zameranie + ÚPI/regulatívy lokality (predpoklad na spustenie). **Počas štúdie súbežne:** vyjadrenia správcov sietí k existencii sietí (rieši externá inžinierska firma, nie Projekcia). Dozameranie je priebežná vec podľa potreby (napr. zistí sa nutnosť vjazdu), nie jednorazový krok.
- **Spustenie projekcie — opravené poradie oproti pôvodnému predpokladu:** Štúdia schválená → **Dopyty** (ponuky na profesie) → z cien z dopytov sa až potom zostaví **CP pre investora** → schválenie CP je reálny spúšťač štartu projekcie. (Dopyty teda nie sú dôsledok schválenej CP, ale naopak.)
- **4 súbežné vetvy po štarte projekcie:** HGP/IGP, plyn (SPPD, pripája sa len ~5 % projektov), voda (StVPS), elektrina (SSD/VSD). Posledné tri majú vlastný reťazec končiaci "určením rozsahu vytýčenia", ktoré rieši spoločný **mechanizmus vytýčenia**: Projekcia určí rozsah a požiadavku → externá inžinierska firma objedná fyzické vytýčenie u správcu siete → zavolá geodeta na zameranie → výsledok späť Projekcii.
- **"Inžiniering" nie je interné oddelenie architt** — je to vždy samostatná externá inžinierska firma. Rozdiel je len v tom, kto ju najíma: buď architt (keď je Inžiniering súčasťou kontraktu s investorom), alebo priamo investor sám.
- **HGP** — dôvody: dažďové vody (keď ich kanalizácia ani Slovenský vodohospodársky podnik/recipient nevie prevziať) a studňa. Rozhodovací strom podľa podložia: dobré → vsakovací objekt / slabé → akumulačná nádrž s vírovým ventilom do vsaku / nemožné → akumulácia a odvoz cisternami. **IGP** — okrem základov objektu aj skladba/hĺbka založenia cestnej komunikácie a parkoviska.
- **ASR beží ako nezávislý súbežný prúd** s obojsmernou väzbou voči všetkým napojeným profesiám (PBS, statika, UK, VZT, ELI) — dáva im podklady, dostáva späť ich požiadavky, nie je to jednorazový krok pred nimi.
- **PBS aj statika majú dva dotyky s procesom:** (1) prvotná konzultácia ešte pred ASR, pripomienky sa zapracujú do ASR; (2) PBS dostane kompletnú situáciu (architektúra + doprava) na dopracovanie, statika dostane ASR znova, nezávisle od ostatných profesií, a pre stupeň stavebného zámeru vypracuje **len správu** (nie plný posudok — ten až v ďalšom stupni).
- **Vnútorné ZTI sa v stupni stavebného zámeru vôbec nerieši** — presúva sa celé do ďalšieho stupňa (Projekt stavby).
- **Doprava sa rieši od začiatku**, nie dodatočne — určuje osadenie objektov architektúry. V štúdii ju koncepčne rieši architekt sám (profesia dopravy tam ešte nie je), v projekcii preberá profesista dopravy, ktorý spresní výšky. Je podklad pre PBS, vonkajšie ZTI aj návrh prípojok/distribučných vedení — tie realizuje investor na vlastné náklady a dodatočne sa prevedú na správcov sietí.
- **Zbiehanie:** zameraná vytýčená sieť + technické podmienky od distribučky (StVPS/SPPD/SSD-VSD) + doprava → dokumentácia jednotlivých prípojok (voda/kanál/elektrika/plyn), robí príslušná profesia.
- **Uzáver PD:** keď sú hotové vonkajšie siete od všetkých profesií + doprava + PBS + správa statika → aktualizuje sa koordinačná situácia na finálnu verziu → vypracuje sa súhrnná správa (rovnaký koncept ako existujúca funkcia "B – Súhrnná správa" v `suhrn.html`) → tým sa uzatvára vypracovanie PD pre stavebný zámer.
- **Zoznam dotknutých orgánov a právnických osôb** (orientačný, treba overovať per projekt — pozri artifact): OÚ životné prostredie, OR HaZZ (hasiči), RÚVZ (hygiena), krajský pamiatkový úrad, dopravný inšpektorát, pozemkové a lesné oddelenie, orgán ochrany prírody, Slovenský vodohospodársky podnik (recipient/záplavové územie/vodné stavby ako vsak či ČOV), obec (súlad s ÚP); správcovia sietí (voda, elektrina, plyn, telekomunikácie). Ak je niektoré stanovisko záporné/s pripomienkami, zapracujú sa do PD a žiada sa znova.
- **Po podaní žiadosti:** správne konanie → rozhodnutie o stavebnom zámere (platí 2 roky) → ďalší stupeň **Projekt stavby**, kde sa dorábajú vnútorné siete (ZTI, ELI, VZT, UK, SLP), plný statický výpočet + realizačný návrh nosných konštrukcií a ASR vo väčšom detaile/mierke → overenie projektu (30 dní zo zákona) → overovacia doložka (platí, ak sa začne stavať do 2 rokov od vydania).

**Stav:** oba dokumenty existujú len ako Artifacts, nie sú premietnuté do žiadnej funkcie dashboardu. Potenciálne budúce prepojenia: `harmonogram.html` podpodfázy (najmä "príprava pre profesie"), presné načasovanie spúšťača Dopytov v `ponuky.html`/`index.html` (Dopyty idú hneď po schválení štúdie, nie po CP), prípadne rozšírenie zoznamu dotknutých orgánov ako súčasť Dopytov/checklistov v dashboarde. Nič z toho zatiaľ nebolo rozhodnuté ani implementované.

---

## NÁPAD: Schválenie kľúčových podkladov investorom pred odovzdaním profesistom (2026-09-11, nerozhodnuté)

**Kontext, v ktorom vznikol:** diskusia o tom, že profesisti chcú mať v Dopytoch/portáli lepší prehľad, kedy dostanú zaplatené — vyplynulo z reálneho zaseknutého projektu, kde je práca dávno hotová a odovzdaná, ale investor má stále výhrady a nechce prevziať/zaplatiť, takže firma nemá z čoho platiť profesie. Termín platby sa **rozhodlo neriešiť ako dátum** (Jozef: "tie úhrady neriešme, nám stačí že máme termín na odovzdanie a z toho sa dá odvodiť aj fakturovanie") — namiesto toho vznikla táto širšia myšlienka priamo od Jozefa, zatiaľ len na premyslenie pre šéfa, nič nerozhodnuté ani neimplementované.

**Nápad:** presne v momente, keď sa štúdia schváli a spúšťajú sa Dopyty pre profesie (existujúci bod, pozri "Priebeh projekcie" vyššie — "Štúdia schválená → Dopyty"), by mal investor **formálne schváliť kľúčové/podstatné veci týkajúce sa stavby** predtým, než tieto podklady dostanú profesisti do rúk. Tým sa vytvorí pevný základ, ktorý investor nemôže dodatočne ľubovoľne meniť. Súčasne by mal byť investor jasne informovaný, že **akákoľvek zmena podkladov po začatí projekcie bude spoplatnená navyše** — čo v podstate len robí viditeľným mechanizmus, ktorý ZoD (Master_ZoD_architt_2026.docx) už má v čl. IX ako "Dodatočné služby"/Change Request, len sa v praxi zatiaľ takto viditeľne pri odovzdávaní nepoužíva. K tomu by mal investor dostať aj **vlastný jasný termín**, kedy mu bude projekt odovzdaný a fakturovaný, s konkrétnou splatnosťou faktúry — teda rovnaká transparentnosť, akú by mali dostať profesisti, len na strane klienta.

**Dôležité obmedzenie:** toto rieši len projekty, kde má architt **priamu ZoD s investorom**. Na projekty, kde je architt subdodávateľ inej firmy/architekta (napr. konkrétny zaseknutý prípad vyššie — architt je subdodávateľ pre "šéfovho kamaráta", nemá priamy vzťah s investorom vôbec) sa táto páka nedá použiť priamo — tam by riešenie muselo ísť cez zmluvný vzťah kamarát↔investor, mimo dosahu architt.

**Riziko, na ktoré Claude upozornil:** ak investor schválenie kľúčových podkladov naťahuje/odflákne, presúva sa tým rovnaký problém (čakanie na investora) len o krok skôr v procese. Aby to nefungovalo kontraproduktívne, schválenie by malo byť rýchle a ľahké (napr. jeden mail/podpis k pár bodom), nie ďalší byrokratický krok.

**Stav:** len nápad na premyslenie, čaká sa na rozhodnutie šéfa. Nerozhodnuté: či/ako by sa toto premietlo do dashboardu (nový krok/checklist pri spúšťaní Dopytov?), akou formou by prebiehalo schválenie, ako presne by sa definovalo čo je "podstatné"/"kľúčové".

---

## NÁPAD: Živý stromový tracker priebehu projekcie (2026-09-11, smer pre budúcu session)

Po dokončení procesnej mapy "Priebeh projekcie" (vyššie) Jozef vyjadril, že by ju chcel použiť ako **základ pre skutočnú funkciu v dashboarde**, nie len ako referenčný dokument — sledovanie, kde sa konkrétny projekt nachádza a čo ešte treba urobiť.

**Prvý návrh (Claude) — šablóna úloh:** premeniť kroky z Priebehu projekcie na `task_templates` (existujúci mechanizmus, "📋 Šablóna"), aplikovať na projekt pri štarte Projekcie, sledovať cez bežné Caflou úlohy. **Jozef to zamietol** — plochý zoznam úloh len presúva strážene na neho, nerieši to, že podmienené vetvy (napr. plyn len ~5 % projektov) a závislosti (vytýčenie čaká na zakreslenie) by aj tak musel riešiť ručne pri každom projekte. Poučenie: šablóna/checklist nie je automatizácia, len iné miesto na to isté ručné sledovanie — pri hodnotení podobných nápadov do budúcna na toto pamätať.

**Jozefova skutočná vízia:** **živý stromový/vetvený pohľad na projekt** — vizuálne rovnaká štruktúra ako schémy v artefakte "Priebeh projekcie" (vetvy HGP/IGP, plyn, voda, elektrina, rozhodovací strom HGP...), ale naviazaná na reálny stav konkrétneho projektu:
- **Vyfarbené/zvýraznené**, čím už projekt prešiel (dokončené kroky)
- **Vetvy, ktoré rozhodnutie už vylúčilo, sa z pohľadu vypustia/zjednodušia** — napr. keď sa nepripája na plyn, celá tá vetva zmizne namiesto toho aby visela ako nerozhodnutá; keď HGP ukáže "dobré podložie", zvyšné dva scenáre rozhodovacieho stromu (slabé vsakovanie / nemožné) sa už nezobrazujú
- Strom **sa sám prispôsobuje** podľa toho, čím si projekt už prešiel — nie je to statický checklist, ale odvodený pohľad

**Aby toto fungovalo bez toho, aby si to Jozef musel sám ručne udržiavať**, stav krokov by sa mal **odvodzovať z dát, ktoré už v systéme vznikajú** (dokončená Caflou úloha, vybraný víťaz v Dopytoch, vyplnený dátum), nie z novej samostatnej evidencie, ktorú by bolo treba paralelne aktualizovať. Podmienené vetvy (plyn áno/nie a pod.) by stačilo vyriešiť jedným prepínačom nastaveným raz na projekte, nie priebežným sledovaním.

**Rozsah práce:** nový dátový model mapujúci kroky z Priebehu projekcie na reálne Caflou/Dopyty dianie, plus stromové/vetvené UI (podobné schémam v artefakte, ale interaktívne a naviazané na dáta) — výrazne väčší kus práce než šablóna úloh. **Nič nie je rozhodnuté ani rozbehnuté** — čaká sa na ďalšiu session, kde sa má spraviť poriadne scopovanie (dátový model, čo presne sledovať ako prvé, ako riešiť podmienené vetvy).
