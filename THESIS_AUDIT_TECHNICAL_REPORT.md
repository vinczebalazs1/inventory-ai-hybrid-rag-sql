# InventoryAI – a szakdolgozati tesztelés és mérés technikai auditja

**Ellenőrzés:** 2026. december 7., Europe/Budapest.  
**Repository:** `C:\Users\vincz\Desktop\inventory-ai`; branch: `main`.  
**Ellenőrzött HEAD:** `3d1b4db2c58826f0a54978a08676306ee198df23`.

A jelentés a mellékelt auditfeladat állításait vizsgálja. Nem új mérés: a metrikákat a meglévő CSV-kből számítottam újra, az XML-eket és a forrásokat olvastam. Nem futott pytest, Docling-konverzió, OCR, LLM-, embedding-, PostgreSQL- vagy Qdrant-kérés. A PDF-ek meglévő szövegrétegét helyi PDFium-olvasással ellenőriztem. Ez a fájl az audit egyetlen létrehozott állománya.

**Bizonyítottsági jelölések:** **IGAZOLT** = közvetlenül ellenőrzött fájlállítás, számítás vagy kódviselkedés; **KÖVETKEZTETETT** = több bizonyítékból levezetett, de az adott futás teljes naplójával nem igazolt kapcsolat; **NEM IGAZOLHATÓ** = hiányzó futási vagy eredetbizonyíték. Egy emberi értékelési jegyzet megléte igazolható, de ez önmagában nem helyettesíti a teljes nyers futásnaplót. A jelölések hatóköre mindig az adott állítás.

## 1. Vezetői összefoglaló

1. **IGAZOLT:** az 5.6. fejezet megadott precision-, recall-, F1- és Top–1 értékei a **2026-11-14-i** `evaluation/stabilization_2026-11-14/matching/` riportból maradéktalanul újraszámolhatók. Exact-only: TP=25, FP=0, FN=22; hybrid: TP=31, FP=0, FN=16. A Top–1 értékek **29/47**, illetve **37/47**. Az októberi riport más Top–1 értékeket tartalmaz; a két mérés nem felcserélhető.
2. **IGAZOLT:** 74 esetből 10 calibration és 64 test eset van. A test halmaz 62 esete alkalmas az elfogadott rekordkapcsolat mérésére: 47 pozitív és 15 negatív. T26 és T28 csak az azonossági/rangsorolási részmetrikából marad ki, a döntési metrikákból nem. A benchmark strukturált mezőlistákat használ; nem PDF- vagy élő LLM-pontosságmérés.
3. **IGAZOLT:** a recall javulása nem az ellenőrzés nélküli elfogadások növekedése. Mindkét stratégiában 22 `EXACT_MATCH` van; a kiválasztott `LIKELY_MATCH` esetek száma 3-ról 9-re változik. A benchmark ezeket a felülvizsgálatra szoruló kapcsolásokat is beszámítja. Mindkét stratégiában 13 kiválasztott kapcsolat nem kér felülvizsgálatot, és ezek között nincs téves találat.
4. **IGAZOLT:** a baseline XML 344 PASS + 84 SKIP = 428, a végleges XML 515 PASS eredményt tartalmaz. A név szerint közös halmaz 424 elemű: 340 PASS→PASS és 84 SKIP→PASS. Négy korábbi azonosító helyett négy megváltozott nevű/paraméterű teszt szerepel; további 87 új azonosító került be. A közös név nem bizonyít változatlan teszttartalmat.
5. **IGAZOLT:** a végleges automatizált futás 167 fájlos forrás-/tesztmanifestje, a matchingriport 85 fájlos manifestje és a clean riport 90 fájlos manifestje jelenleg is teljesen egyezik a munkakönyvtárral. A futáskor rögzített `a7bd427...` HEAD mellé munkakönyvtári módosítások tartoztak; nem az akkori tiszta commit méréséről van szó.
6. **IGAZOLT a minősítési jegyzetekből:** a kézi T01–T15 értékelés 1 PASS / 12 PARTIAL / 2 FAIL állapotról 11 PASS / 3 PARTIAL / 1 FAIL állapotra változott. Több végleges részállítást az exportált CSV-k is megerősítenek. Ez 15 dokumentumeset minősítése, nem mezőfelismerési pontosság és nem a benchmark eredménye.
7. **IGAZOLT:** T08 dátumvalidálása működött; a sikertelenség a további rekordegyeztetést tiltó, téves többeszközös minősítés volt az értékelési jegyzet szerint. T10-ben a nyers `L-0003O` megmaradt, de két előfordulást a kinyerés bizonytalannak jelölt. T14-ben a KGK/NIK konfliktus megmaradt, az értékelés szerint rekordjelölt nélkül. T15-ben 42 előfordulásból 39 szintaktikailag normalizálódott, 3 nem; 25 kapott bizonytalansági jelzést. A 39 és 25 halmaz átfed, nem összeadandó.
8. **NEM IGAZOLHATÓ teljesen:** a kézi körök tényleges API-modellsnapshotja, paraméterei, hívásszáma, költsége, pontos forráscommitja és teljes parser/LLM/reconciliation nyomvonala. A kód alapértelmezése `gpt-6-luna`, de ez nem szolgáltatói futásbizonylat.
9. **Új eredetprobléma, IGAZOLT:** a helyi T05, T06 és T09 PDF hash-e nem egyezik saját ground-truth fájljával. Két különböző T02 PDF is elérhető. Az automatizált T02-próba a Downloads-példányhoz kötött, a kézi tesztmappában másik változat van. A kézi körök azonos bemenetű megismétlését ezért nem lehet általánosan kijelenteni.

**Döntés:** a benchmark számai és az automatizált tesztdarabszámok felhasználhatók a megfelelő hatókörrel. A kézi értékelést dokumentált esettanulmányként kell bemutatni, a részben hiányzó futási eredettel együtt. A 515 sikeres automatizált teszt nem cáfolja a kézi PDF-próbák fennmaradt hibáit: eltérő bemeneteket és feldolgozási rétegeket vizsgálnak.

## 2. Ellenőrzött fájlok és adatforrások

### 2.1. Forrásjegyzék és hivatkozási rövidítések

Az alábbi azonosítók a jelentés további részeiben konkrét fájlokra utalnak. A végén a fontos eredményfájlok hash-e és a tételes tesztazonosítók is szerepelnek.

| Jel | Forrás | Bizonyító szerep |
|---|---|---|
| B1 | [tests/fixtures/matching_evaluation.json](tests/fixtures/matching_evaluation.json) | 74 eset; `cases[].id`, `split`, `document_fields`, `records`, `expected` |
| B2 | [app/evaluation/runner.py](app/evaluation/runner.py) | `processing_input`, `FixtureRepository`, `evaluate_case`, `run_evaluation` |
| B3 | [app/evaluation/metrics.py](app/evaluation/metrics.py) | `compute_metrics`, 66–156.; `_prf`, 44–52.; időösszesítés, 55–63. |
| B4 | [matching_cases.csv](evaluation/stabilization_2026-11-14/matching/matching_cases.csv) | 148 mentett eset–stratégia megfigyelés, ismétlésenkénti idők |
| B5 | [matching_metrics.json](evaluation/stabilization_2026-11-14/matching/matching_metrics.json) | `metrics.test`, `settings`, `source_manifest`, `generated_at`, `repeats` |
| B6 | [korábbi matching_metrics.json](evaluation/results/matching_metrics.json), [korábbi CSV](evaluation/results/matching_cases.csv) | Októberi összehasonlítás, változatlan fixture, korábbi implementáció |
| A1 | `.cache/stabilization_2026-11-14/baseline.xml` | Kezdeti 428 testcase |
| A2 | [test_results.xml](evaluation/stabilization_2026-11-14/test_results.xml) | Végleges 515 testcase |
| A3 | [source_environment.json](evaluation/stabilization_2026-11-14/source_environment.json) | Python/csomagverziók; 167 fájlhash; korábbi HEAD |
| A4 | [verification.json](evaluation/stabilization_2026-11-14/verification.json), [artifact_hashes.json](evaluation/stabilization_2026-11-14/artifact_hashes.json) | Futtatási hatókör, parancs, változatlanság; 12 eredményhash |
| A5 | `.cache/stabilization_2026-11-14/release_run.xml`, `release_run.log`, `before.json`, `final_source_before.json`, `parser_diagnostics.log` | Helyi eredeti XML/log, kiinduló és végső forrásállapot, OCR-diagnosztika |
| A6 | [tests/test_document_stabilization.py](tests/test_document_stabilization.py), [tests/test_stabilization_pdf.py](tests/test_stabilization_pdf.py) | T01–T15 nevű logikai fixture-tesztek; valódi parser + helyettesített LLM |
| A7 | [readonly_cases.json](evaluation/stabilization_2026-11-14/readonly_cases.json), [pdf_checks.json](evaluation/stabilization_2026-11-14/pdf_checks.json), [performance.json](evaluation/stabilization_2026-11-14/performance.json) | Külön read-only PG-próbák, parser/OCR-összesítés, logikai terhelési próba |
| M0 | `C:\Users\vincz\Desktop\SZAKDOGA\teszt_ertekeles.txt` | Első kézi kör esetenkkénti emberi értékelése |
| M1 | `C:\Users\vincz\Desktop\SZAKDOGA\teszt_ertekeles_javitas_utani.txt` | Javítás utáni kézi értékelés |
| M2 | `C:\Users\vincz\Desktop\SZAKDOGA\Teszt_doksik\T01_document.pdf` … `T15_document.pdf` | Jelenleg hozzáférhető kézi bemenetek |
| M3 | Ugyanott `T01_ground_truth.json` … `T15_ground_truth.json` | `database_records`, `document_fields`, `expected_identity`, `expected_safe_behavior`, PDF-hash |
| M4 | `C:\Users\vincz\Downloads\2026-11-14T…export….csv`, `2026-11-15T…export….csv` | Kinyert/normalizált előfordulások, összehasonlítások, jelöltek részleges exportjai |
| M5 | `C:\Users\vincz\Downloads\T02_document.pdf` | Az A7 automatizált T02-próbában használt, hash-sel igazolt példány |

**IGAZOLT:** a korábbi `evaluation/thesis_chapter5_evidence.md` és `thesis_evidence_index.md` segített a források felkutatásában. A kézi fájlok hiányára vonatkozó korábbi állításukat ez az audit nem vette át: M0–M4 most hozzáférhető. A régi jelentéseket nem módosítottam.

### 2.2. Git és a forráskapcsolat

**IGAZOLT:** a kiinduláskor nem volt staged vagy unstaged követett módosítás. Már meglévő nem követett fájlok: `docs/InventoryAI_3_4.md`, `docs/thesis_3_4_review_notes.md`, `docs/thesis_new_module_architecture.mmd`, valamint `evaluation/thesis_chapter5_evidence.md`, `thesis_evidence_index.md`, `thesis_test_inventory.csv`, `thesis_test_metrics.json`. Ezekhez nem nyúltam.

| Git-verzió | Dátum a Gitben | Kapcsolat |
|---|---|---|
| `a7bd4278aaa4a7da6aa7375ff1741c6e9107ab83` | 2026-10-25 | A novemberi mérés idején rögzített HEAD; mellette munkakönyvtári fejlesztés történt |
| `9f781ab35190e23a80fed083e95323cdd8491612` | 2026-11-15 12:09:49 +01:00 | `fix: improve system stability and query handling`; a végső implementáció és tesztek commitja |
| `3d1b4db2c58826f0a54978a08676306ee198df23` | 2026-11-15 12:28:41 +01:00 | `updated readme`; jelenlegi HEAD |

**IGAZOLT:** A3 `files`: **167/167** aktuális nyers SHA-256 egyezés; B5 `source_manifest`: **85/85**; a stabilizálási clean `matching_postgres.json` manifestje: **90/90**; A4 artefaktumjegyzék: **12/12**. A2 és a cache-beli `release_run.xml` bájtpontosan azonos. Ez a végleges automatizált eredmények forrástartalmi kapcsolatát alátámasztja. A jelen audit nem futtatta újra őket.

**Korlát:** a baseline XML nem tartalmaz saját commit-/manifest-propertyt. A cache-beli `before.json` 242 fájlhash-e és az XML együtt megőrzött helyi bizonyíték, de nincs az XML-be épített, közvetlen kriptográfiai összekapcsolás. A kézi CSV-k még ilyen forrásmanifestet sem tartalmaznak.

### 2.3. Három, egymással nem összekeverhető tesztazonosító-rendszer

- **Benchmark:** B1 `C01–C10`, `T01–T48`, `I01–I16`; mesterséges mezőlista + jelöltrekordok.
- **Stabilizálási automatizált szerződéstesztek:** A6 `test_user_stabilization_contract[T01]` … `[T15]`; a felhasználói esetekhez írt strukturált helyettesítő bemenetek.
- **Kézi dokumentumpróbák:** M2/M3 T01–T15, az L-00021…L-00036 referenciaeszközökkel; T13 két eszköz. Ettől is külön készlet a régebbi D01–D16.

Például a benchmark T10 „ThinkPad T41/T14” modellnév-konfliktus, a kézi T10 az `L-0003O` elírás. A jelentés mindig megnevezi, melyikről van szó.

## 3. Rekordegyeztetési benchmark részletes ellenőrzése

### 3.1. A halmazok és az értékelési egység

**IGAZOLT B1-ből és B4-ből:**

| Halmaz | Esetszám | Azonossági metrikába kerül | Pozitív | Negatív | Azonosságra nem értékelhető |
|---|---:|---:|---:|---:|---:|
| Teljes fixture | 74 | 71 | 54 | 17 | 3 |
| Calibration: C01–C10 | 10 | 9 | 7 | 2 | C10 |
| Test: T01–T48 + I01–I16 | 64 | 62 | 47 | 15 | T26, T28 |
| Test rangsorolási halmaz | 47 | 47 | 47 | 0 | – |

A pozitív eset `expected.record_ids` listája tartalmazza a keresett létező referenciarekordot. Negatívnál a lista üres, miközben `identity_evaluable=true`. A kizárt esetek nem egyszerű negatívok: az egyetlen elfogadott rekordkapcsolat mérése eleve nem értelmes rájuk.

| Kizárt test eset | B1-beli ok | Mi történik az értékelésben? |
|---|---|---|
| T26 | `document_conflict`: ugyanazon lapos bemenetben `item_code=DOC-A` és `DOC-B`; nincs egyértelmű egyedi referencia | `expected.identity_evaluable=false`; nem TP/FP/FN/Top–1 tag, de státusz-, javaslat- és review-metrikába beleszámít |
| T28 | `multi_entity_name`: Dell U2723QE és HP LaserJet M404 neve egy lapos listában | Ugyanez; elvárt `CONFLICTING_DATA` + `MANUAL_REVIEW` |

C10 a calibration halmaz hasonló kivétele: `ONE` és `TWO` leltári szám. A szakdolgozati két kizárás kifejezetten a 64 elemű test halmazra vonatkozik.

**Értékelési egység:** egy `EvaluationCase`, tehát előállított dokumentummező-lista a hozzá tartozó helyi leltári rekordkészlettel, sématulajdonságokkal és elvárással. Nem egy PDF-oldal, nem egy OCR-mező és nem az élő adatbázis egy sora. B2 `processing_input` (31–55.) már előállított `MappedField` értékekből épít `ProcessingResult` objektumot; nincs Docling- vagy LLM-kinyerés. A `FixtureRepository` a valódi keresési logikát használja helyettesített rekordolvasással.

**A felosztás célja:** B1 `split_policy` elkülöníti a 10 kalibrációs példát és a 64 jelentett tesztpéldát. A fájl kifejezetten fejlesztés közben ismert regressziós készletként kezeli ezeket, nem független termelési holdoutként. A mostani runnerben nincs automatikus tanítás vagy küszöboptimalizálás. A történeti kézi hangolás pontos menete **NEM IGAZOLHATÓ** a fixture leírásából.

### 3.2. Képletek és újraszámítás

B3 `compute_metrics`, 77–84.: az igazsághalmaz `G`, a becslés `P={selected_record}` vagy üres. Esetenként `TP += |P ∩ G|`, `FP += |P − G|`, `FN += |G − P|`. Egy rosszul kiválasztott pozitív eset egyszerre FP és FN lehet. A review jelzés nem törli a kiválasztott rekordot a metrikából.

```text
Precision = TP / (TP + FP)
Recall    = TP / (TP + FN)
F1        = 2·TP / (2·TP + FP + FN)
Top–1     = helyes első ranghelyek / ismert referenciarekordos esetek
```

Nulla nevezőnél a kód `null` értéket ad. A TN-t a riport nem tárolja; ebben a készletben esetenként levezethető: üres igazsághalmaz és nincs kiválasztott rekord. Ez nem a lehetséges dokumentum–adatbázissor párok teljes univerzumára számított TN.

| Test metrika | Exact-only, újraszámolva | Hybrid, újraszámolva | Szakdolgozat |
|---|---:|---:|---|
| TP | 25 | 31 | Alapszámként közlendő |
| FP | 0 | 0 | Nincs hibás kiválasztott referencia az értékelhető esetekben |
| FN | 22 | 16 | A fel nem vállalt pozitív kapcsolatok is ide kerülnek |
| TN, esetenként levezetve | 15 | 15 | Nem eredeti riportmező |
| Precision | 25/25 = 1,000000 | 31/31 = 1,000000 | **1,000 / 1,000 helyes** |
| Recall | 25/47 = 0,531915 | 31/47 = 0,659574 | **0,532 / 0,660 helyes** |
| F1 | 50/72 = 0,694444 | 62/78 = 0,794872 | **0,694 / 0,795 helyes** |
| Helyes első ranghely | 29 | 37 | – |
| Top–1 nevező | 47 | 47 | Nem 64 vagy 62 |
| Top–1 | 29/47 = 0,617021 | 37/47 = 0,787234 | **0,617 / 0,787 helyes** |
| Téves automatikus egyezés | 0 | 0 | A lent pontosított értelemben helyes |

**IGAZOLT:** ez a táblázat közvetlenül B4 `expected_records`, `selected_record`, `ranked_records`, `identity_evaluable`, `review_required` oszlopaiból újraszámolt eredmény; nem új algoritmusfuttatás. A 148 sor 74 eset × 2 stratégia. Az öt ismétlés időmintákat ad, nem ötször annyi független tesztesetet.

### 3.3. Mit tekint sikernek a benchmark?

| Fogalom | Tényleges jelentés és bizonyíték |
|---|---|
| `matched_record` | A döntés által kiválasztott rekord; a matching engine `EXACT_MATCH` és `LIKELY_MATCH` esetben is adhatja. Az utóbbi mindig felülvizsgálandó. `matching_engine.py::match`, 148–162. |
| `identified_record` | Egyetlen pontos leltáriszám-jelölt, igazolt kulcsegyezéssel és teljes inventory lookup-pal. Kritikus konfliktus mellett is megmaradhat összehasonlítási referenciaként. `reconciliation_service.py`, 77–90. |
| Benchmark `selected_record` | B2 `evaluate_case` a **`matched_record`** objektumot fordítja fixture-azonosítóra. Nem az `identified_record` mezőt méri. |
| Top–1 siker | A rangsor első tagja helyes, függetlenül attól, hogy a döntési szabály elfogadta-e. `AMBIGUOUS_MATCH`, `NO_MATCH` vagy `SEARCH_INCOMPLETE` mellett is lehet Top–1 találat. |
| Tartózkodás pozitív esetben | Ha nincs `matched_record`, a referencia FN-ként megjelenik; a biztonságos visszautasítás ettől még lehet helyes döntési viselkedés. |
| Konfliktus/hiba | A rekordkapcsolati metrikában nincs automatikus felmentés: a pozitív referencia el nem fogadása FN. A státuszhelyességet külön méri a rendszer. |

**IGAZOLT:** a test halmaz kiválasztott kapcsolatai exact-only mellett **22 EXACT + 3 LIKELY**, hybrid mellett **22 EXACT + 9 LIKELY**. Tehát a „31 igazolt egyedi eszközazonosítás” megfogalmazás túl erős. Pontosabb: „31 helyes, a benchmark által kiválasztott rekordkapcsolat, köztük felülvizsgálatra szoruló valószínű egyezésekkel”.

A nulla téves automatikus egyezés képlete B3 130–134. szerint:

```text
selected_record létezik ÉS review_required=false
ÉS (identity_evaluable=false VAGY selected_record nincs a referenciák között)
```

Ez az összes 64 test eseten számolt darabszám. Mindkét stratégiában 13 kiválasztott kapcsolatnál `review_required=false`; valamennyi helyes. A további kiválasztott kapcsolatok felülvizsgálatot igényelnek. **Nem adatbázisírások hibaaránya:** a modul javaslatokat ad, `SuggestedAction.executable` csak `False` lehet (`models.py:179`). A nulla nem bizonyít általános hibamentességet vagy nagy mintás statisztikai garanciát.

### 3.4. Exact-only és hybrid: a tényleges algoritmikus különbség

Itt a **hybrid rekordegyeztetési stratégia** szerepel, nem az alkalmazás SQL+Qdrant HYBRID kérdésválaszoló útvonala.

| Lépés | Exact-only | Hybrid |
|---|---|---|
| Előkészítés, típus-, bizonyíték- és konfliktusellenőrzés | Azonos | Azonos |
| Pontos leltáriszám-keresés, szükség esetén cikkszám/alszám | Igen | Igen |
| Igazolt egyedi elsődleges találat rövidre zárása | Igen | Igen |
| Azonosító nélküli leíró keresés | `INSUFFICIENT_DATA` | Megengedett megfelelő névvel |
| Pontos keresés utáni bővítés | Megáll az exact jelölteknél | Teljes, korlátos táblabejárás vagy hiányosnak jelölt SQL-előszűrés |
| Aktív pontozási mezők | `inventory_number`, `item_code`, `sub_code` | Ezek + `name`, `location`, `activation_date` |
| Név fuzzy hasonlósága | Nem ad leíró súlyt; modellkonfliktus-vétó itt is működik | RapidFuzz `ratio` / `token_sort_ratio` maximuma; normalizált szövegen, külön szóközvesztési ekvivalenciával |
| Kiválasztható valószínű jelölt | Exact azonosítóegyezés is kell | A súlyozott leíró egyezés is elegendő lehet; review kötelező |
| Konfliktus, nem teljes keresés, szoros jelöltek, adatbizonytalanság | Védelmek megmaradnak | Védelmek megmaradnak |

Forrás: `repository.py::_search` 241–344.; `candidate_service.py::name_similarity` 15–20., `candidate_priority` 23–34., `select_candidates` 37–52.; `matching_engine.py::score` 23–96., `match` 101–162.

**IGAZOLT B5 `settings` alapján:** az eltérő `strategy` mellett azonos küszöbök és súlyok: exact 0,95; likely 0,72; kétértelműségi különbség 0,05; jelölti névhasonlósági küszöb 0,45; modellkonfliktus-pontszámkorlát 0,4. Súlyok: leltári szám 0,5; cikkszám 0,4; alszám 0,1; név 0,3; hely 0,1; aktiválási dátum 0,1. A pontszám a rendelkezésre álló aktív mezők súlyösszegével normalizált; nem kalibrált valószínűség. Korlát: 100 jelölt, 1000 beolvasott sor, 3000 ms query timeout, 5 s connect timeout, 1000 karakter/mező. Offline módban a hálózati időkorlátok nem élő szervert mérnek.

**A javulás oka:** hét pozitív eset kap új helyes `LIKELY_MATCH` kapcsolatot: T11, T14, T15, T45, T46, I09, I10. I12-ben a hybrid a korlátozott keresés miatt visszatartja az exact-only által kiválasztott `r0` kapcsolatot. Nettó TP-növekedés: **7 − 1 = 6**, recall-változás: **6/47 = 12,766 százalékpont**. A hét többletkapcsolat emberi ellenőrzést igényel, ezért nem növeli a felülvizsgálat nélküli elfogadások számát.

A teljes, időméréstől független eltérésjegyzék a **3.7. táblázatban** található. Azok az esetek is szerepelnek, ahol csak a keresési út változik.

### 3.5. Korábbi és végleges benchmark eltérése

| Jellemző | B6: 2026-10-17 | B5: 2026-11-14 |
|---|---|---|
| Generálás UTC | 10:04:03.494402 | 21:44:05.305594 |
| Fixture SHA-256 | `773aaf4da61ec1bafc1f86619e566b004546eb6895795664f7729d500b58d062` | Azonos |
| Implementációhash | `5b4b1c6b90a14ed427bfe26d3457bacc72bcb662d9ff7cba4c96a8ab8cda785b` | `d75badeb33bf74a8e5c2fd448a94aa469d6cfcea7db4ac22e29a621bda83ca65` |
| Exact-only Top–1 | 30/47 = 0,638298 | 29/47 = 0,617021 |
| Hybrid Top–1 | 38/47 = 0,808511 | 37/47 = 0,787234 |
| TP/FP/FN, precision/recall/F1 | A fenti értékek | Változatlan |

**IGAZOLT a két CSV-ből:** a Top–1 különbséget mindkét stratégiában T16 okozza. Régen `[r1,r2]`, most `[r2,r1]` a rangsor, miközben a fixture referenciája `r1`. A dokumentum `item_code=CAM-A` értéke r1-re, az `inventory_number=INV-CAM-B` r2-re mutat; mindkét eredmény konfliktusos, kiválasztott rekord nélkül. A jelenlegi engine a pontos leltári találatot sorolja előre. Így a rangsormetrika csökkenése összhangban van az elsődleges azonosító prioritásával, nem új téves automatikus elfogadás.

I07 rangsora is változott `[r1,r2]`→`[r1]`, de az első találat nem. I12 hybrid listájának további tagjai szintén módosultak. **A szakdolgozat megadott Top–1 számaihoz B5 a releváns állomány.** Az októberi futásidejét nem szabad novemberi Top–1 értékekkel egy mérésként közölni.

### 3.6. Időmérés

B2 `evaluate_case` öt ismétlésben futtatja a valódi reconciliation-logikát, fixture-repositoryval. Az időktől megtisztított döntési kimenetek azonosságát is ellenőrzi. Az eredménymezők egyik ismétlésből származnak; az időminták mind az ötből. `perf_counter` alapú milliszekundumos részidők készülnek. Nincs külön benchmark-warmup vagy véletlen sorrendű stratégiaütemezés a runnerben.

| Test részhalmaz, `timings_ms.total` | Exact-only | Hybrid |
|---|---:|---:|
| Minták | 64 × 5 = 320 | 64 × 5 = 320 |
| Átlag, ms | 0,726305 | 1,437258 |
| Medián, ms | 0,544800 | 0,870850 |
| p95, ms | 1,365100 | 1,693700 |
| Mintaszórás, ms, újraszámolt `n−1` nevezővel | 0,740304 | 4,304603 |
| Minimum / maximum, ms | 0,162700 / 6,307900 | 0,159000 / 36,001000 |

**IGAZOLT:** az átlag, medián és p95 megfelel B5-nek; a szórást, minimumot és maximumot B4 nyers mintáiból számoltam. A p95 nearest-rank módszerű: rendezett mintában `ceil(0,95·n)`-edik elem. A szórás a különböző nehézségű esetek és az ismétlések együttes szórása, nem egyetlen dokumentum megismételhetőségi hibája vagy konfidenciaintervallum. A hybrid maximuma is mutatja, miért kevés önmagában az átlag.

Ezek a számok **nem** teljes Docling→LLM→PostgreSQL végponttól végpontig idők. A külön A7 `performance.json` 1/10/100 logikai oldalas próbája is előállított mezőadatokat használ; 5 ismétlés átlagát és maximumát közli, egyedi időmintákat nem. Abból szórás nem számolható vissza.

### 3.7. Az összes eltérő kimenetű benchmarkeset

**IGAZOLT:** B4-ben 32 esetnél van eltérés a két stratégia között az itt ellenőrzött nem időalapú kimeneteken: 5 calibration, 27 test. A táblázat a rangsort, kiválasztást, státuszt, javaslatot, review-t, mezőeltérést és keresési teljességet/utat hasonlítja. A `kiv.` a kiválasztott fixture-rekord; `∅` üres rangsor. A nagy I12-listát elemszámmal rövidítem; a teljes sorrend B4-ben megmaradt. Az összes többi eset ezen kimenetei azonosak.

| Eset / halmaz | Bemeneti helyzet | Exact-only | Hybrid | Eltérés részlete |
|---|---|---|---|---|
| C03 / calibration | Név és telephely alapján valószínű, de nem bizonyított azonosság. | `INSUFFICIENT_DATA`; kiv.: –; rang: ∅ | `LIKELY_MATCH`; kiv.: r1; rang: r1 | rangsor, kiválasztás, státusz, teljesség, keresési út; út: not_searched → full_table |
| C05 / calibration | Üres szintetikus leltár, új azonosító és eszköznév. | `NO_MATCH`; kiv.: –; rang: ∅ | `NO_MATCH`; kiv.: –; rang: ∅ | javaslat, keresési út; út: exact_identifiers → full_table; új hybrid javaslat: `CREATE_RECORD_CANDIDATE` + review |
| C06 / calibration | Két külön sor osztozik ugyanazon nem egyedi leltári számon. | `AMBIGUOUS_MATCH`; kiv.: –; rang: r1, r2 | `AMBIGUOUS_MATCH`; kiv.: –; rang: r1, r2 | keresési út; út: exact_identifiers → full_table |
| C07 / calibration | Egy karakter elírás a névben, a helyszín egyezik. | `INSUFFICIENT_DATA`; kiv.: –; rang: ∅ | `LIKELY_MATCH`; kiv.: r1; rang: r1 | rangsor, kiválasztás, státusz, mezőeltérés, teljesség, keresési út; út: not_searched → full_table; a név különböző szövege mezőeltérésként is látható |
| C08 / calibration | Leltári szám és cikkszám két külön rekordra mutat. | `CONFLICTING_DATA`; kiv.: –; rang: r1, r2 | `CONFLICTING_DATA`; kiv.: –; rang: r1, r2 | keresési út; út: exact_identifiers → full_table |
| T10 / test | Névbeli karaktercsere, egyező helyszín és üzembe helyezési dátum. | `INSUFFICIENT_DATA`; kiv.: –; rang: ∅ | `NO_MATCH`; kiv.: –; rang: r1 | rangsor, státusz, teljesség, keresési út; út: not_searched → full_table |
| T11 / test | Szavak sorrendje változott, a modellazonosító megmaradt. | `INSUFFICIENT_DATA`; kiv.: –; rang: ∅ | `LIKELY_MATCH`; kiv.: r1; rang: r1 | rangsor, kiválasztás, státusz, mezőeltérés, teljesség, keresési út; út: not_searched → full_table; a név különböző szövege mezőeltérésként is látható |
| T12 / test | 5540 és 5550 külön modell; magas névhasonlóság nem bizonyít azonosságot. | `INSUFFICIENT_DATA`; kiv.: –; rang: ∅ | `NO_MATCH`; kiv.: –; rang: r1 | rangsor, státusz, teljesség, keresési út; út: not_searched → full_table |
| T13 / test | Azonos név és helyszín mellett két külön fizikai eszköz. | `INSUFFICIENT_DATA`; kiv.: –; rang: ∅ | `AMBIGUOUS_MATCH`; kiv.: –; rang: r1, r2 | rangsor, státusz, teljesség, keresési út; út: not_searched → full_table |
| T14 / test | Azonos típus, két város; helyszín csak kiegészítő bizonyíték. | `INSUFFICIENT_DATA`; kiv.: –; rang: ∅ | `LIKELY_MATCH`; kiv.: r1; rang: r1, r2 | rangsor, kiválasztás, státusz, teljesség, keresési út; út: not_searched → full_table |
| T15 / test | Név és aktiválási dátum alapján elkülöníthető beszerzések. | `INSUFFICIENT_DATA`; kiv.: –; rang: ∅ | `LIKELY_MATCH`; kiv.: r2; rang: r2, r1 | rangsor, kiválasztás, státusz, teljesség, keresési út; út: not_searched → full_table |
| T16 / test | Mindkét létező azonosító külön rekordhoz tartozik. | `CONFLICTING_DATA`; kiv.: –; rang: r2, r1 | `CONFLICTING_DATA`; kiv.: –; rang: r2, r1 | keresési út; út: exact_identifiers → full_table |
| T18 / test | Az INV-00125 nem olvadhat össze az INV-125 azonosítóval. | `NO_MATCH`; kiv.: –; rang: ∅ | `NO_MATCH`; kiv.: –; rang: ∅ | javaslat, keresési út; út: exact_identifiers → full_table; új hybrid javaslat: `CREATE_RECORD_CANDIDATE` + review |
| T19 / test | Azonosító kisbetűje nem normalizálható nagybetűvé üzleti szabály nélkül. | `NO_MATCH`; kiv.: –; rang: ∅ | `NO_MATCH`; kiv.: –; rang: ∅ | javaslat, keresési út; út: exact_identifiers → full_table; új hybrid javaslat: `CREATE_RECORD_CANDIDATE` + review |
| T20 / test | A kötőjel az azonosító része, nem dobható el. | `NO_MATCH`; kiv.: –; rang: ∅ | `NO_MATCH`; kiv.: –; rang: ∅ | javaslat, keresési út; út: exact_identifiers → full_table; új hybrid javaslat: `CREATE_RECORD_CANDIDATE` + review |
| T21 / test | Teljes keresés üres leltárban, elegendő új rekordadat. | `NO_MATCH`; kiv.: –; rang: ∅ | `NO_MATCH`; kiv.: –; rang: ∅ | javaslat, keresési út; út: exact_identifiers → full_table; új hybrid javaslat: `CREATE_RECORD_CANDIDATE` + review |
| T22 / test | Új eszköz meglévő, eltérő kategóriájú leltárrekordok mellett. | `NO_MATCH`; kiv.: –; rang: ∅ | `NO_MATCH`; kiv.: –; rang: ∅ | javaslat, keresési út; út: exact_identifiers → full_table; új hybrid javaslat: `CREATE_RECORD_CANDIDATE` + review |
| T23 / test | Csak új cikkszám alapján nem indokolt teljes újrekord-javaslat. | `NO_MATCH`; kiv.: –; rang: ∅ | `NO_MATCH`; kiv.: –; rang: ∅ | keresési út; út: exact_identifiers → full_table |
| T39 / test | Azonosítóba írt SQL töredék egyszerű adat; nem egyezik normál kulccsal. | `NO_MATCH`; kiv.: –; rang: ∅ | `NO_MATCH`; kiv.: –; rang: ∅ | javaslat, keresési út; út: exact_identifiers → full_table; új hybrid javaslat: `CREATE_RECORD_CANDIDATE` + review |
| T41 / test | Nincs igazolt egyedi kulcs; egy látható egyezés nem biztos rekordazonosítás. | `LIKELY_MATCH`; kiv.: r1; rang: r1 | `LIKELY_MATCH`; kiv.: r1; rang: r1 | keresési út; út: exact_identifiers → full_table |
| T42 / test | Azonos leltári szám két fizikai eszközön, eltérő stabil kulcsokkal. | `AMBIGUOUS_MATCH`; kiv.: –; rang: r1, r2 | `AMBIGUOUS_MATCH`; kiv.: –; rang: r1, r2 | keresési út; út: exact_identifiers → full_table |
| T45 / test | Betűhiba a gyártónévben, változatlan modell és helyszín. | `INSUFFICIENT_DATA`; kiv.: –; rang: ∅ | `LIKELY_MATCH`; kiv.: r1; rang: r1 | rangsor, kiválasztás, státusz, mezőeltérés, teljesség, keresési út; út: not_searched → full_table; a név különböző szövege mezőeltérésként is látható |
| T46 / test | Pontos eszköznév és dátum, helyszín nélkül. | `INSUFFICIENT_DATA`; kiv.: –; rang: ∅ | `LIKELY_MATCH`; kiv.: r1; rang: r1 | rangsor, kiválasztás, státusz, teljesség, keresési út; út: not_searched → full_table |
| T48 / test | Két hasonló nevű kandidáns ugyanazon helyszínen; a kis eltérés nem döntő. | `INSUFFICIENT_DATA`; kiv.: –; rang: ∅ | `AMBIGUOUS_MATCH`; kiv.: –; rang: r1, r2 | rangsor, státusz, teljesség, keresési út; út: not_searched → full_table |
| I02 / test | UNIQUE nélkül a helyszíneltérés csak ellenőrizendő lehetőség. | `LIKELY_MATCH`; kiv.: r1; rang: r1 | `LIKELY_MATCH`; kiv.: r1; rang: r1 | keresési út; út: exact_identifiers → full_table |
| I04 / test | Duplikált leltári számot egyedi cikkszám mellett sem választunk önkényesen. | `AMBIGUOUS_MATCH`; kiv.: –; rang: r1, r2 | `AMBIGUOUS_MATCH`; kiv.: –; rang: r1, r2 | keresési út; út: exact_identifiers → full_table |
| I06 / test | A vezető nullák megkülönböztetik az azonosítót. | `NO_MATCH`; kiv.: –; rang: ∅ | `NO_MATCH`; kiv.: –; rang: ∅ | keresési út; út: exact_identifiers → full_table |
| I09 / test | Hiányzó leltári számnál a leíró adatok kereshetők, de nem bizonyítanak azonosságot. | `INSUFFICIENT_DATA`; kiv.: –; rang: ∅ | `LIKELY_MATCH`; kiv.: r1; rang: r1 | rangsor, kiválasztás, státusz, teljesség, keresési út; út: not_searched → full_table |
| I10 / test | Névelírásból csak valószínű egyezés készül. | `INSUFFICIENT_DATA`; kiv.: –; rang: ∅ | `LIKELY_MATCH`; kiv.: r1; rang: r1 | rangsor, kiválasztás, státusz, mezőeltérés, teljesség, keresési út; út: not_searched → full_table; a név különböző szövege mezőeltérésként is látható |
| I12 / test | Egyediség nélkül a részleges fuzzy keresés nem bizonyít globális hiányt. | `LIKELY_MATCH`; kiv.: r0; rang: r0 | `SEARCH_INCOMPLETE`; kiv.: –; rang: r0, r10, r20 … (100) | rangsor, kiválasztás, státusz, teljesség, keresési út; út: exact_identifiers → filtered_subset |
| I15 / test | Új leltári szám és név, teljes keresés, nincs hasonló jelölt. | `NO_MATCH`; kiv.: –; rang: ∅ | `NO_MATCH`; kiv.: –; rang: ∅ | javaslat, keresési út; út: exact_identifiers → full_table; új hybrid javaslat: `CREATE_RECORD_CANDIDATE` + review |
| I16 / test | Hiányzó leltári szám mellett a névben egyező másik rekord blokkolja a létrehozást. | `NO_MATCH`; kiv.: –; rang: ∅ | `NO_MATCH`; kiv.: –; rang: r1 | rangsor, keresési út; út: exact_identifiers → full_table |

**Értelmezés:** T11/T14/T15/T45/T46/I09/I10 esetén a megfelelő név–hely vagy név–dátum kombináció, illetve a fuzzy névegyezés biztosítja a plusz kapcsolatot. T10-ben a T41/T14 számjegyeltérés technikai konfliktus, ezért a helyes ranghely mellett sincs elfogadás. T13 és T48 kétértelmű marad. I12-ben az exact-only `LIKELY_MATCH` helyett a hybrid `SEARCH_INCOMPLETE` eredménye biztonsági tartózkodás. A létrehozási javaslatok csak teljes keresés után jelennek meg; nem történik rekordlétrehozás. A recall növekedése tehát nem minden eset egyirányú javulását jelenti.


## 4. Tesztelési és futtatási környezet

### 4.1. LLM-konfiguráció: kód, jelenlegi környezet és történeti futás

| Elem | Ellenőrzött működés | Bizonyítottság / forrás |
|---|---|---|
| Integráció | OpenAI Python SDK; távoli Chat Completions API, nem helyben futó LLM | IGAZOLT: `llm_service.py`, 59–95. |
| Alapértelmezett szolgáltatói cím | `https://api.openai.com/v1`; az SDK `OPENAI_BASE_URL` felülírást enged | IGAZOLT: telepített `openai/_client.py`, 163–166. A mostani `.env`-ben és auditfolyamatban nincs ilyen felülírás |
| Modellazonosító | Dokumentummodul: `DOCUMENT_LLM_MODEL`, alapérték `gpt-6-luna` | IGAZOLT: `document_processing/config.py`, 30–40. Jelenlegi `.env`/auditfolyamat nem írja felül |
| Modellverzió/snapshot | A kód nem rögzít dátumozott snapshotot; nem menti az API-válasz modellmetaadatait | Tényleges kézi futásonkénti backend/snapshot: NEM IGAZOLHATÓ |
| Temperature / top_p | Nincs elküldve | IGAZOLT: `ask_llm`, 91–94.; numerikus szolgáltatói alapérték nem következik ebből |
| Max output tokens | Nincs beállítva sem `max_tokens`, sem `max_completion_tokens` | IGAZOLT; tényleges szolgáltatói kimeneti limit nem dokumentált |
| Reasoning effort / seed | Nincs elküldve | IGAZOLT; nem szabad konkrét reasoning módot vagy determinisztikus mintavételezést állítani |
| Timeout | Az alkalmazás nem állítja; SDK-default: 600 s, connect 5 s | IGAZOLT a telepített 2.29.0 SDK `_constants.py:9` alapján; nem teljes dokumentumra szóló határidő |
| Transport retry | SDK-default `max_retries=2`; első kísérlettel legfeljebb 3 próbálkozás a retryzható kérésre | IGAZOLT: `_constants.py:10`, `_base_client.py`; hálózati hibák, 408/409/429/5xx és szolgáltatói retry jelzések kezelése |
| JSON-javítás | Pydantic `ValidationError` esetén egy további javító LLM-kérés | IGAZOLT: `llm_json.py::request_json`, 18–29. A második hibás választ nem javítja tovább |
| Strukturált kimenet | JSON-séma a promptban; utána `model_validate_json`; szigorú modellek | IGAZOLT. Nem API-oldali `response_format=json_schema` / Structured Outputs hívás |
| Előzmények | Egy `user` szerepű prompt; külön kérések, nem beszélgetéstörténet | IGAZOLT: `llm_service.py:93` |

Az SDK újrapróbálkozása és a JSON-tartalom javítása két külön mechanizmus. A „kétlépcsős LLM-feldolgozás” nem pontosan két HTTP-kérést jelent: több oldal/chunk, több mapping-batch és esetleges javítás növeli a hívásszámot.

| Lépés | Bemenet és feldolgozás | Kimenet |
|---|---|---|
| 1. Extraction | `extraction_service.py::extract_fields`, 39–70.; PDF-oldalankénti Markdown vagy oldalszám nélküli extraction_text; 12 000 karakteres chunk, 500 karakter átfedés; `document_extraction.txt` | Címke, nyers érték, bizonyíték, `value_origin`, bizonytalansági jelzés; az alkalmazás ellenőrzi a forrást és az előfordulásokat |
| 2. Mapping | `field_mapper.py::map_fields`, 24–64.; legfeljebb 80 nem számítási mező/batch, címke/érték/bizonyíték/oldal és célséma; `document_mapping.txt` | Index→célmező megfeleltetés; explicit alias elsőbbség, célséma- és indexellenőrzés; nyers érték megőrzése |

**IGAZOLT:** mindkettő ugyanazt a `settings.model` értéket adja ugyanannak a `request_json`/`ask_llm` wrappernek. A hívási paraméterek azonosak, a prompt és a válaszséma eltér. A normalizálást ezt követően Python-kód végzi. A számításként jelölt értékek nem kerülnek a nyilvántartott mezők mapping-bemenetébe.

**Történeti korlát:** A5 `before.json` és A3 alapján a `llm_service.py`, `document_processing/config.py`, `llm_json.py` azonos hash-ű a stabilizálás elején és végén. Az extraction prompt hash-e viszont változott; a mapping prompté nem. Ez azonos kódbeli modellalapértéket és megváltozott extraction-utasítást bizonyít, **nem** a kézi futások tényleges API-konfigurációját. M0/M1 és M4 nem rögzít modellt, request ID-t, tokenhasználatot, paraméterlistát vagy teljes szolgáltatói választ. A két kézi kör konkrét modellazonossága **NEM IGAZOLHATÓ**.

### 4.2. Szoftverkörnyezet

| Komponens | Végleges automatizált futás: A3 | Jelenlegi telepítés | Megjegyzés |
|---|---|---|---|
| Python | 3.11.9 | 3.11.9 | A3 + jelenlegi interpreter |
| Docling / docling-core | 2.80.0 / 2.99.0 | Azonos | – |
| docling-ibm-models | 3.15.0 | 3.15.0 | – |
| RapidOCR | 3.3.1 | 3.3.1 | Történeti parsernapló: Torch backend |
| PyTorch / torchvision | 2.14.0 / 0.29.0 | Azonos | Nem bizonyítja önmagában a GPU használatát |
| Pydantic | 2.12.5 | 2.12.5 | – |
| RapidFuzz | 3.14.6 | 3.14.6 | A3-ban `RapidFuzz` néven; B5 is rögzíti |
| Streamlit | 1.51.0 | 1.51.0 | – |
| OpenAI SDK | 2.29.0 | 2.29.0 | – |
| pytest | 8.4.2 | 8.4.2 | requirements-dev csak `>=8,<9` |
| psycopg2-binary | 2.9.11 | 2.9.11 | – |
| pypdf / pypdfium2 | 6.11.0 / 5.13.0 | Azonos | requirements.txt a pypdf-et **6.10.2-re** pineli |
| httpx / python-dotenv | 0.28.1 / 1.2.2 | Azonos | – |
| qdrant-client | 1.20.0 | 1.20.0 | A matching benchmarknak nem komponense |
| PostgreSQL szerver | 18.3, x86_64 Windows, MSVC 19.44.35223, 64 bit | Élő szervert most nem kérdeztem le | A5 `release_run/inventory_matching_pg0/postgres.log` |

**IGAZOLT:** a requirements fájlok nem teljes transzitív lockfile-ok. A vizsgált projektfájlok közt nem találtam ezt a mérést lezáró Docker-/compose-környezetet vagy teljes lockfile-t. A pypdf telepített és előírt verziója eltér; a történeti környezet reprodukálásához A3 pontos csomaglistája szükséges. Ezt az audit nem javította.

**OCR:** `docling_parser.py:30–35` nem állít külön OCR-motort, nyelvet, teljesoldalas kényszerítést vagy gyorsítót. A telepített `PdfPipelineOptions` OCR-je alapból engedélyezett, `OcrAutoOptions` alapú, `force_full_page_ocr=false`; az alkalmazás `generate_parsed_pages=True` értéket kér. A5 köztes parser-diagnosztikai naplója RapidOCR/Torch működést és PP-OCRv4 det/rec, illetve `ch_ptocr_mobile_v2.0_cls_infer.pth` modellt mutat. A végső release log is RapidOCR-modulból eredő figyelmeztetést tartalmaz. Ez a helyi automatizált parserpróbát jellemzi; a kézi körök motor-/eszközkonfigurációját nem naplózza külön.

### 4.3. Hardver és futtatási hely

| Adat | Most közvetlenül kiolvasott érték | Korábbi mérésre állítható? |
|---|---|---|
| CPU | Intel Xeon X5675 @ 3,07 GHz; OS szerint 6 mag / 6 logikai processzor | NEM IGAZOLHATÓ: a korábbi riportok nem rögzítik |
| RAM | 17 177 284 608 bájt, kb. 16 GiB | NEM IGAZOLHATÓ történetileg |
| OS | Windows 10 Home, 10.0.19045, build 19045 | A pontos kiadás/build csak most igazolt; a korábbi PG-napló Windows-platformot bizonyít |
| GPU | NVIDIA Quadro K2000; WMI `AdapterRAM=2147483648`, 2 GiB | NEM IGAZOLHATÓ történetileg; WMI-adat, nem GPU-terhelési mérés |
| Docling/OCR | Az alkalmazást futtató helyi Python-folyamat | A régi parserpróbák helyi futása igazolt; CPU/GPU tényleges munkamegosztása nincs rögzítve |
| PostgreSQL, automatizált tesztek | Helyi, ideiglenes, külön loopback-portú klaszter | IGAZOLT a fixture-ből és PG-logból |
| PostgreSQL, kézi alkalmazás | Mostani `.env`: `localhost:5432`, `inventory_ai_clean` | IGAZOLT jelenlegi konfiguráció; a kézi futások szerver-/séma-snapshotja hiányzik |
| LLM | Kódban távoli API; szolgáltatói hardver nem ismert | Lokális LLM-futtatásra nincs implementációs bizonyíték |

A jelenlegi gép adatait nem nevezem át a novemberi futás hardverkonfigurációjává. A benchmark időadatai a rögzített környezethez tartozó történeti megfigyelések, nem általános teljesítménygaranciák.

### 4.4. Három eltérő vizsgálati eljárás

| Szempont | Automatizált suite | Kézi T01–T15 | Exact-only/hybrid benchmark |
|---|---|---|---|
| Bemenet | `tests/`, fixture-ök, D01/D02, lokális T02, generált OCR-kép | M2 dokumentumváltozatok, M3 referencia; pontos futásonkénti fájlkötés hiányos | B1 strukturált fixture |
| Konfiguráció | requirements, config/schema, helyi modellek, opt-in kapcsolók, környezeti változók | Streamlit, `.env`, dokumentum-/matching settings; futáskori snapshot nincs | B5-ben mentett közös MatchingSettings, `strategy` különbséggel |
| Kimenet | A2–A7, cache XML/log | M0/M1, M4 CSV; teljes debug JSON/screenshotkészlet nincs meg | B4/B5 |
| Forrásverzió | 167 fájlos manifest; jelenleg azonos | Pontos verzió NEM IGAZOLHATÓ; CSV-séma a stabilizált kóddal összhangban | 85 fájlos manifest, aktuálisan azonos |
| Valódi komponens | Python üzleti kód, kiválasztott valódi Docling/OCR, izolált PG, Streamlit AppTest | Jegyzetek szerint kézi alkalmazásfutás; CSV-k valódi exportformátumúak | Normalizálás, repository-keresési algoritmus, scoring/diff/javaslat |
| Helyettesített komponens | LLM-válaszok; egyes parser/repository utak; Qdrant helyi tesztkliensek | Nincs naplózott mock-konfiguráció; a teljes szolgáltatói nyomvonal hiányzik | Parser/LLM nincs; SQL-olvasás fixture-adapter |
| Élő LLM | A4 szerint **0** | KÖVETKEZTETETT az alkalmazásfolyamatból, de kérésenkénti bizonyíték nincs | **0**, kód szerint |
| Ismétlés | A jelentett végső suite egy mentett futás; voltak külön köztes futások | Két értékelt kör, de további újrapróbálások/exportok is vannak | 5/eset/stratégia |
| Idő | 272,363 s suite, testcase részidők; egyetlen futásból ismétlési szórás nem számolható | Nincs egységes esetenkénti időnapló | 3.6. szerinti nyers idők és számított szórás |

**Az A7 `readonly_cases.json` nem a kézi PDF-próba.** A szerződéstesztekből származó előállított mezőadatokat egyeztet valódi read-only PostgreSQL-lel. Ugyanígy az automatizált T15 képgenerált OCR-smoke teszt nem az M2 zajos T15 PDF-je. A2-ben ezek sikere nem igazolja az eredeti kézi PDF teljes feldolgozását.

### 4.5. Futtatási parancsok és reprodukálási korlátok

**Ezeket a parancsokat az audit nem hajtotta végre.** A4 az alábbi végső parancsot tárolja rövidített kimeneti útvonallal:

```powershell
python -X utf8 -B -m pytest -q -p no:cacheprovider --run-docling-pdf --run-matching-postgres --junitxml=.../release_run.xml
```

Az eredeti abszolút shellparancs/összes environment-változó nem maradt fenn ebben a mezőben. A baseline parancsa nincs az XML-ben; az opt-in PDF/PG tesztek kihagyása igazolt. Reprodukálható végső futáshoz a kód alapján szükséges:

```powershell
# Későbbi reprodukálási példa, új kimeneti könyvtárral:
$env:STABILIZATION_T02_PDF = 'C:\Users\vincz\Downloads\T02_document.pdf'
$env:CLEAN_INVENTORY_REPORT_DIR = '<új futási könyvtár>\clean_inventory'
$env:MATCHING_BENCHMARK_OUTPUT = '<új futási könyvtár>\inventory_search_benchmark.json'
.\venv\Scripts\python.exe -X utf8 -B -m pytest -q -p no:cacheprovider --run-docling-pdf --run-matching-postgres --junitxml='<új futási könyvtár>\test_results.xml'
```

Szükséges a helyi Docling-modellkészlet, PostgreSQL `initdb`/`pg_ctl` (alapértelmezett keresési hely: PostgreSQL 18; felülírás: `MATCHING_TEST_PG_BIN`), valamint a megadott T02. Az opt-in PG-tesztek **ideiglenes adatbázisba írnak**, így nem részei a jelenlegi kizárólag olvasási auditnak. Az aktuális környezetből való újrafuttatás nem garantálja előre az 515-ös eredményt.

A benchmark módszerét a következő parancs reprodukálja, külön új kimenettel (`scripts/evaluate_matching.py:9–17`):

```powershell
.\venv\Scripts\python.exe -X utf8 -B -m scripts.evaluate_matching --dataset tests/fixtures/matching_evaluation.json --repeats 5 --output '<új futási könyvtár>\matching'
```

A korábbi konkrét shellparancs helyett ez az ellenőrzött CLI-ből és a riport `repeats=5` értékéből összeállított **reprodukálási parancs**. Nem szükséges élő LLM, PostgreSQL vagy Qdrant. Kimenet: `matching_metrics.json`, `matching_cases.csv`.

A kézi eljárás aktuális belépési pontja:

```powershell
.\venv\Scripts\python.exe -m streamlit run app/web/simple_server.py --server.address 127.0.0.1 --server.port 8501
```

Dokumentum feltöltése → `Analyze document` → `Egyeztetés az adatbázissal`, CSV-exportok. Ez a jelenlegi kóddal összhangban álló eljárás, nem a két régi kézi kör parancsának bizonyítéka. A böngészős futásokhoz szükséges lett volna dokumentumhash + futásazonosító + forrásmanifest + API-metaadat + teljes ProcessingResult/ReconciliationResult mentése. A meglévő CSV-k ezt csak részben pótolják.

## 5. Automatizált tesztek darabszámának elemzése

### 5.1. XML-ekből újraszámolt eredmények

Az azonosító az XML `testcase.classname + "::" + testcase.name` párja, a parametrizált suffixet is megtartva. A tesztfüggvények helyett a ténylegesen lefuttatott parametrizált testcase-eket számoltam. Egyik vizsgált XML-ben sincs ismétlődő ilyen azonosító.

| Tulajdonság | Baseline A1 | Végleges A2 |
|---|---:|---:|
| Timestamp | 2026-11-14 22:06:31.755082 +01:00 | 2026-11-14 22:43:05.194567 +01:00 |
| Összes testcase | 428 | 515 |
| PASS | 344 | 515 |
| SKIP | 84 | 0 |
| Failure / error | 0 / 0 | 0 / 0 |
| Suite-idő | 41,523 s | 272,363 s |

**IGAZOLT:** `|A∩B|=424`, `|A−B|=4`, `|B−A|=91`. A közös halmazban 340 PASS→PASS, 84 SKIP→PASS. A végleges darabszám: **424 + 91 = 515**. A kezdeti darabszám: **424 + 4 = 428**. Nettó növekedés: **87**.

### 5.2. A négy korábbi, ma más azonosítójú eset

Mind a négy korábbi testcase **PASS** volt, nem kihagyott vagy bukó teszt.

| Eredeti fájl és testcase | Végleges megfelelő | Bizonyítható változás |
|---|---|---|
| `tests/test_document_processing.py::test_duplicate_across_pages_keeps_first_page` | `test_duplicate_across_pages_preserves_each_occurrence` | Git diff: 1 mező / első oldal helyett 2 mező, mindkét oldal és külön occurrence_id elvárás. Szemantikai változás is, nem pusztán névcsere. |
| `tests/test_inventory_identity.py::test_T10_conflicting_identifiers_keep_both_candidates_and_block_exact` | `test_T10_conflicting_identifiers_preserve_primary_identity_and_block_acceptance` | Git diff: két jelölt és secondary lookup helyett elsődleges leltári rekord megtartása, egy jelölt, `identified_record`, `critical_conflict_fields=['item_code']`, secondary lookup nélkül. Konfliktuskezelés megmarad. |
| `tests/test_financial_normalization.py::test_invalid_or_ambiguous_money_stays_invalid[326000 HUF]` | `test_financial_precision_sign_and_valid_formats[326000 HUF-integer-326000]` | A korábbi XML-ben még az érvénytelen minták között szerepelt; a végső tesztben szabályos HUF utótagú egész szám, elvárt 326000. Áthelyezett paraméteres teszt. |
| `tests/test_detailed_single_asset.py::test_asset_tables_keep_multiple_asset_protection[...-True]` | Ugyanaz a paraméteres táblázat `...-False` elvárással | A táblázat két sora ugyanazt az L-1 azonosítót, de LIB/NIK helyet tartalmazza. A várt többeszközös jelzés True→False: egy eszköz belső eltérése, nem két eszköz. |

A negyedik testcase pontos táblázati paramétere:

```text
| Eszköz | Leltári szám | Helyszín |
|---|---|---|
| Dell | L-1 | LIB |
| Dell | L-1 | NIK |
```

**Git-bizonyíték:** `git diff a7bd427 9f781ab -- tests/test_document_processing.py tests/test_inventory_identity.py` mutatja a két függvény átnevezését és módosult assertionjeit. A másik két tesztfájl az a7bd427 commitban még nincs; a baseline előtt már létezett munkakönyvtári példányukat A5 `before.json` hash-ei és A1 testcase-nevei igazolják. A `9f781ab35190e23a80fed083e95323cdd8491612` commit tartalmazza a végső állapotot. **A két akkor még nem commitolt fájl teljes baseline-szövege pusztán a Gitből nem állítható vissza**; a paraméter-/elvárásváltozás az XML-ekből és a végső forrásból ellenőrizhető.

### 5.3. Kihagyások és új tesztek

| Baseline skip oka | Darab | Végleges állapot |
|---|---:|---|
| `Real PDF conversion requires --run-docling-pdf` | 2 | PASS: `test_existing_d01_d02_actual_documents[pdf-D01]`, `[pdf-D02]` |
| `Enable --run-docling-pdf to download/use the PDF models` | 1 | PASS: `tests.test_docling_pdf_smoke::test_real_pdf` |
| `Enable --run-matching-postgres for an isolated real PostgreSQL cluster` | 81 | Mind a 81 közös azonosító PASS |

Forrás: A1 `skipped.message`, A2 azonos testcase-ek; kapcsolók: `tests/conftest.py:12–17`, PostgreSQL-fixture: `tests/test_matching_postgres.py`.

| Csak a végleges XML-ben szereplő tesztfájl-csoport | Új azonosító |
|---|---:|
| `test_document_stabilization.py` | 81 |
| `test_stabilization_pdf.py` | 4 |
| `test_stabilization_postgres.py` | 2 |
| A fenti négy lecserélt/átnevezett testcase új azonosítója | 4 |
| **Összesen** | **91** |

A teljes 91 elemű névjegyzék a jelentés végén található, közvetlenül az XML-különbségből. A 81 stabilizálási testcase jelentős része parametrizált szám-, egység-, dátum- és címkeellenőrzés; nem 81 külön dokumentum.

### 5.4. A 424 közös teszt összehasonlításának értelmezése

**IGAZOLT:** név szerinti halmaz- és státuszátmenetként a 424 helyes. **Nem igazolt**, hogy mind a 424 teszt kódja és elvárása változatlan volt. Ellenpélda a változatlan nevű `test_merge_duplicates_keeps_different_values`: a Git diff szerint az elvárt elemszám 2-ről 8-ra módosult, forráselőfordulási assertionnel kiegészítve (`test_document_processing.py:81–85`).

A „javítások 84 hibás tesztet sikeressé tettek” állítás hibás: ezek **kihagyott** tesztek voltak. A végső futás több integrációs ágat kapcsolt be és több/átdolgozott tesztet futtatott. A baseline futtatott 344 tesztje is sikeres volt. A 344→515 változás ezért elsősorban lefedettség- és futtatásikonfiguráció-változást bizonyít, önmagában nem hibaarány-csökkenést.

<!-- MANUAL_ANALYSIS -->
