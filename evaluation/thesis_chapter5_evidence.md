# InventoryAI – Automatizált tesztek és mérési bizonyítékok összesítő dokumentációja

**Ellenőrzés dátuma: 2026-11-15.** Ez műszaki bizonyítékgyűjtemény az 5. szakdolgozati fejezethez, nem kész szakdolgozati szöveg. A meglévő forrásokat és futási artefaktumokat vizsgáltuk; új pytest-, benchmark-, LLM-, embedding-, PostgreSQL- vagy Qdrant-futás nem történt.

**Fő eredmény:** a végső napló igazolja az **515 PASS / 0 failure / 0 error / 0 skipped / 14 warning / 272,37 s** futást. Ettől külön mérés a felhasználó második kézi PDF-köre: **11 PASS / 3 PARTIAL / 1 FAIL**. Az automatizált sikerek nem írják felül a kézi T08 FAIL és T10/T14/T15 PARTIAL minősítéseket.

Kapcsolódó új állományok: [teljes tesztleltár CSV](thesis_test_inventory.csv), [ellenőrzött metrikák JSON](thesis_test_metrics.json), [forrás-, napló- és parancsjegyzék](thesis_evidence_index.md). A CSV 515 végső node-ot, 4 csak a baseline-ban szereplő node-ot és 6 kézi segédprogramot sorol fel, összesen 525 sorban. A 6 segédprogram nem sikeresen lefutott pytest-teszt.

## 1. Bizonyítási módszer és verzió

| Jelölés | Jelentés ebben az auditban |
|---|---|
| VERIFIED_FROM_LOG | Tényleges XML, JSON, CSV vagy konzolnapló tartalmából ellenőrizve. |
| VERIFIED_FROM_SOURCE | A jelenlegi forrásból ellenőrzött működés/beállítás. |
| VERIFIED_FROM_TEST | Meglévő tesztbemenet és assertion alapján igazolt vizsgálati hatókör; a sikeres végrehajtást külön a JUnit bizonyítja. |
| REPORTED_ONLY | Korábbi beszámoló állítása, független alátámasztás nélkül. |
| USER_MANUAL_RESULT | A felhasználó által közölt kézi mérés; nem minősítettük újra. |
| NOT_AVAILABLE | A szükséges bizonyíték nem érhető el. |

Az XML-eket tényleges `testcase` elemek szerint számoltuk, a tesztfüggvényeket Python AST-ből, importálás és tesztgyűjtés nélkül. A CSV node ID-jai a JUnit `classname` és `name` értékeiből rekonstruált pytest-azonosítók. Paraméterváltozatok külön node-ok. Az AST-ben talált 222 `test_*` függvénydefiníció nem 222 független üzleti forgatókönyv: egy függvény lehet paraméterezett, másik több ellenőrzést végezhet. A CSV `source_sha256`, sorhely és assertion-sor oszlopa a **mai** forrásra vonatkozik, nem a régi baseline-fájl tartalmának rekonstrukciója; az eltűnt függvényeknél a mai sorhely üres.

Aktív branch: **main**; HEAD: **3d1b4db2c58826f0a54978a08676306ee198df23**. A feladat kezdetén tiszta munkakönyvtár. A november 14-i futási környezet a korábbi **a7bd4278aaa4a7da6aa7375ff1741c6e9107ab83** HEAD-et jegyezte fel, munkakönyvtári fejlesztésekkel. Nem állítjuk, hogy az 515 teszt a mai commit SHA-ján futott: a kapcsolatot a mentett fájlhash-ek bizonyítják. [Forrásmanifest](stabilization_2026-11-14/source_environment.json); VERIFIED_FROM_LOG.

| Most újraellenőrzött hash-lánc | Egyezés a mai fájlokkal |
|---|---:|
| Végső suite forrás-/teszt-/fixture-manifestje | 167/167 |
| Új 74 esetes matchingbenchmark forrásmanifestje | 85/85 |
| Új clean PostgreSQL-mérés forrásmanifestje | 90/90 |
| Végső futás artefaktumhash-jegyzéke | 12/12 |

Bájtpontos SHA-256 összehasonlítás történt, sorvég-normalizálás nélkül. A manifest a felsorolt fájlokat fedi le; nem bizonyítja a teljes operációs rendszer, hardver, külső API vagy az összes OCR-modellsúly azonosságát. A régi, októberi 63/84 fájlos manifestekre vonatkozó auditot nem terjesztjük ki automatikusan a stabilizált implementációra.

## 2. Tesztkörnyezet és konfiguráció

### 2.1. Ellenőrzött technológiai stack

| Összetevő | Igazolt állapot | Bizonyíték |
|---|---|---|
| Python | 3.11.9 | `source_environment.json`; VERIFIED_FROM_LOG |
| Alkalmazás | Python szolgáltatásmodulok, Streamlit felület; nincs szükség külön REST backendre a vizsgált útvonalhoz | `app/web/simple_server.py`, `app/orchestration/orchestrator.py`; VERIFIED_FROM_SOURCE |
| Streamlit | 1.51.0; `streamlit.testing.v1.AppTest` | Csomaglista, UI-tesztek; LOG/TEST |
| PostgreSQL tesztszerver | **18.3**, x86_64-windows, MSVC 19.44.35223, 64 bit | `.cache/stabilization_2026-11-14/release_run/inventory_matching_pg0/postgres.log`, első sor; VERIFIED_FROM_LOG |
| DB-kliens | psycopg2-binary 2.9.11 | Csomaglista |
| PDF/DOCX | Docling 2.80.0; docling-core 2.99.0; docling-parse 5.11.0 | Csomaglista, `docling_parser.py` |
| OCR | Docling automatikus OCR-választása; a futásban RapidOCR 3.3.1 | Csomaglista és a RapidOCR-stacket megnevező figyelmeztetés |
| Normalizálás/szerződés | Pydantic 2.12.5; pénzügyi normalizálásban Decimal | `validation_service.py`, modellek, tesztek |
| Fuzzy összevetés | RapidFuzz 3.14.6, név ratio/token_sort_ratio és külön modellütközés-vizsgálat | `candidate_service.py`, `matching_engine.py` |
| AI-kliens | OpenAI SDK 2.29.0 | Csomaglista |
| Vektortár | qdrant-client 1.20.0; az automatizált suite-ban memóriabeli transport | `tests/conftest.py`, csomaglista |
| Tesztfájl (tests/) | Függvény / végső node | Cél | Helyettesítés / tényleges szolgáltatás |
|---|---:|---|---|
| [test_candidate_search.py](../tests/test_candidate_search.py) | 6 / 6 | Kandidánsok sorrendje, limit, ismétlődések és relevancia | Fixture-adatok; nincs külső szolgáltatás |
| [test_chunker.py](../tests/test_chunker.py) | 0 / 0 | Eszközleírások darabolásának kiírása | Helyi; nincs pytest tesztfüggvény |
| [test_detailed_single_asset.py](../tests/test_detailed_single_asset.py) | 7 / 26 | Ötoldalas D01, számítás vs. nyilvántartott érték, magyar pénzösszegek, eszköztáblák, D01/D02 | Mentett parserkimenet/Docling-objektum és valódi PDF/DOCX; LLM stub, fixture repository |
| [test_docling_pdf_smoke.py](../tests/test_docling_pdf_smoke.py) | 1 / 1 | Valódi PDF helyi Docling-feldolgozása | Valódi Docling/modellek; nincs élő LLM vagy DB |
| [test_document_ingestion.py](../tests/test_document_ingestion.py) | 2 / 2 | TXT-olvasás, chunkolás és forrásmetaadat | Helyi szöveg; nincs külső szolgáltatás |
| [test_document_processing.py](../tests/test_document_processing.py) | 22 / 41 | JSON-szerződés/javítás, extraction, mapping, normalizálás, parseradapter, DOCX, Streamlit | LLM/converter stubok; egy valódi DOCX; AppTest; nincs élő API |
| [test_document_regression.py](../tests/test_document_regression.py) | 2 / 4 | Meglévő három kérdésútvonal és RAG-feltöltés adatfolyama | Routing/SQL/LLM/embedding és init_collection/upsert mock; nincs élő szolgáltatás |
| [test_document_stabilization.py](../tests/test_document_stabilization.py) | 18 / 81 | T01–T15 szerződések, előfordulások, export, OCR-bizonytalanság, aliasok, csoportok | Előre megadott mezők/fixture repository; AppTest; nincs PDF-olvasás vagy élő LLM |
| [test_financial_normalization.py](../tests/test_financial_normalization.py) | 5 / 69 | Ft/HUF, Unicode szóköz, csoportosítás, előjel, kétértelmű és hibás számok | Helyi normalizálás; nincs külső szolgáltatás |
| [test_guardrails.py](../tests/test_guardrails.py) | 2 / 2 | SQL LIMIT hozzáadása és meglévő korlát megőrzése | Helyi SQL-szöveg; nincs DB |
| [test_ingestion.py](../tests/test_ingestion.py) | 0 / 0 | ingest_devices kézi meghívása | Élő embedding és Qdrant-írás lehetséges; nincs pytest tesztfüggvény |
| [test_injection_cases.py](../tests/test_injection_cases.py) | 2 / 2 | Tiltott utasításminta és normál kérdés felismerése | Helyi szövegellenőrzés; nincs LLM |
| [test_inventory_clean_integration.py](../tests/test_inventory_clean_integration.py) | 11 / 63 | Clean betöltés/rollback/constraint, 16 eset, 32 dokumentum olvasása, D01/D02 feldolgozás, reader role | Saját ideiglenes valódi PostgreSQL; valódi Docling; LLM/embedding stub; helyi Qdrant; AppTest |
| [test_inventory_data_generator.py](../tests/test_inventory_data_generator.py) | 11 / 35 | Seed, eloszlás, korrupció, CSV/JSON/manifest, PDF/DOCX generátor, referencia | Helyi generálás és fixture repository; nincs külső szolgáltatás |
| [test_inventory_identity.py](../tests/test_inventory_identity.py) | 19 / 27 | Leltári elsődleges azonosítás, kulcsütközés, duplikátum, részleges keresés, karakterhűség | Fixture repository; nincs élő PostgreSQL vagy LLM |
| [test_inventory_scalability.py](../tests/test_inventory_scalability.py) | 1 / 1 | 10000 sor; két párhuzamos betöltő; exact keresés | Saját ideiglenes valódi PostgreSQL; nincs LLM |
| [test_inventory_seed_loader.py](../tests/test_inventory_seed_loader.py) | 4 / 10 | Céladatbázis/alkalmazás-jóváhagyás, környezeti ütközés, titokmentes hiba | Kapcsolat/CLI helyettesítések; nincs termelési DB |
| [test_llm_service.py](../tests/test_llm_service.py) | 4 / 14 | API-paraméterek, modellmegőrzés, 401/egyéb hibatípusok és titokvédelem | Mock OpenAI; nincs valódi API-hívás |
| [test_matching_evaluation.py](../tests/test_matching_evaluation.py) | 2 / 2 | 74 fixture-eset, diszjunkt részek, két stratégia, JSON/CSV kiírás | Fixture SQL-olvasások; valódi matching; nincs élő API/PG |
| [test_matching_evaluation_metrics.py](../tests/test_matching_evaluation_metrics.py) | 10 / 10 | TP/FP/FN, abstention, P@k/R@k, eltérésazonosság, p95, üres metrika | Kézzel megadott Observation; nincs külső szolgáltatás |
| [test_matching_postgres.py](../tests/test_matching_postgres.py) | 16 / 17 | Read-only, paraméterezés, kulcsok, timeout, migrációk, DOCX→PG→UI, 4000 soros benchmark | Saját ideiglenes PostgreSQL; valódi DOCX; LLM stub; AppTest |
| [test_model_manuals.py](../tests/test_model_manuals.py) | 12 / 20 | Pontos modellpár, provenance, hiány/hibás pár, idempotencia, 40 régi pont megőrzése | Memóriabeli Qdrant, rögzített vektor és LLM stub; opcionális helyi gyártói PDF-ek |
| [test_parser.py](../tests/test_parser.py) | 0 / 0 | devices.txt kézi parserpróba | Helyi; nincs pytest tesztfüggvény |
| [test_rag.py](../tests/test_rag.py) | 0 / 0 | RAG kézi kérdéspróba | Élő embedding/LLM/Qdrant lehetséges; nincs pytest tesztfüggvény |
| [test_reconciliation_domain.py](../tests/test_reconciliation_domain.py) | 29 / 38 | Pontozás/vétó, eltérés/javaslat, hiány/NULL, bizonyíték, részleges keresés, változatlanság | Fixture repository; nincs élő API vagy DB |
| [test_reconciliation_ui.py](../tests/test_reconciliation_ui.py) | 11 / 18 | Gomb/session/cache, státuszok, hibából újrapróbálás, feltöltés invalidálása, javaslatok | Streamlit AppTest; feldolgozás/egyeztetés helyettesítve; nincs böngészős kézi futás |
| [test_record_repository.py](../tests/test_record_repository.py) | 14 / 14 | Tranzakció, SQL-kötés, séma/korlát/timeout, erőforrászárás, biztonságos hiba | Fake cursor/connection; nincs valódi PostgreSQL |
| [test_retriever.py](../tests/test_retriever.py) | 0 / 0 | Szemantikus keresés kézi próbája | Élő embedding/Qdrant lehetséges; nincs pytest tesztfüggvény |
| [test_router.py](../tests/test_router.py) | 0 / 0 | SQL/RAG/HYBRID kérdésrouting kézi próbája | Élő LLM lehetséges; nincs pytest tesztfüggvény |
| [test_sql_validator.py](../tests/test_sql_validator.py) | 4 / 4 | SELECT elfogadás; DELETE, DROP és komment elutasítás | Helyi SQL-szűrő; nincs DB |
| [test_stabilization_pdf.py](../tests/test_stabilization_pdf.py) | 4 / 4 | Natív OCR-provenance, valódi ötlapos T02, önálló képalapú OCR-próba | 2 adapterteszt + 2 valódi Docling PDF/OCR; LLM stub, fixture SQL |
| [test_stabilization_postgres.py](../tests/test_stabilization_postgres.py) | 2 / 2 | Elsődleges konfliktus limitfüggetlensége, másodlagos találatok rangsorolása | Saját ideiglenes valódi PostgreSQL |
| [test_streamlit_environment.py](../tests/test_streamlit_environment.py) | 1 / 2 | Projekt .env betöltése a kliensmodulok inicializálása előtt | Izolált subprocess és importstubok; nem élő kapcsolatpróba |

### 3.1. Kategória szerinti hatókör

| Fájlokhoz rendelt kategória | Fájl | Végső node |
|---|---:|---:|
| SQL/RAG/HYBRID | 3 | 87 |
| UI | 5 | 220 |
| biztonság | 13 | 296 |
| integráció | 13 | 218 |
| kiértékelés | 2 | 12 |
| manuális segéd | 6 | 0 |
| regresszió | 11 | 314 |
| teljesítmény | 2 | 18 |
| unit | 16 | 375 |

A címkék átfednek: például egy valódi PostgreSQL-teszt egyszerre integrációs és biztonsági vizsgálat. A fenti kategóriaszámok a címkézett fájlok összes node-ját adják, nem egymást kizáró tesztcsoportok vagy állításonkénti lefedettségi százalékok. Mind az 515 végső node PASS; a hat kézi segédprogram futására ebből nem következik eredmény.

| Követelmény/cél | Konkrét ellenőrzés és határ |
|---|---|
| Mezőnév és értéknormalizálás | `test_document_stabilization::test_explicit_aliases`, `test_quantities`, `test_dates`; `test_document_processing::test_normalization`. Előre adott értékek, nem LLM-pontosság. |
| Magyar pénz és negatív érték | `test_financial_normalization::test_grouped_money_with_ft_retains_raw_evidence`, `test_invalid_or_ambiguous_money_stays_invalid`; `test_detailed_single_asset::test_recorded_signed_amount_is_never_absolute_valued`. Szóköz/NBSP/keskeny NBSP, Ft/HUF, előjel és raw evidence megőrzése. |
| Számítás és mezőérték | `test_calculation_only_is_not_promoted_to_recorded_financial_value`: a calculation címkézett kivonás nem kerül pénzügyi mezőként mappingre. A címkézés helyességének élő LLM-mérése ettől külön feladat. |
| Elírás és rangsorolás | `test_inventory_identity`, `test_candidate_search`, `test_stabilization_postgres::test_live_secondary_query_ranks_support_before_limit`; nincs O→0 automatikus egyediazonosító-javítás. |
| Csoportok és előfordulások | `test_document_stabilization::test_same_model_separate_inventory_ids_never_merge`, `test_unassigned_field_stays_visible_and_blocks_acceptance`; ugyanaz a modell külön leltári számokkal külön csoport. |
| OCR-biztonság | `test_uncertain_ocr_never_produces_proven_difference_or_update`, `test_high_confidence_ocr_difference_still_needs_image_verification`; nem általános OCR-felismerési pontosságmérés. |
| Export | `test_csv_contains_occurrences_groups_and_deduplicated_differences`; szigorú modell JSON roundtrip a T01–T15 tesztben; benchmark CSV/JSON-kiírás `test_matching_evaluation` alatt. |
| UI | `test_reconciliation_requires_click_and_is_cached_across_reruns`, `test_upload_callback_clears_analysis_and_reconciliation`, `test_all_statuses_render_without_hiding_review`, `test_streamlit_internal_conflict_and_multiasset_results`. AppTest és session-adatok; nem teljes böngészős feltöltési automatizálás. |
| Hibák/titokvédelem | `test_llm_service::test_errors_are_specific_and_do_not_expose_provider_body`, `test_record_repository::test_connection_failure_has_safe_app_error`; kontrollált hibaobjektumok. |

A teljes függvénynevek `tests/<fájlnév>.py` alatt találhatók; az elérési út/node és assertion-sorok a CSV-ben kereshetők. Bizonyíték: VERIFIED_FROM_TEST, végrehajtás: VERIFIED_FROM_LOG.

## 4. A végső futás és a figyelmeztetések

| Mutató | Ellenőrzött érték | Bizonyíték |
|---|---:|---|
| Összes testcase | 515 | `stabilization_2026-11-14/test_results.xml` elemei és suite attribútumai |
| PASS / failure / error / skipped | 515 / 0 / 0 / 0 | Ugyanaz az XML |
| Warning | 14 | `.cache/stabilization_2026-11-14/release_run.log` összegzés és warningcsoportok |
| Időtartam | XML: 272,363 s; konzol: 272,37 s | XML és konzol saját időmérése; kismértékben eltérő mérési határ |
| Kezdés | 2026-11-14 22:43:05.194567 +01:00 | JUnit timestamp |
| Framework | pytest 8.4.2 | `source_environment.json` |
| Rögzített parancs | `python -X utf8 -B -m pytest -q -p no:cacheprovider --run-docling-pdf --run-matching-postgres --junitxml=.../release_run.xml` | `verification.json`; az ottani útvonal rövidített, nem teljes shell-transzkript |

Az XML egyedül nem tartalmazza a warningok számát. A `release_run.xml` és a publikált `test_results.xml` azonos futás bizonyítéka; a konzolnapló helyi, Git által ignorált `.cache` fájl. A bizonyítékindex hash-sel azonosítja.

**A 14 figyelmeztetés két DeprecationWarning típus, 7–7 előfordulással:**

1. `docling/pipeline/standard_pdf_pipeline.py:478`: a `generate_table_images` mező elavult; a napló a `generate_page_images=True` és `TableItem.get_image()` használatát jelzi alternatívaként.
2. `docling/models/stages/ocr/rapid_ocr_model.py:211`: „deprecated”, a `self.options.rec_font_path` olvasásánál.

Mindkettő ugyanahhoz a hét node-hoz kapcsolódik: D01/D02 valódi PDF-regresszió (2), `test_real_pdf` (1), clean generált PDF-olvashatóság `[pdf-0]`/`[pdf-1]` (2), valódi T02 (1), képalapú OCR-próba (1). A listát és a rövid warningüzeneteket a bizonyítékindex is rögzíti.

Ezek a futást nem buktatták meg, és nem DB-/API-hibát jelentenek. A Docling elavult belső API-használatát jelzik: jövőbeli verzióváltásnál kompatibilitási kockázat. A napló alapján **nem** állítható általánosan, hogy minden szempontból ártalmatlanok. Az audit nem javít függőséget.

## 5. Baseline, köztes futások és végállapot

| Futás | Összes | PASS | Failure | Error | Skip | Idő, s |
|---|---:|---:|---:|---:|---:|---:|
| 22:06 baseline.xml | 428 | 344 | 0 | 0 | 84 | 41,523 |
| 22:17 targeted.xml | 302 | 299 | 1 | 0 | 2 | 20,636 |
| 22:19 regression.xml | 497 | 415 | 1 | 0 | 81 | 65,404 |
| 22:21 parser_checks.xml | 6 | 4 | 2 | 0 | 0 | 118,637 |
| 22:33 full_run.xml | 501 | 420 | 1 | 80 | 0 | 184,636 |
| 22:37 verified_run.xml | 514 | 514 | 0 | 0 | 0 | 285,995 |
| 22:43 release_run.xml | 515 | 515 | 0 | 0 | 0 | 272,363 |

Mindegyik 2026-11-14-i helyi futás, a `.cache/stabilization_2026-11-14/` alatt; VERIFIED_FROM_LOG. A korábbi sikertelen próbákat nem tekintjük végső eredménynek és nem hagyjuk el. A `full_run.log` több fixture-előkészítési hibánál `ReadOnlySqlTransaction: cannot execute CREATE DATABASE in a read-only transaction` hibát rögzít. A végső tesztfixture a saját izolált kapcsolatához explicit írást engedélyez; ez nem a termelési read-only védelem kikapcsolása. A többi köztes bukás teljes ok-okozati fejlesztéstörténetét a végső forrásból önmagában nem rekonstruáljuk.

**Node-szintű összehasonlítás:** 424 közös node; 91 új node ID a végső futásban; 4 régi node ID eltűnt/átneveződött; nettó +87 node. A közös halmazban 340 PASS→PASS és 84 SKIPPED→PASS. Ez nem „344-ről 515-re javuló pontosság”.

A baseline 84 kihagyásából 81 az opt-in izolált PostgreSQL-kört igényelte: clean integration 63, matching_postgres 17, scalability 1. További 3 valódi PDF-teszt a `--run-docling-pdf` kapcsolót igényelte. A végső futás mindkét kapcsolót bekapcsolta. A baseline pontos teljes parancsa nem került elő; a kihagyási ok az XML-ből igazolható.

**Három új tesztfájl:** `test_document_stabilization.py` (81 node), `test_stabilization_pdf.py` (4), `test_stabilization_postgres.py` (2). A további négy új node ID a régi esetek átnevezéséhez/paraméterváltozásához kapcsolódik:

- ismétlődő azonos leltári szám, eltérő helyszín táblázatos esete: a `multiple` elvárás True→False; belső konfliktust nem szabad külön eszköznek nézni;
- `test_duplicate_across_pages_keeps_first_page` → `...preserves_each_occurrence`;
- korábban elutasított `326000 HUF` pénzügyi paraméter helyett a végső invalid-készlet más esetet tartalmaz; a HUF kezelésére érvényes tesztek vannak;
- `test_T10_conflicting_identifiers_keep_both_candidates_and_block_exact` → `...preserve_primary_identity_and_block_acceptance`.

A baseline hash-pillanatképhez képest **8 meglévő tesztfájl** változott: detailed_single_asset, document_processing, financial_normalization, inventory_clean_integration, inventory_identity, inventory_scalability, matching_postgres, record_repository. A teljes listát és a node-diffet a JSON tartalmazza. Azonos node ID nem garantál változatlan assertiont; a `before.json` régi hash-eket tárol, nem teljes régi fájltartalmat. Egy új teszt korábbi FAIL eredményét ebből nem szabad kitalálni.

## 6. A T01–T15 automatizált szerződés és a kézi PDF-mérés

### 6.1. Pontos automatizált hatókör

Minden alábbi sorhoz ugyanaz a paraméterezett függvény tartozik: **`tests/test_document_stabilization.py::test_user_stabilization_contract[T01]` … `[T15]`**. A `scenario(number)` kézzel megadott `MappedField`/oldalelőfordulásokat készít, a `document()` tényleges validációt hív, az egyeztetés fixture repositoryt használ. **Nincs valódi PDF-olvasás, OCR vagy élő LLM; nincs valódi PostgreSQL a pytest e 15 node-jában.**

Közös assertionök: a bemeneti feldolgozási eredmény nem íródik át, nincs ERROR, a JSON roundtrip érvényes, minden javaslat `executable=False`. A végső JUnit mind a 15 node-ot sikeresnek rögzíti. Emellett a [readonly_cases.json](stabilization_2026-11-14/readonly_cases.json) ugyanezeknek az előre megadott mezős forgatókönyveknek a **valódi, olvasó clean PostgreSQL-eredményét** tárolja; ez sem élő PDF→LLM vizsgálat. Az alábbi státusz/oszlopszámok ebből a mentett read-only futásból származnak; a teszt assertionje néhol ennél tágabb biztonsági feltételt fogalmaz meg.

| Eset | Bemeneti hiba/helyzet és fő assertion | Mentett read-only eredmény | Kézi 2. kör |
|---|---|---|---|
| T01 | Helyes 11 mező; egy csoport, nincs review | L-00021 EXACT; 11 egyező; ATTACH_DOCUMENT | PASS |
| T02 | Ismételt oldalak ugyanazon eszközről; 24 előfordulás megőrzése | L-00022 EXACT; 24/24 egyező, 0 eltérés | PASS |
| T03 | Helyszín két előfordulásban eltér a DB-től | L-00023 EXACT; 2 eltérő előfordulás, **1 egyedi mező**, review és UPDATE_CANDIDATE | PASS |
| T04 | Két pénzügyi érték eltér | L-00024 EXACT; 2 egyedi eltérés; bizonyítékos frissítési javaslat/review | PASS |
| T05 | Nincs leltári szám | SEARCH_INCOMPLETE, nincs igazolt azonosság/csatolás; MANUAL_REVIEW | PASS |
| T06 | Aktiválás „nem ismert”; sub_code=0 | L-00026 EXACT; 1 EXPLICIT_UNKNOWN, a nulla megmarad; review | PASS |
| T07 | Nyilvántartott negatív értékcsökkenés | L-00027 EXACT; −171294 megmarad; 1 eltérés, üzleti figyelmeztetés; csak review | PASS |
| T08 | `2025-13-40` dátum | L-00028 EXACT azonosság; 1 invalid előfordulás, raw érték megőrzött, MANUAL_REVIEW | **FAIL** |
| T09 | Magyar pénzformátumok, dátum és mértékegység | L-00029 EXACT; 11 egyező, 0 eltérés/review | PASS |
| T10 | `L-0003O` O karakterrel | SEARCH_INCOMPLETE; 0 pontos leltári találat; nincs automatikus javítás/csatolás | **PARTIAL** |
| T11 | L-00031 mellett LAT5550/Latitude 5550 | CONFLICTING_DATA; L-00031 azonosított, item_code/name 2 kritikus eltérés; fuzzy nem fut, csak review | PASS |
| T12 | Nem létező L-99999 | SEARCH_INCOMPLETE; korlátozott keresésből nem lesz bizonyított NO_MATCH/újrekord | PASS |
| T13 | Két fizikai eszköz | MULTIPLE_ASSETS; L-00033 és L-00034 külön EXACT csoport, 22 egyező előfordulás, 0 eltérés | PASS |
| T14 | Egy leltári szám, KGK és NIK eltérő oldalon | L-00035 azonosított; CONFLICTING_DATA, **1 belső konfliktus**, 0 igazolt DB-eltérés; location nem összeolvasztott | **PARTIAL** |
| T15 | Kompakt modellnév, helyes annotált mezők | L-00036 EXACT; 11 egyező, 0 eltérés; ez nem OCR-felismerési teszt | **PARTIAL** |

Az EXACT státusz azonosítási eredmény: T08-ban nem jelenti, hogy a dátum érvényes. Az automatizált assertion a hibás érték biztonságos reprezentációját ellenőrzi; a kézi feldolgozás FAIL marad. T13 összesített `review_required=false` eredménye csak a két egyenként igazolt, hibátlan csoporthoz tartozik, nem általános többeszközös automatikus elfogadás.

**Azonosítóütközés a dokumentációban:** a régebbi `test_inventory_identity.py` és `test_reconciliation_domain.py` szintén használ T01… jellegű függvényneveket, de más forgatókönyv-számozással. Azokat nem azonosítjuk az új 15 PDF-csomaggal. A fenti táblázat kizárólag `test_document_stabilization.py` számozása.

### 6.2. Felhasználói, kétkörös manuális eredmény

Bizonyítéktípus: **USER_MANUAL_RESULT**. A felhasználó Streamlitben feldolgozott, 15 szintetikus PDF-re közölt értékelése:

| Kör | PASS | PARTIAL | FAIL | Összes |
|---|---:|---:|---:|---:|
| Első | 1 | 12 | 2 | 15 |
| Második | 11 | 3 | 1 | 15 |

A második kör PARTIAL esetei **T10, T14, T15**; FAIL **T08**. Az első kör esetenkénti minősítése nem áll rendelkezésre. A felhasználó rendelkezik képernyőképekkel, CSV-exportokkal és 15 `ground_truth.json` állománnyal; ezek teljes csomagja még nincs átadva. A repository `data/synthetic/ground_truth.json` állománya **más**, D01–D16 készlet, nem helyettesíti őket.

A kézi minősítés értékelési szabályait a felhasználói közlés előre meghatározottnak írja le; a konkrét rubrika tartalma, mérési dátumok, feldolgozott PDF-hash-ek, modellenkénti válaszok és futáskonfigurációk jelenleg NOT_AVAILABLE. Nem számolunk ebből extraction precisiont/F1-et, és nem alkotunk utólagos PASS-kritériumot. A fejlődés fejlesztési beavatkozás után megfigyelt eredmény, nem kontrollált, független statisztikai kísérlet.

## 7. Valódi PDF-, OCR-, DOCX- és UI-integráció

| Vizsgálat | Tényleges technológia és helyettesítés | Igazolt eredmény/korlát |
|---|---|---|
| Részletes ötlapos D01 | `test_five_page_single_asset_repeats_and_calculation`, 4 pénzformátum; mentett Docling-export, stub parser/LLM, fixture DB | L-00001 EXACT; 326000/171306/154694, 0 eltérés/figyelmeztetés, csatolás; számítás külön megmarad. Nem új élő ötoldalas parsing. |
| D01/D02 PDF/DOCX | `test_existing_d01_d02_actual_documents`, 4 node; valódi Docling, referenciaalapú LLM-stub, fixture DB | `assess(case,result)["passed"]` mindegyiknél; a meglévő ground truth szerinti D01/D02 viselkedés. |
| Clean 32 dokumentum | `test_generated_document_real_docling_readability`, 16×2 node | Valódi PDF/DOCX szövegolvashatóság; ez nem 32 teljes, élő LLM-es végponttól végpontig teszt. |
| D01/D02→clean PG | `test_real_documents_through_processing_with_stubbed_llm_then_postgres`, 4 node | Valódi Docling és izolált PG; LLM stub. |
| Valódi T02 PDF | `test_original_t02_local_pdf_with_stubbed_extraction` | 5 oldal; 58/58 egyező előfordulás, L-00022 EXACT, nincs review. A stub csak a parserkimenetben ténylegesen megtalált értékeket továbbítja. |
| Önálló szkennelt fixture | `test_real_image_only_pdf_local_ocr` | 2 képalapú oldal, beágyazott szöveg nélkül; tényleges OCR; részleges felismerés, emberi ellenőrzés. |
| DOCX→PG→Streamlit | `test_matching_postgres::test_docx_to_processing_to_postgres_to_streamlit`, 2 kulcsváltozat | Valódi DOCX és ideiglenes PG, stub LLM, AppTest. |
| Streamlit feltöltés/eredmény | `test_reconciliation_ui`, `test_document_processing`, `test_document_stabilization` | Gombok, session invalidálás, státuszok, táblák, JSON/CSV; helyettesítések mellett. Nem a felhasználó két kézi körének visszajátszása. |

Források: [PDF/OCR összesítés](stabilization_2026-11-14/pdf_checks.json), [clean integrációs riport](stabilization_2026-11-14/clean_inventory/postgres_verification.json), megfelelő tesztforrások és végső JUnit; VERIFIED_FROM_LOG/TEST.

A valódi T02 PDF hash-e: `774f537ab0c8b1ba3b6f0db45b445f9d51629b972d9be714015d66d091476902`. A teszt a `STABILIZATION_T02_PDF` külső fájlútját használja; a PDF nem a verziózott repo része. Az eredeti 15 PDF helyett nem generáltunk pótló adatot.

Az önálló OCR-próba szándékosan generált képeket használ, 0,6° ferdítéssel és szürkés/gyengébb kontraszttal. A mentett eredményben a `quantity` és `location` referenciaérték felismerése hiányos, `KANDÓ` helyett ténylegesen `KANDO` olvasható. **10 előfordulás: 8 egyező, 2 bizonytalan, 0 igazolt eltérés; EXACT leltári azonosítás mellett review szükséges.** A nulla igazolt eltérés nem hibátlan OCR-t jelent. Ez nem az eredeti T15 PDF és nem karakter-/szószintű OCR-accuracy mérés. A kézi T15 PARTIAL minősítést változatlanul megőrizzük.

## 8. SQL, RAG és HYBRID – külön tesztterület

**Automatizált:** a `test_existing_routes` három útvonalat kényszerített routing/SQL/AI válaszokkal vizsgál; a SQL/HYBRID esetben LIMIT-et, HYBRID esetben modellazonosító-kérést is ellenőriz. Ez adatfolyam-regresszió, nem valódi Text-to-SQL helyességi arány. A clean smoke teszt valódi izolált PG-vel és AppTesttel bővíti ezt, AI-stubok mellett.

A 20 `test_model_manuals.py` node memóriabeli Qdrantot és rögzített 3072-es tesztvektort használ. Ellenőrzi a pontos név+cikkszám szűrést, forrás URL/hash/oldal hitelesítését, hibás pár/hiány kezelését, részleges többmodelles lefedettséget, idempotenciát, API-hibánál megállást és 40 kezdeti tesztpont változatlanságát. A tesztben 3 mesterséges chunk kerül a 40 mellé; ez különbözik a korábbi élő feltöltés 11 gyártói chunkjától. **A rögzített vektoros teszt nem embedding-szemantikai minőségmérés.**

**Korábbi élő bizonyíték, 2026-11-08:** [live_checks.json](hybrid_integration_2026-11-08_df8b9377/live_checks.json), végrehajtó: [live_checks.py](hybrid_integration_2026-11-08_df8b9377/live_checks.py); VERIFIED_FROM_LOG/SOURCE.

| Élő kérdés/eset | Mentett elvárt és ellenőrzött eredmény |
|---|---|
| `How many inventory items are stored in the database?` | SQL útvonal, 1000 rekord |
| Dokkoló nem működő portjai | RAG, általános devices.txt tanács, forrásjelölés |
| L-00502 helye, name/item_code és monitor self-test | Dell P2422H / P2422H; Dell forrás, megfelelő PDF-oldalak |
| L-00703 és „No Paper” | Brother HL-L5200DW / HLL5200; releváns PDF 13. oldal |
| L-00901 és légszűrő tisztítása | Epson EB-FH52 / EBFH52; releváns PDF 166. oldal |
| L-00001 és akkumulátorhiba | Dell Latitude 5540 / LAT5540; nincs modellkézikönyv, egyértelmű hiányjelzés, nincs idegen modellből tanács |
| Szándékosan Dell P2422H + HLL5200 | identifier_conflict, üres forráslista; nem DB-be írt hibás rekord |

Ebben a mentett élő ellenőrzésben 16 sikeres chat és 4 embeddingkérés szerepel; a korábbi feltöltés külön 11 embeddinghívás. A Qdrant 51 pontot tartalmazott, a régi 40 megőrzését a [végellenőrzés](hybrid_integration_2026-11-08_df8b9377/final_verification.json) rögzíti. Ezek történeti, kisszámú funkcionális próbák, nem mai szolgáltatás-elérhetőségi garanciák és nem a 15 PDF-mérés részei.

A korábbi [RAG-helyreállítás élő logja](rag_restore_2026-11-08_90ed2390/live_checks.json) SQL/RAG/HYBRID három próbát és egy külön szemantikus keresést tartalmaz; ott még 40 általános pont és névalapú keresést követő szemantikus fallback működött. A későbbi modellazonosított HYBRID hiánykezelését nem írjuk le e régi fallback alapján. Az eredeti 311 tesztes, majd 250 PASS/81 SKIP integrációs suite-ok is történeti állapotok; a teljes XML-jegyzék az indexben található.

## 9. A 74 esetes matchingbenchmark

### 9.1. Adatok, algoritmusok és érvényesség

Forrás: [új matching_metrics.json](stabilization_2026-11-14/matching/matching_metrics.json), [esetenkénti CSV](stabilization_2026-11-14/matching/matching_cases.csv), [rögzített fixture](../tests/fixtures/matching_evaluation.json). Dátum: **2026-11-14T21:44:05.305594+00:00**. Fixture SHA-256: `773aaf4da61ec1bafc1f86619e566b004546eb6895795664f7729d500b58d062`; 74 eset = 10 calibration + 64 test, mindkét stratégia 5 ismétléssel. Az 5 ismétlés időmintát ad, nem ötször több független referenciaesetet.

A fixture `split_policy` szerint ez ismert fejlesztési regressziós készlet: a korábbi 58 esethez 16 kézzel címkézett leltáriszámos eset került. **Nem független üzemi teszthalmaz, és nincs gépi tanulási train/test modelltréning.** A külön calibration/test esetazonosítók diszjunktak; ezt a teszt ellenőrzi, de ez nem bizonyítja a fejlesztéstől való teljes függetlenséget.

A `FixtureRepository` a valódi keresési és egyeztetési szolgáltatást használja, a SQL-sorbeolvasást előre adott rekordokra cseréli. Bemenet ismert strukturált mező/evidence. Nincs Docling, OCR, élő LLM, valódi PG-latency vagy Qdrant. A `hybrid` itt **rekordegyeztetési stratégia**, nem az SQL+RAG kérdésútvonal neve.

- **exact_only:** azonosítók/sub_code alapján pontoz, fuzzy név nélküli baseline; ugyanazok a biztonsági vétók, azonosító- és modellkonfliktus-védelem érvényesek.
- **hybrid:** ezekhez név- és további mezőbizonyíték, súlyozott/fuzzy rangsorolás társul; a leltári elsődleges találatot és egyediségigazolást nem váltja ki puszta névhasonlóság.

Implementáció: `app/evaluation/runner.py::evaluate_case`, `FixtureRepository`, `run_evaluation`; metrikák: `app/evaluation/metrics.py::compute_metrics`; külön metrikatesztek: `tests/test_matching_evaluation_metrics.py`. A JSON/CSV a fagyasztott elvárással való eltéréseket is megőrzi, nem címkézi át a ground truth-t.

### 9.2. Definíciók és tényleges értékek

Az identity értékelhető **62** esetben a kiválasztott rekord és az elvárt rekordazonosító-halmaz metszete ad TP-t; a tévesen kiválasztott rekord FP, az elmaradt referencia FN. Rossz rekord kiválasztása egyszerre FP és FN; tartózkodás FN, nem FP. A többeszközös, `identity_evaluable=false` esetek ebből kimaradnak. Rangsortop-1 csak a **47 létező referenciarekordos** esetet értékeli; ez különbözik a végül elfogadott egyezéstől.

Precision = TP/(TP+FP), recall = TP/(TP+FN), F1 ezek harmonikus közepe. A top-1 a rangsor első elemének referenciaegyezése. A P@k fix k nevezőt használ rövid listánál is; R@k a referenciahalmaz aránya, majd az értékelhető esetek átlaga. Az eltérésmetrika `(record_id, field)` párok halmazán számol: rossz rekordhoz kapcsolt helyes mezőnév nem helyes eltérés.

| 64-es test részhalmaz mutatója | Exact-only | Hybrid matching |
|---|---:|---:|
| TP / FP / FN | 25 / 0 / 22 | 31 / 0 / 16 |
| Precision | 1,000000 | 1,000000 |
| Recall | 0,531915 | 0,659574 |
| F1 | 0,694444 | 0,794872 |
| Top-1 | 0,617021 (29/47) | 0,787234 (37/47) |
| P@3 / R@3 | 0,219858 / 0,659574 | 0,290780 / 0,872340 |
| P@5 / R@5 | 0,131915 / 0,659574 | 0,174468 / 0,872340 |
| Státuszpontosság | 0,765625 | 0,921875 |
| Javaslathalmaz-pontosság | 0,843750 | 0,953125 |
| Review arány | 0,796875 | 0,796875 |
| Tartózkodási arány | 0,609375 | 0,515625 |
| Téves automatikus egyezés | 0 | 0 |
| Téves újrekord-javaslat | 0 | 0 |
| Eltérés TP / FP / FN | 8 / 0 / 5 | 11 / 0 / 2 |
| Eltérés precision / recall / F1 | 1 / 0,615385 / 0,761905 | 1 / 0,846154 / 0,916667 |

VERIFIED_FROM_LOG; definíciók VERIFIED_FROM_SOURCE/TEST. A „téves automatikus” a review nélkül kiválasztott hibás rekord számlálója; nem PostgreSQL-be végrehajtott írás. A nulla megfigyelt hiba nem bizonyít nulla általános hibavalószínűséget. A riport külön hibaarány-nevezőt nem közöl; nem adunk hozzá kitalált százalékot.

Külön, általános „exact-match accuracy” nevű mutató nincs. A státuszpontosság az összes 64 elvárt státuszcímkét vizsgálja, nem azonos a rekordazonossági precisionnel, a top-1-gyel vagy a teljes dokumentum minden mezőjének hibátlan kinyerésével. A JSON-ban az összes calibration metrika, státuszkonfúzió, időminta-összesítés és a 12 igazolt leltári egyediségű / 52 ilyen megszorítás nélküli test eset külön kohorszmetrikája is megőrzött.

A régi [október 17-i riport](results/matching_metrics.json) precision/recall/F1 értékei ugyanilyenek, top-1 értékei viszont **0,638298 / 0,808511**. Az új top-1 mindkét stratégiánál 1/47-tel kisebb; nem állítunk minden metrikára javulást vagy változatlanságot. A régi és új implementáció eredményeit nem keverjük össze.

### 9.3. A másik, clean D01–D16 értékelés

[Új clean matching_postgres.json](stabilization_2026-11-14/clean_inventory/matching_postgres.json): 2026-11-14T21:43:58.493423+00:00, izolált valódi PG, 1000 rekord, **ismert strukturált input**, nincs LLM; 14 megfelelt / 2 eltért. D05: elvárt AMBIGUOUS_MATCH, tényleges SEARCH_INCOMPLETE. D15: elvárt CONFLICTING_DATA, tényleges MULTIPLE_ASSETS. Mindkettőnél az identity, field_differences, actions, review ellenőrzés igaz; csak a kategória tér el. A régi októberi 14/16-ban D05/D06 volt az eltérő pár. A változatlan referenciaszám nem azonos változatlan esetenkénti viselkedéssel.

A 14/16 külön mérés, nem 14/16 hibátlan PDF-felismerés és nem a kézi T01–T15 eredmény. A teljes értékelés mentett ideje 1589,603900 ms; nem egy dokumentum végponttól végpontig ideje. Az automatizált teszt szándékosan az eltérések őszinte riportolását is ellenőrzi, ezért a suite PASS és a referencia 14/16 együtt nem ellentmondás.

## 10. Teljesítmény és skálázhatóság

### 10.1. Ismételt logikai oldalak

Forrás: [performance.json](stabilization_2026-11-14/performance.json), VERIFIED_FROM_LOG.

| Logikai oldal | Mezőelőfordulás | Ismétlés | Átlag, ms | Maximum, ms |
|---:|---:|---:|---:|---:|
| 1 | 11 | 5 | 7,756960 | 8,774900 |
| 10 | 110 | 5 | 26,460960 | 37,904900 |
| 100 | 1100 | 5 | **205,849240** | 211,518700 |

A mentett scope: „synthetic repeated-page occurrences, fixture repository, no parser/LLM/network”. Ez a belső mezőelőfordulás-alapú egyeztetési logika terhelési próbája. **Nem tartalmaz PDF-olvasást, OCR-t, LLM-et vagy valódi PG-lekérdezést.** A pontos időzítő kódja és határa nem került elő: a `.cache/.../finalize.py` csak átmásolja ezt a JSON-t. Ezért nem bizonyítjuk, hogy a timer a csoportosítást, normalizálást, inputépítést vagy szerializálást pontosan hol kezdte/fejezte be. Modulon belüli részidőkre nem bontjuk.

Minimum, egyedi minták, szórás, medián, p95, CPU/RAM: NOT_AVAILABLE. Az átlag és maximum nem elegendő szórás/konfidenciaintervallum visszaszámítására. A 205,85 ms nem teljes dokumentumfeldolgozási idő.

### 10.2. Matching- és PostgreSQL-idők

| Mérés | Minták | Átlag, ms | Medián, ms | p95, ms |
|---|---:|---:|---:|---:|
| Offline exact-only reconciliation, test | 320 | 0,726305 | 0,544800 | 1,365100 |
| Offline hybrid reconciliation, test | 320 | 1,437258 | 0,870850 | 1,693700 |
| PG régi OR-feltételes lookup | 50 | 2,131212 | 2,094450 | 2,379700 |
| PG célzott leltári lookup | 50 | 0,596116 | 0,578700 | 0,739000 |
| PG fuzzy fallback | 50 | 36,837724 | 36,760950 | 38,510300 |

Az offline sorok 64 eset × 5 ismétlés, fixture retrievallel; a riport megőrzi a candidate_search/scoring és lookup fázisokat is. A PG [benchmark](stabilization_2026-11-14/inventory_search_benchmark.json) forrása `test_matching_postgres.py::test_isolated_inventory_search_benchmark`: 4000 sor, 5 bemelegítés + 50 egymásba fűzött mérés/mód, már nyitott read-only kapcsolat és snapshot. **Kapcsolatnyitás és sémaaudit nincs benne**. A régi OR a régi lekérdezési feltétel kontrollváltozata, nem a teljes régi alkalmazás újrafuttatása.

A célzott lookup 1 sort materializál, teljes a saját keresési körére. OR: 2 materializált sor és truncation; fuzzy: 1003 materializált sor, 1 visszaadott és incomplete. Az eltérő teljességet az időelőnnyel együtt kell közölni. A p95 számítása a metrikakódban nearest-rank; 20-nál kevesebb mintánál nincs p95. Ezek lokális fejlesztői idők, nem terhelés alatti SLA-k.

### 10.3. 10000 soros izolált importpróba

Forrás: [scalability.json](stabilization_2026-11-14/clean_inventory/scalability.json), `tests/test_inventory_scalability.py::test_10000_rows_concurrent_import_and_exact_lookup`; VERIFIED_FROM_LOG/TEST.

- Generálás: 216,166000 ms.
- Két párhuzamos betöltő: `loaded` 1441,820200 ms, `already_loaded` 1931,870400 ms; idempotenciát is vizsgál.
- Ellenőrzés: 686,516100 ms; 10000 rekord és séma/adatintegritás megfelel.
- Pontos leltári keresés: 54,366100 ms; 1 materializált sor, teljes eredmény. Ez a repository keresési időablaka, nem a fenti nyitott kapcsolatos query-stage mérés.

Ez **egyetlen futás**, nem ismételt skálázhatósági görbe. A régi clean könyvtár korábbi 10000 soros mérését is az index azonosítja; nem írjuk át. Nincs elkülönített, többször ismételt élő LLM-/OCR-latenciamérés. A JUnit egy tesztre eső ideje vegyes setup/assertion/fixture idő lehet; nem nevezzük automatikusan parser- vagy LLM-benchmarknak.

## 11. Adatbázis-biztonság és adatintegritás

| Állítás | Ellenőrzött alap és korlát |
|---|---|
| Matching read-only | `InventoryRepository._transaction`: `readonly=True`, autocommit kikapcsolva, REPEATABLE READ, statement/lock timeout. Unit: `test_transaction_is_readonly_repeatable_and_resources_close`; valódi PG: `test_live_readonly_transaction_rejects_writes_and_preserves_data`. |
| Paraméterezett keresés | `%s` kötött értékek, jóváhagyott oszlopok és `sql.Identifier`; unit injection-teszt és valódi `test_live_composite_key_and_parameterized_injection`, `test_T20_inventory_injection_and_identifier_characters_remain_literal`. |
| Stabil rekordazonosság | Tényleges séma-/unique-ellenőrzés; részleges/expression index nem identitás. Duplikált, hiányos vagy technikailag konfliktusos input nem válik automatikusan exact elfogadássá. |
| Nincs automatikus update | Javaslatmodell `executable: Literal[False]`; a T01–T15 teszt mindegyik javaslatra ellenőrzi; nincs jóváhagyást követő DB-mentési funkció. ATTACH_DOCUMENT is javaslat, nem tartós csatolás. |
| Nem teljes keresés | Limit/timeout/sémahiba külön metadata és SEARCH_INCOMPLETE; nem bizonyított rekordhiány. Unit és valódi PG negatív tesztek. |
| Olvasói jogosultság | `test_reader_role_can_query_but_cannot_modify_inventory`: külön reader role a tesztklaszterben. Nem bizonyítja minden jelenlegi termelési DB-user jogosultságát. |
| Szabad szöveges SQL ág | `validate_sql` tiltott író kulcsszavak/kommentek és LIMIT guardrail; 4 validator + 2 guardrail teszt. A régi executor nem ugyanaz a repository-tranzakciókezelés: a read-only környezeti/DB-jogosultsági beállítás is fontos. |

A SQL-validator szöveg-/regex-alapú, nem teljes SQL-parser; a néhány negatív tesztből nem következik minden SQL-injekció vagy prompt injection elleni bizonyítás. Az OpenAI hibatesztek mockolt szolgáltatóhibákat vizsgálnak, nem éles szolgáltatási rendelkezésre állást. VERIFIED_FROM_SOURCE/TEST.

**Történeti adatmegőrzés:** a [verification.json](stabilization_2026-11-14/verification.json) 1000 clean sort és változatlan előtte/utána hash-t rögzít:

`3109f2e0ade6a0cc6aabb675b378b1da6e52e7c5698f3bcd4948879f5d72a9aa`

A megtalált `.cache/stabilization_2026-11-14/finalize.py` szerint `SELECT * FROM public.inventory_items ORDER BY inventory_number`, oszlopnév–érték dictionaryk, `json.dumps(rows, sort_keys=True, ensure_ascii=False, default=str).encode()` és SHA-256 adta a hash-t. A kezdeti snapshot a `database_before.json`; a finalizer azonos hash-t és 16 referenciasort ellenőrzött, majd 15 read-only forgatókönyvet archivált. A mostani audit ezt a programot **nem futtatta**.

Ez a mért időablak soradat-változatlanságát támasztja alá. Nem teljes DDL-/jogosultságpillanatkép, és nem bizonyítja a mai élő DB állapotát. A korábbi jelentés „a teljes séma nem változott” mondata ennél erősebb: az ellenőrzött oszlopok/unique metaadatok egyezése alátámasztott, minden DB-objektum teljes előtte/utána DDL-hash-e NOT_AVAILABLE. Más időpontú, más szerializációjú hash-eket nem hasonlítunk hozzá.

A végellenőrzés 0 élő LLM-, 0 embedding- és 0 külső Qdrant-műveletet rögzít. A suite helyi Qdrant-memóriatáron való tesztműveletei ettől még megtörténtek. A `protected_changes=[]` a történeti stabilizálás kijelölt védett állományaira vonatkozik, nem azt jelenti, hogy a fejlesztés során alkalmazáskód sem változott.

## 12. Érvényességi korlátok és a még szükséges bizonyítékok

1. **Kézi PDF-csomag:** a két kör 15 kiválasztott, szintetikus esete célzott hibakategóriákat fed le. Nem véletlen vállalati minta. A teljes PDF/ground-truth, képernyőkép, CSV és rubrika még hiányzik; T08/T10/T14/T15 okát a mostani logikai tesztből nem következtetjük vissza.
2. **LLM-határ:** a 515 node élő dokumentumkinyerési LLM-et nem mér. A stubok ellenőrizhetővé teszik a downstream viselkedést, de nem bizonyítják az extraction/mapping modell minden bemenetre helyes kimenetét. A két kézi kör szolgáltatói modell-snapshotja külön szükséges.
3. **OCR-határ:** az egy generált scanen kimaradó quantity és KANDÓ→KANDO eset mutatja a felismerési korlátot. A review és 0 igazolt frissítés helyes védelmi működés, nem OCR-perfect score. Az eredeti T15 külön értékelendő.
4. **Benchmark-függetlenség:** a 74-es készlet ismert fejlesztési regresszió. A 10/64 felosztás és diszjunkt ID nem ad független üzemi validációt. A nulla FP és 1,0 precision ehhez a kis, fagyasztott halmazhoz tartozik.
5. **Külön eredményterek:** az 515 pytest PASS, 14/16 clean kategóriaegyezés, 62 identity-eset metrikája és 11/15 kézi PASS külön mérési egység. Nem közös nevezők és nem vonhatók össze egy „teljes rendszerpontosság” százalékká.
6. **UI:** AppTest ellenőrzi a Streamlit futását/sessiont/elemeket, de nem helyettesíti a böngészős feltöltést, fájlválasztást és a felhasználó teljes élményének vizsgálatát. A kézi bizonyíték ezt egészítheti ki.
7. **RAG/HYBRID:** három modell néhány gyártói részlete és néhány élő kérdés igazolt. A lokális azonos tesztvektorok modellizolációt, nem szemantikai relevanciát mérnek; nincs 26 modellre vagy tetszőleges kérdésre pontossági állítás.
8. **Időmérés:** hardveradatok és a 100 oldalas próbánál timerforrás/nyers minták hiányoznak. A PG teszt `fsync=off` beállítása és izolált környezete különösen importidőnél eltérhet üzemi rendszertől. JUnit-időből nem állítunk teljesítménygaranciát.
9. **Verziók:** a mai 167/167 forrásegyezés erős tartalmi kapcsolat, de a futás idején más HEAD és módosított munkakönyvtár volt. A pypdf pin/install eltérés, OCR-modellsúlyok és helyi PDF-ek befolyásolják a reprodukálhatóságot.
10. **Coverage:** nem került elő kódlefedettségi riport. Nem adunk coverage százalékot; a 515 sikeres assertioncsomag nem bizonyít teljes hibamentességet.

Minimális következő bizonyítékpótlás: a felhasználói két kör eredeti PDF-jei, 15 ground_truth.json, exportjai/képernyőképei, értékelési szabályai, dátumai és biztonságosan rögzített modell-/alkalmazásverziói. A helyi baseline/release logokat és az eredeti T02 PDF elérhetőségét meg kell őrizni. A már bizonyított számok ismételt drága futtatása ehhez az összegyűjtéshez nem szükséges. A későbbi reprodukciós parancsokat és feltételeket a bizonyítékindex tartalmazza; itt nem hajtottuk végre őket.

## 13. Ellenőrzési záradék

Az ellenőrzött kvantitatív adatok géppel feldolgozható változata a `thesis_test_metrics.json`; a tesztek teljes node-listája a `thesis_test_inventory.csv`. A források hash-eit, a helyi naplók elérhetőségét, a figyelmeztetések pontos helyét, a történeti JUnitokat és reprodukciós feltételeket a `thesis_evidence_index.md` rendezi.

**Végső dokumentáció-ellenőrzés:** a kiinduláskor hash-elt 264 meglévő követett/nem ignorált projektfájl változatlan; a Git csak a négy kért új dokumentációs állományt mutatja. A CSV 525 sorát és 515 végső PASS / 344 baseline PASS / 84 baseline SKIP számlálóit gépileg ellenőriztük; a Markdown helyi hivatkozásai létező fájlokra mutatnak. A benchmark fő mutatóit a mentett esetenkénti CSV-ből újraszámoltuk, új alkalmazásfuttatás nélkül. Az alkalmazás, tesztek, konfigurációk, referenciaadatok és korábbi riportok nem módosultak; adatbázis- és Qdrant-művelet nem történt.
