# InventoryAI – tesztbizonyíték-index és reprodukálási feltételek

Ellenőrzés: **2026-11-15**. A táblázatok a tényleges fájlok jelenlegi SHA-256 értékét tartalmazzák. Ezek artefaktumhash-ek, nem a JSON-okban tárolt aggregált implementációhash-ek. Mai HEAD: `3d1b4db2c58826f0a54978a08676306ee198df23`. A november 14-i futás rögzített HEAD-je `a7bd4278aaa4a7da6aa7375ff1741c6e9107ab83` volt, módosított munkakönyvtárral; a 167/167 egyező manifest ad tartalmi kapcsolatot.

A mostani feladatban nem futott teszt, szolgáltatáshívás vagy adatbázisművelet. A parancsok lent jövőbeli reprodukciós minták. A teljes node-lista és eredmény a [CSV-ben](thesis_test_inventory.csv), a metrikák és a hash-ellenőrzés a [JSON-ban](thesis_test_metrics.json), az értelmezés a [főjelentésben](thesis_chapter5_evidence.md) található.

## 1. Bizonyítéklánc és hordozhatóság

- Végső suite: test_results.xml + source_environment.json + verification.json + artifact_hashes.json; VERIFIED_FROM_LOG. Most 167/167 forrás és 12/12 artefaktum egyezik.
- A 14 warning és a 272,37 s konzolidő forrása a helyi release_run.log; UTF-16 kódolású PowerShell-napló. A publikált XML suite-ideje 272,363 s. A release XML és publikált XML bájtpontosan azonos.
- Baseline: kizárólag a helyi baseline.xml, 344 PASS/84 SKIP. A teljes történeti parancs nincs rögzítve. A node-listát és a kihagyási okokat az új CSV megőrzi.
- Matching: 85/85 forrás egyezik; a CSV-ből az audit külön újraszámolta TP/FP/FN, precision/recall/F1 és top-1 értékeit. A fixture és az aggregált forráshash is egyezik.
- Clean: 90/90 forrás egyezik; 14/16, az eltérések megtartva. PG query benchmark: a külön mérőkódhash is megfelel a jelenlegi test_matching_postgres.py fájlnak.
- A .cache fájlok Git által ignorált helyi bizonyítékok; új clone/ZIP nem feltétlenül tartalmazza őket. Megőrzésük szükséges a warning/baseline/PG-verzió önálló ellenőrzéséhez. Az audit nem publikálta a teljes helyi cache-t.
- Az eredeti T02 PDF és a gyártói PDF-ek helyi fájlok. A 15 kézi PDF-csomag/képernyőkép/CSV/ground_truth még a felhasználótól várható: USER_MANUAL_RESULT, nyers bizonyíték NOT_AVAILABLE.

## 2. Konzolból ellenőrzött warningok

`515 passed, 14 warnings in 272.37s (0:04:32)`

- `docling/pipeline/standard_pdf_pipeline.py:478`: `generate_table_images`, DeprecationWarning, 7 előfordulás. This field is deprecated. Use generate_page_images=True and call TableItem.get_image() to extract table images from page images.
- `docling/models/stages/ocr/rapid_ocr_model.py:211`: `rec_font_path`, DeprecationWarning, 7 előfordulás. deprecated

Az érintett node-ok (mindkét warningcsoportban):

- `tests/test_detailed_single_asset.py::test_existing_d01_d02_actual_documents[pdf-D01]`
- `tests/test_detailed_single_asset.py::test_existing_d01_d02_actual_documents[pdf-D02]`
- `tests/test_docling_pdf_smoke.py::test_real_pdf`
- `tests/test_inventory_clean_integration.py::test_generated_document_real_docling_readability[pdf-0]`
- `tests/test_inventory_clean_integration.py::test_generated_document_real_docling_readability[pdf-1]`
- `tests/test_stabilization_pdf.py::test_original_t02_local_pdf_with_stubbed_extraction`
- `tests/test_stabilization_pdf.py::test_real_image_only_pdf_local_ocr`

## 3. Korábbi publikált JUnit-futások

| XML | Timestamp | Összes / PASS / failure / error / skip | s |
|---|---|---|---:|
| [evaluation/clean_inventory/test_results.xml](clean_inventory/test_results.xml) | 2026-10-18T16:10:36.938069+02:00 | 311 / 311 / 0 / 0 / 0 | 134.79 |
| [evaluation/configuration_check_2026-11-08_1095eed7/test_results.xml](configuration_check_2026-11-08_1095eed7/test_results.xml) | 2026-11-08T11:54:37.903919+01:00 | 311 / 221 / 0 / 9 / 81 | 41.425 |
| [evaluation/configuration_check_2026-11-08_1095eed7/tests_attempt_02/test_results.xml](configuration_check_2026-11-08_1095eed7/tests_attempt_02/test_results.xml) | 2026-11-08T11:56:39.653920+01:00 | 311 / 230 / 0 / 0 / 81 | 33.8 |
| [evaluation/hybrid_integration_2026-11-08_df8b9377/offline_final.xml](hybrid_integration_2026-11-08_df8b9377/offline_final.xml) | 2026-11-08T21:52:16.755715+01:00 | 30 / 30 / 0 / 0 / 0 | 3.909 |
| [evaluation/hybrid_integration_2026-11-08_df8b9377/offline_tests.xml](hybrid_integration_2026-11-08_df8b9377/offline_tests.xml) | 2026-11-08T21:49:40.334249+01:00 | 30 / 30 / 0 / 0 / 0 | 4.129 |
| [evaluation/hybrid_integration_2026-11-08_df8b9377/regression_final.xml](hybrid_integration_2026-11-08_df8b9377/regression_final.xml) | 2026-11-08T21:57:20.093371+01:00 | 331 / 250 / 0 / 0 / 81 | 41.438 |
| [evaluation/hybrid_integration_2026-11-08_df8b9377/regression_tests.xml](hybrid_integration_2026-11-08_df8b9377/regression_tests.xml) | 2026-11-08T21:50:23.050041+01:00 | 331 / 250 / 0 / 0 / 81 | 48.689 |
| [evaluation/rag_restore_2026-11-08_90ed2390/preflight_tests.xml](rag_restore_2026-11-08_90ed2390/preflight_tests.xml) | 2026-11-08T16:45:27.374369+01:00 | 10 / 10 / 0 / 0 / 0 | 1.493 |
| [evaluation/results/test_results.xml](results/test_results.xml) | 2026-10-17T12:02:49.376201+02:00 | 202 / 202 / 0 / 0 / 0 | 44.179 |
| [evaluation/stabilization_2026-11-14/test_results.xml](stabilization_2026-11-14/test_results.xml) | 2026-11-14T22:43:05.194567+01:00 | 515 / 515 / 0 / 0 / 0 | 272.363 |

Ezek külön történeti futások. A november 8-i első konfigurációs kísérlet 9 errorja is megmarad; a későbbi 230 PASS/81 SKIP nem teljes 311 PASS. A 202/311/331/515 különböző suite-méretek nem algoritmikus pontossági mutatók.

## 4. Meglévő publikált mérési és futási artefaktumok

| Forrás | SHA-256 |
|---|---|
| [evaluation/clean_inventory/generation.json](clean_inventory/generation.json) | `7f5681fc0d7cde51fbdac5865aa9f744bab029f3639f33d1c4e2b2feb4bc9c7b` |
| [evaluation/clean_inventory/local_load.json](clean_inventory/local_load.json) | `d273f42d9a108efe8920cb9a5db1268298252d88c2a75a15fd4e22a1081ca63c` |
| [evaluation/clean_inventory/local_verification.json](clean_inventory/local_verification.json) | `b4c2698fbae43ac5d0bcc137352137640e913676020d11d77e04831aecac0dda` |
| [evaluation/clean_inventory/matching_offline.json](clean_inventory/matching_offline.json) | `b426e213232461604b6813c7f88997ea8f1333dcfeecb3460ce9253dd46e5361` |
| [evaluation/clean_inventory/matching_postgres.json](clean_inventory/matching_postgres.json) | `46dc778fc793864a6268cff5e3235f576cbec4d6059a885bcdb6f69ded3639d1` |
| [evaluation/clean_inventory/postgres_verification.json](clean_inventory/postgres_verification.json) | `651ad25f0f422eb15eeeefc28846c00b09199ba3b0c42c41ab997f53d75c5a8d` |
| [evaluation/clean_inventory/scalability.json](clean_inventory/scalability.json) | `fc8f6527e95d6d90f402f9a0218c5467935f6d718ede293d98c8e7348e00ebac` |
| [evaluation/clean_inventory/test_results.xml](clean_inventory/test_results.xml) | `b4f924371cca5e3c93f1eb2c369ccfe476f5cc4fab54f8cc4f51e9dde9dac3fe` |
| [evaluation/configuration_check_2026-11-08_1095eed7/artifact_hashes.json](configuration_check_2026-11-08_1095eed7/artifact_hashes.json) | `55e9caf7ab934058337991c34a9e9613e4e92611bca724d9eba69d33078ad3f4` |
| [evaluation/configuration_check_2026-11-08_1095eed7/file_changes.json](configuration_check_2026-11-08_1095eed7/file_changes.json) | `1ca1b5250d51f72c872f23e572b61edbca9d67e5c11ca15549e1853ebdcd49c5` |
| [evaluation/configuration_check_2026-11-08_1095eed7/functional_attempt_02/functional_checks.json](configuration_check_2026-11-08_1095eed7/functional_attempt_02/functional_checks.json) | `8a0f2216eab7d4c947b6ceb331ff7dbfc539630c63232c471b482906cf588080` |
| [evaluation/configuration_check_2026-11-08_1095eed7/functional_checks.json](configuration_check_2026-11-08_1095eed7/functional_checks.json) | `5c34b7c9ad47ea17be37740dfbbf5690e8b2a763a1b4d50d20600982a10d47c1` |
| [evaluation/configuration_check_2026-11-08_1095eed7/pytest_exit_code.json](configuration_check_2026-11-08_1095eed7/pytest_exit_code.json) | `a878c2a23b844f3ae1e5951b0cf6310cd97adfa7618ca6fa0e419f24299dc5cb` |
| [evaluation/configuration_check_2026-11-08_1095eed7/run_metadata.json](configuration_check_2026-11-08_1095eed7/run_metadata.json) | `591c85c10b93fd7fdafe3225c50a2f8a143409f4c9a1a74bbbbdda2e8244e5a5` |
| [evaluation/configuration_check_2026-11-08_1095eed7/run_tests.py](configuration_check_2026-11-08_1095eed7/run_tests.py) | `79100308a396b1004e3e3625b17d922cac35b10c9e6d7a114c5e2484577b2627` |
| [evaluation/configuration_check_2026-11-08_1095eed7/test_results.xml](configuration_check_2026-11-08_1095eed7/test_results.xml) | `9aa53a1cb152bda8657844a76cb416faeb52c95c97274cb617c74ad1b62fd671` |
| [evaluation/configuration_check_2026-11-08_1095eed7/tests_attempt_02/pytest_exit_code.json](configuration_check_2026-11-08_1095eed7/tests_attempt_02/pytest_exit_code.json) | `2a2a987bd84e58dfea2a0c5226e820da48d94687117b4e8a7fc92bca8b949601` |
| [evaluation/configuration_check_2026-11-08_1095eed7/tests_attempt_02/test_results.xml](configuration_check_2026-11-08_1095eed7/tests_attempt_02/test_results.xml) | `b140518583ac9a84ea9c3238e6ea003d3c072f0a1e447fb7ba40a1cfc4a4f190` |
| [evaluation/configuration_check_2026-11-08_1095eed7/verify_functional.py](configuration_check_2026-11-08_1095eed7/verify_functional.py) | `46a55cce94c50799d8343fed25c73def5684239fb4d17b512e825e909a4f55a1` |
| [evaluation/hybrid_integration_2026-11-08_df8b9377/artifact_hashes.json](hybrid_integration_2026-11-08_df8b9377/artifact_hashes.json) | `6d9a4dafc0054921181a7bfdcf78c489a096e6bfaaeebe214d2d660e73458212` |
| [evaluation/hybrid_integration_2026-11-08_df8b9377/baseline.json](hybrid_integration_2026-11-08_df8b9377/baseline.json) | `e3528af4950e5fc939ed131bd8dd79db9c307dfb5a5cace158011794d4b0fcc1` |
| [evaluation/hybrid_integration_2026-11-08_df8b9377/dry_run.json](hybrid_integration_2026-11-08_df8b9377/dry_run.json) | `43925fab0bb1a45068c039269118f737feb0725167a9095b058fe7f689e4db25` |
| [evaluation/hybrid_integration_2026-11-08_df8b9377/final_test_environment.json](hybrid_integration_2026-11-08_df8b9377/final_test_environment.json) | `de4cbfb5e3fc507f0ad5b822737a8f973b4eb438c0d31737a7a3e306c46308dd` |
| [evaluation/hybrid_integration_2026-11-08_df8b9377/final_verification.json](hybrid_integration_2026-11-08_df8b9377/final_verification.json) | `cdbd72d6fff78e3e0633efc73ed32e9054bd3b7d86ee18227705e176801402d4` |
| [evaluation/hybrid_integration_2026-11-08_df8b9377/idempotence.json](hybrid_integration_2026-11-08_df8b9377/idempotence.json) | `5b5b4824c0fbf955c34143b4559339a3ccef04bdfb18499d94c1400c71b44826` |
| [evaluation/hybrid_integration_2026-11-08_df8b9377/ingestion.json](hybrid_integration_2026-11-08_df8b9377/ingestion.json) | `e321efca659deedaafa7adc42513f27666a2defc64779f32d7ad63b246dccc30` |
| [evaluation/hybrid_integration_2026-11-08_df8b9377/live_checks.json](hybrid_integration_2026-11-08_df8b9377/live_checks.json) | `e242a80d251f9ea547fa6f16eecc5c146b2a028ec3d8b9022887414da47edd23` |
| [evaluation/hybrid_integration_2026-11-08_df8b9377/live_checks.py](hybrid_integration_2026-11-08_df8b9377/live_checks.py) | `fc81b094b686dc680835391e53f24cecb9b519ca4a6cc7196daa9fe44feed045` |
| [evaluation/hybrid_integration_2026-11-08_df8b9377/offline_final.xml](hybrid_integration_2026-11-08_df8b9377/offline_final.xml) | `49e13c5fb1d3cb3aad5f7108d647c8fb873673192fa34428ac19d6e012ed93d2` |
| [evaluation/hybrid_integration_2026-11-08_df8b9377/offline_tests.xml](hybrid_integration_2026-11-08_df8b9377/offline_tests.xml) | `96524fa478c0782bf8e01529e31467a18b8bc79dc439ff59f00c4e89cc06316a` |
| [evaluation/hybrid_integration_2026-11-08_df8b9377/regression_final.xml](hybrid_integration_2026-11-08_df8b9377/regression_final.xml) | `cb612b31d3e3cb2f70f7f4dcce90c9f2c83d269a66b8f0dab338195c662b093c` |
| [evaluation/hybrid_integration_2026-11-08_df8b9377/regression_tests.xml](hybrid_integration_2026-11-08_df8b9377/regression_tests.xml) | `47c669737f581407310d42188a85cd420d07f38311d8f34fa7c45e96bf9524b6` |
| [evaluation/rag_restore_2026-11-08_90ed2390/artifact_hashes.json](rag_restore_2026-11-08_90ed2390/artifact_hashes.json) | `05a4aa88ef42cf7df12c85f5ba087fcf763db246986c5f46d43dbbbbb651c8f6` |
| [evaluation/rag_restore_2026-11-08_90ed2390/dependency_install.json](rag_restore_2026-11-08_90ed2390/dependency_install.json) | `649fe5bcb8ba229cda017219e7a9179072fccd6c29f23a729ae7bf55b94cdf93` |
| [evaluation/rag_restore_2026-11-08_90ed2390/dependency_plan.json](rag_restore_2026-11-08_90ed2390/dependency_plan.json) | `649fe5bcb8ba229cda017219e7a9179072fccd6c29f23a729ae7bf55b94cdf93` |
| [evaluation/rag_restore_2026-11-08_90ed2390/final_verification.json](rag_restore_2026-11-08_90ed2390/final_verification.json) | `a38a7a5b1974583f18b49e48b5065049e7735935694794a654c42cd78462e642` |
| [evaluation/rag_restore_2026-11-08_90ed2390/ingest_once.py](rag_restore_2026-11-08_90ed2390/ingest_once.py) | `fc7f884a53c37ef0daeb08fefb91855595785dfcf6817e39a12b4c0edd488423` |
| [evaluation/rag_restore_2026-11-08_90ed2390/ingestion.json](rag_restore_2026-11-08_90ed2390/ingestion.json) | `2d19b3aa79b14683f15967a49223049213851c7cfc24c85651bdec37873fd951` |
| [evaluation/rag_restore_2026-11-08_90ed2390/ingestion_started.json](rag_restore_2026-11-08_90ed2390/ingestion_started.json) | `7cdd5b4651d27a70efb197b72d9f589c52dbc5b600e75a22448bd02de3496dad` |
| [evaluation/rag_restore_2026-11-08_90ed2390/initial_state.json](rag_restore_2026-11-08_90ed2390/initial_state.json) | `13e4f04ecbdc8a4b210a7be247df3a0dd896abc84a1ec521f4759a2f12c777f7` |
| [evaluation/rag_restore_2026-11-08_90ed2390/live_checks.json](rag_restore_2026-11-08_90ed2390/live_checks.json) | `ede96a0bcd14001b4eac24bc3307735b8e7c0808cb978acfd5f0cc3cb3bcc516` |
| [evaluation/rag_restore_2026-11-08_90ed2390/live_checks.py](rag_restore_2026-11-08_90ed2390/live_checks.py) | `314049c41636c53de50e7487fa19e5afd5a8d07ce424906cdf55f1820d230022` |
| [evaluation/rag_restore_2026-11-08_90ed2390/preflight_tests.xml](rag_restore_2026-11-08_90ed2390/preflight_tests.xml) | `77383b1438a20a73fe5f8339546df287767b1afa9706e384ae74dd0fe5661a65` |
| [evaluation/results/inventory_number_audit.json](results/inventory_number_audit.json) | `effe3d5f3c75f78287c0504d6719fa7fb35438efae0fee6cc75f3c34da2d7994` |
| [evaluation/results/inventory_search_benchmark.json](results/inventory_search_benchmark.json) | `e4cb748f3c035f38e3d0364d3e4cbd01290a91024ddd2571ec69360bed439aa2` |
| [evaluation/results/live_inventory_smoke.json](results/live_inventory_smoke.json) | `6aa4f29ab1e47e00bc2023dd694ebece0807d6e6d876b8cd93873864847f9682` |
| [evaluation/results/matching_cases.csv](results/matching_cases.csv) | `3c27fab076b5f7056ad6edc781a4677cce606cecd0b258d08050bf1836f2532a` |
| [evaluation/results/matching_metrics.json](results/matching_metrics.json) | `2ea772f5732285032723fc195ce55a5bb4a2aafc2c52cbe8c698082b377fc53d` |
| [evaluation/results/schema_audit.json](results/schema_audit.json) | `9c9de68babda3e5a807e178988f8f815f02dd1509b662ac5f5ace477c4ad2188` |
| [evaluation/results/test_results.xml](results/test_results.xml) | `017a916275b0f24fba5c0a1dda97beb2f7a1d11fd2478e937b1429b8eee7d163` |
| [evaluation/stabilization_2026-11-14/artifact_hashes.json](stabilization_2026-11-14/artifact_hashes.json) | `fdc74259b583f6f8c7500f763ba25ef7cdeeef80856dc6bc1f3256594dbbef68` |
| [evaluation/stabilization_2026-11-14/clean_inventory/matching_postgres.json](stabilization_2026-11-14/clean_inventory/matching_postgres.json) | `5107e0469646432707d339686afb8582b7d366cfc20d39a14838242bf0f45862` |
| [evaluation/stabilization_2026-11-14/clean_inventory/postgres_verification.json](stabilization_2026-11-14/clean_inventory/postgres_verification.json) | `1c0e2f399f71d91c3eba0aa2f8c2e1c95e532579fea02078d3290a0c77daf618` |
| [evaluation/stabilization_2026-11-14/clean_inventory/scalability.json](stabilization_2026-11-14/clean_inventory/scalability.json) | `877973d7f4c00fbae4e60d23efd58d612f3518e308906da0b8f2b33443ddf672` |
| [evaluation/stabilization_2026-11-14/inventory_search_benchmark.json](stabilization_2026-11-14/inventory_search_benchmark.json) | `d439df51ef86442f45df2742428088c831ba77081c46f2ed92c7318b67f329f2` |
| [evaluation/stabilization_2026-11-14/matching/matching_cases.csv](stabilization_2026-11-14/matching/matching_cases.csv) | `ffed103a4776f3fcc29cdfc708a07df3e6e5b45fa6164e13d6654c2045e6758f` |
| [evaluation/stabilization_2026-11-14/matching/matching_metrics.json](stabilization_2026-11-14/matching/matching_metrics.json) | `8598d75852bd562bcad737ffe5fec0c43aca8bf06fe25004534910d4f897f02d` |
| [evaluation/stabilization_2026-11-14/pdf_checks.json](stabilization_2026-11-14/pdf_checks.json) | `c12fdb85ec12895a50b15c5d32aebd333f9ef74d8cf852854dc1cf6b8de219d7` |
| [evaluation/stabilization_2026-11-14/performance.json](stabilization_2026-11-14/performance.json) | `65ca61987cd6ccb2b6afe7b627ae842dae711c22c5179fb0ae5f28672bea2660` |
| [evaluation/stabilization_2026-11-14/readonly_cases.json](stabilization_2026-11-14/readonly_cases.json) | `3ad25f96acb0c13ebeffc26092e080c828aa1cd2750476e4082178c67ec71d58` |
| [evaluation/stabilization_2026-11-14/source_environment.json](stabilization_2026-11-14/source_environment.json) | `5b03f9a79a1e053c7aa06e5616e3166bf5045ff45e8f9fcd8cfc2b8042d53c3a` |
| [evaluation/stabilization_2026-11-14/test_results.xml](stabilization_2026-11-14/test_results.xml) | `327471ca77a07b4fa18d01c52e08599067f44eb703d649b93cc1ea8e9f70f934` |
| [evaluation/stabilization_2026-11-14/verification.json](stabilization_2026-11-14/verification.json) | `ac7d891ca0ac8587460c039a936ad56fae2e943c51d02744dbd16c8c8c1af947` |

## 5. Helyi, ignorált stabilizálási naplók és bizonyítékok

A teljes full_run.log és a köztes XML-ek sikertelen próbákat is őriznek. A before.json hash-eket tárol, nem teljes korábbi forrást. A finalize.py történeti ellenőrzőprogram, **ne futtasd ellenőrzésként véletlenül**: DB-t olvas és eredményfájlokat ír. Az indexelés csak olvasta.

| Forrás | SHA-256 |
|---|---|
| [.cache/stabilization_2026-11-14/baseline.xml](../.cache/stabilization_2026-11-14/baseline.xml) | `8cf4ec479a6ef38fb1dc54e2d232e293c5ba53bf4a68c20c850ebd33805579e4` |
| [.cache/stabilization_2026-11-14/before.json](../.cache/stabilization_2026-11-14/before.json) | `d8efeff2a184c2a6cb0a374c64317660b182be754f11525ebd867916fb6e719a` |
| [.cache/stabilization_2026-11-14/database_before.json](../.cache/stabilization_2026-11-14/database_before.json) | `eb284dc5b3d1e7d8c38bdc730698284ed3bdefcce408101b098f038626b37cae` |
| [.cache/stabilization_2026-11-14/final_source_before.json](../.cache/stabilization_2026-11-14/final_source_before.json) | `5b03f9a79a1e053c7aa06e5616e3166bf5045ff45e8f9fcd8cfc2b8042d53c3a` |
| [.cache/stabilization_2026-11-14/finalize.py](../.cache/stabilization_2026-11-14/finalize.py) | `0d90e3bff61a1f1877d9c8dcdaea0a9eb3c4710f901cb84b0a3eb79e90820001` |
| [.cache/stabilization_2026-11-14/full_run.log](../.cache/stabilization_2026-11-14/full_run.log) | `9857d93d144b48ac317a302d55557cf785f1ebdc71bf0da4d6d4bf04fa5c3d79` |
| [.cache/stabilization_2026-11-14/full_run.xml](../.cache/stabilization_2026-11-14/full_run.xml) | `5c21de80dcce2cb6d70a615431d43e15faa6188a63b0298975511e22d515dded` |
| [.cache/stabilization_2026-11-14/new_matching.log](../.cache/stabilization_2026-11-14/new_matching.log) | `32a7ac2b9ba5f1fe187f4a02fe23e40833a818f5b848334d1f2296a422a5eebf` |
| [.cache/stabilization_2026-11-14/parser_checks.xml](../.cache/stabilization_2026-11-14/parser_checks.xml) | `977ee43d5447c156b4e7e4fb736bddf01014565ae6950350bc57a2394f9e4a16` |
| [.cache/stabilization_2026-11-14/performance.json](../.cache/stabilization_2026-11-14/performance.json) | `65ca61987cd6ccb2b6afe7b627ae842dae711c22c5179fb0ae5f28672bea2660` |
| [.cache/stabilization_2026-11-14/regression.xml](../.cache/stabilization_2026-11-14/regression.xml) | `45cb4ae3923393926d6d81b4936c63ad1652c1933820358a338bbcdd999292d5` |
| [.cache/stabilization_2026-11-14/release_benchmark.json](../.cache/stabilization_2026-11-14/release_benchmark.json) | `d439df51ef86442f45df2742428088c831ba77081c46f2ed92c7318b67f329f2` |
| [.cache/stabilization_2026-11-14/release_run.log](../.cache/stabilization_2026-11-14/release_run.log) | `19d5333dd4e995eda91435b711b5e354e5908d5f931a39bf0e31780ce266c64c` |
| [.cache/stabilization_2026-11-14/release_run.xml](../.cache/stabilization_2026-11-14/release_run.xml) | `327471ca77a07b4fa18d01c52e08599067f44eb703d649b93cc1ea8e9f70f934` |
| [.cache/stabilization_2026-11-14/release_run/inventory_matching_pg0/postgres.log](../.cache/stabilization_2026-11-14/release_run/inventory_matching_pg0/postgres.log) | `aa6506e1e6571b604c7b25123b4f6626fa5919da21c75fe8ab849efe71d7e7da` |
| [.cache/stabilization_2026-11-14/release_run/inventory_matching_pg1/postgres.log](../.cache/stabilization_2026-11-14/release_run/inventory_matching_pg1/postgres.log) | `cfc565ac5acdfaaee37e4d900155d7181c0a5f719e8429dbdee40ea045c27cae` |
| [.cache/stabilization_2026-11-14/release_run/inventory_matching_pg2/postgres.log](../.cache/stabilization_2026-11-14/release_run/inventory_matching_pg2/postgres.log) | `17979afc1541bf752773b7a30731c40d86e58d28f00fe092546e22b6d0500502` |
| [.cache/stabilization_2026-11-14/release_run/inventory_matching_pg3/postgres.log](../.cache/stabilization_2026-11-14/release_run/inventory_matching_pg3/postgres.log) | `fcf3fc7698548a3a776957562114782ec9a9b19a7f7cd4e04532e0331f56e48e` |
| [.cache/stabilization_2026-11-14/targeted.xml](../.cache/stabilization_2026-11-14/targeted.xml) | `89d36af66d02a6265f89e861c6509cdc3712a392abd21907f2d8afa5030b49b8` |
| [.cache/stabilization_2026-11-14/verified_benchmark.json](../.cache/stabilization_2026-11-14/verified_benchmark.json) | `af1c7fe3023a5b5c7e57906bbef0a28b578c3ce99ea9318c4737e1e49e727332` |
| [.cache/stabilization_2026-11-14/verified_run.log](../.cache/stabilization_2026-11-14/verified_run.log) | `1e9c4f3858fd743162c5ae296fbbbeb41c3018315222a45dc73f23ff4b74f5be` |
| [.cache/stabilization_2026-11-14/verified_run.xml](../.cache/stabilization_2026-11-14/verified_run.xml) | `36d43fbed9451ebb338fecfbc403c7a73ba98b360ecb82cbb5e0911b556613df` |
| [.cache/stabilization_2026-11-14/working_changes.json](../.cache/stabilization_2026-11-14/working_changes.json) | `67a58fac662d5827e6d8939885d89185bd58ff3dff202d67326eb7697ccc7cfd` |

PostgreSQL-verziót igazoló első naplósor:

`2026-11-14 22:43:52.016 CET [21912] LOG:  starting PostgreSQL 18.3 on x86_64-windows, compiled by msvc-19.44.35223, 64-bit`

## 6. Vizsgált teszt- és mérőkód, konfiguráció és referencia

Teszt assertion: VERIFIED_FROM_TEST; implementáció: VERIFIED_FROM_SOURCE. Egy tesztfüggvény jelenléte önmagában nem futási eredmény: ehhez a CSV JUnit-hivatkozását kell használni.

| Forrás | SHA-256 |
|---|---|
| [app/db/connection.py](../app/db/connection.py) | `fd390dd7797175c9297bf4dba60a9ce3a4a0ea60bfb58b02c1cce1172f55d724` |
| [app/db/executor.py](../app/db/executor.py) | `b5d4b3eb06c5c91a5feba10e10a8ff3cdb8d7e1db296bcb085396049209513cb` |
| [app/document_processing/config.py](../app/document_processing/config.py) | `3fa7daedc5f2251fd1ce75aeeab1bd7bd6160a5f133c9e91744ada58304b95ea` |
| [app/document_processing/docling_parser.py](../app/document_processing/docling_parser.py) | `283ee9a7b4b752455567c36f1aa6c57946b86804937345d68e478a9c3be046cf` |
| [app/document_processing/extraction_service.py](../app/document_processing/extraction_service.py) | `77a2798d61f27143b86730f47eef63c903edf57a3834f56db634e9c7ef688119` |
| [app/document_processing/field_mapper.py](../app/document_processing/field_mapper.py) | `3cbc10762f2304faeaa2da8b26ebcc05703ec8a0d7c4acb9885c2e15daadb92f` |
| [app/document_processing/provenance.py](../app/document_processing/provenance.py) | `521619f805b6d3d8cfa9894accf996ba6a3ba0b5ff3c9d3e8d7e9f0e9babbc9b` |
| [app/document_processing/validation_service.py](../app/document_processing/validation_service.py) | `0ecfd7c1e1ad5aa33a250a1185b07d8ba035d84e3e9287031e8e9dfd512868a5` |
| [app/evaluation/dataset.py](../app/evaluation/dataset.py) | `0240f2f552bf0ad801608ece2407f199be2e134d755c53028d6fd1b148554fce` |
| [app/evaluation/metrics.py](../app/evaluation/metrics.py) | `87378a71e499d9ca9e9c44d346785a6746f8ec43ec2e51b9b4aa1d8c7705638f` |
| [app/evaluation/runner.py](../app/evaluation/runner.py) | `2d19ab06a70882a6ddb033389b0b644be2fcb0cea4b4cd31b0acadd772b38f6e` |
| [app/rag/manuals.py](../app/rag/manuals.py) | `b7c1d355d37b6c9e241ace5a183fb1c231e60b2f7fd6645b53138a62d2fd5e51` |
| [app/record_matching/candidate_service.py](../app/record_matching/candidate_service.py) | `2436dee61d11e7c64b8a350ed5789e5fe2b2f6a076c17221691dc6c484b3873e` |
| [app/record_matching/comparison_service.py](../app/record_matching/comparison_service.py) | `b5a953c697c7d25d7d2dcbb2be5bd528a8c7a52823756a90b5acc39cd2976a42` |
| [app/record_matching/config.py](../app/record_matching/config.py) | `cc9b61c026919d5da0e795011d013a8010bbeebcc88471ca7f38511f91822654` |
| [app/record_matching/matching_engine.py](../app/record_matching/matching_engine.py) | `61d58c24a227c40a7822e6ad0eec0a17720bfed49fed32a8cad635a7a675cc3f` |
| [app/record_matching/models.py](../app/record_matching/models.py) | `b9b758556211a87fb9640c6d907de74eed6cd5a92626a3fd9464490cc9a7b679` |
| [app/record_matching/normalization.py](../app/record_matching/normalization.py) | `a1708b4c5cc8daa4be37f1194302371ea23d3594fa6b8b4620a816a32ed4eb48` |
| [app/record_matching/preparation.py](../app/record_matching/preparation.py) | `39eb8177ac51b045853f57097ff7c609e166ca5f4e85206046a31797452c59cc` |
| [app/record_matching/reconciliation_service.py](../app/record_matching/reconciliation_service.py) | `c06224c3d75be904be2b78aa9877cf8393f3648eab9a16246500b4916414bda6` |
| [app/record_matching/repository.py](../app/record_matching/repository.py) | `a1c6d6e3ab953d99eb7d9b04e8c846fdb7f32d5f977a4c5fed05c680ec8433f3` |
| [app/record_matching/suggestion_engine.py](../app/record_matching/suggestion_engine.py) | `2e469081aa66ae4cdb6e23db7cec43c368511e594e54081227c0089a07d6160f` |
| [app/security/guardrails.py](../app/security/guardrails.py) | `ee3d37e8b13766b427e1ec918dba37055156db3e03f3e890a9dd89107ec1792d` |
| [app/security/sql_validator.py](../app/security/sql_validator.py) | `5c12a4792dae0a15f14d52277a072e65d1a5c736afebfa530fb8a0933e809a20` |
| [app/services/llm_service.py](../app/services/llm_service.py) | `d366626fe609ab15c9454b55825dc219a6dd9a68c5e5950cdac0bc5b6b3dd34f` |
| [app/test_data/database.py](../app/test_data/database.py) | `927d6bfb703a6954a701d11b49143cb0c1897fd3baf7b10dfa74717a66c969d1` |
| [app/test_data/evaluation.py](../app/test_data/evaluation.py) | `3e65aa0ad952d338c788072221489e1589f05db4edebaaf0d54f2d3500e23164` |
| [app/web/reconciliation_preview.py](../app/web/reconciliation_preview.py) | `2c09800bb675579683b9c32af5d26586f925ee6707cc0a77526f7b3a765aedf8` |
| [app/web/simple_server.py](../app/web/simple_server.py) | `ef9731897fc8af5a5dfaa374a9e6ddbf45b93c9be6c8d0bb2bff7a84c34900d5` |
| [data/synthetic/ground_truth.json](../data/synthetic/ground_truth.json) | `0102dff4acb9d6417969611de737c513b4199a795c9c5d393ce41b04566e5413` |
| [docs/document_processing_stabilization_2026-11-14.md](../docs/document_processing_stabilization_2026-11-14.md) | `1adecf827f609555c923ff500150081d569e4ba8d1389f2cb9573e02ab94f2d0` |
| [docs/thesis_hybrid_integration_result.md](../docs/thesis_hybrid_integration_result.md) | `b1dc859d53facd3cd17cb1fb2d43a742b6139d24b25222ae7e193dd67ccbfc22` |
| [requirements-dev.txt](../requirements-dev.txt) | `5db75c0524617c465009cfd230e3b20346b6e0cd1f755673b8e1140ea145a849` |
| [requirements.txt](../requirements.txt) | `8eab82f34f3ddfd5342e58b1414d5e42f53993c04e32718210d439a01c6b3994` |
| [scripts/evaluate_clean_inventory.py](../scripts/evaluate_clean_inventory.py) | `0587598d61a58ccf126951ec0f92b88c4417d34433e2b4dbb7c73436bbfe01de` |
| [scripts/evaluate_matching.py](../scripts/evaluate_matching.py) | `80bfcfffc87b0b023fe4beb867c5778d15b8fa45116b93d06e8b73048d5a42ef` |
| [tests/conftest.py](../tests/conftest.py) | `3629e8744253209b6143753a7e40c68f6e823cb2ab2314ddd0e94b27b249a733` |
| [tests/fixtures/detailed_single_asset.json](../tests/fixtures/detailed_single_asset.json) | `b87e79be508dc3dd42fb673d8ede27fd14662c5ff92e719ab766c1a6360521da` |
| [tests/fixtures/matching_evaluation.json](../tests/fixtures/matching_evaluation.json) | `773aaf4da61ec1bafc1f86619e566b004546eb6895795664f7729d500b58d062` |
| [tests/test_candidate_search.py](../tests/test_candidate_search.py) | `e24536387fb7a568672d4ec1d92c6dd6016cbd701ed7ece80d4b9d961ccf17ac` |
| [tests/test_chunker.py](../tests/test_chunker.py) | `5d787804740f6e1b15b63e8202b1f73d63a46cfd6670d45d9aaf8a87d34bc999` |
| [tests/test_detailed_single_asset.py](../tests/test_detailed_single_asset.py) | `916ab40a2008a8f91f9f7b1481083f6219619b30913529684f55ba389a1accf6` |
| [tests/test_docling_pdf_smoke.py](../tests/test_docling_pdf_smoke.py) | `b87d21ec061de325d3fd791cf7a6323907af822f8257050b2a6d5c0717bcba0e` |
| [tests/test_document_ingestion.py](../tests/test_document_ingestion.py) | `8b362ca34f7843115ed88dc0d0777fb3e697839ddef97456ab959befdeb38568` |
| [tests/test_document_processing.py](../tests/test_document_processing.py) | `e9a05c1b9d2ccdc09e5e4099bc9d4944f47603bc8633408fcff88cf897114b6e` |
| [tests/test_document_regression.py](../tests/test_document_regression.py) | `66d817963e047416ce8f5e41af33183ac00dff92756e80009403f9acdc5b4e91` |
| [tests/test_document_stabilization.py](../tests/test_document_stabilization.py) | `e179a072ab8d1465fe665e1a751fa9678f352ae8be3b288ef11f2c3ff30f2f6c` |
| [tests/test_financial_normalization.py](../tests/test_financial_normalization.py) | `08abb2b8fc960c9768d7d2b47b77010baaaef268e10d4c01bbd4b0d112e3eb03` |
| [tests/test_guardrails.py](../tests/test_guardrails.py) | `8129e3e33c5a189421851377198a62b81ced9a4ae763f162b284205dd98dbd16` |
| [tests/test_ingestion.py](../tests/test_ingestion.py) | `5b71e1d15c70089a5f6a878743e3fc0622f888612151254db3175fdb7d203687` |
| [tests/test_injection_cases.py](../tests/test_injection_cases.py) | `e8010a6763f5b4c1d18eb739e59b307d0459c1895d675f31cc1fa662e01db843` |
| [tests/test_inventory_clean_integration.py](../tests/test_inventory_clean_integration.py) | `672764bb281ae4cb698c8dedcc951697e60de4154684dc201625cc2d8573486c` |
| [tests/test_inventory_data_generator.py](../tests/test_inventory_data_generator.py) | `9bca3ca7f360f5502d90d6784af5423a4dd5856591d07f24cfffebddab119a80` |
| [tests/test_inventory_identity.py](../tests/test_inventory_identity.py) | `a6bac56bf2d985c09cfee88c0e9b2933f5ec05e26b4ada15c2055814a5056372` |
| [tests/test_inventory_scalability.py](../tests/test_inventory_scalability.py) | `e4189dc6f060e8f1fbad5e343a8a2f0fab1dc3daa5dc9a9bdb045c90b22ca580` |
| [tests/test_inventory_seed_loader.py](../tests/test_inventory_seed_loader.py) | `e2426df995c382f255da89b054a9ebeda96d7c58f00e1e6a53346aef10083999` |
| [tests/test_llm_service.py](../tests/test_llm_service.py) | `a457068464475d99b5a6d7c71f9c525fc683da456e0bd8427cdbd92c3d0385db` |
| [tests/test_matching_evaluation.py](../tests/test_matching_evaluation.py) | `69b823dd4af12e93873ba9893faaf9ed8eb8e9f8c3effe8fa652585131aa9f80` |
| [tests/test_matching_evaluation_metrics.py](../tests/test_matching_evaluation_metrics.py) | `23bed6b87a2867d7b08ee70c79af9be88db33245feb8f99543248c7b95fa8ef8` |
| [tests/test_matching_postgres.py](../tests/test_matching_postgres.py) | `8d0efe6a31c97c9becf575a863ea27d7155da09c3163570d6ffabc08d9f19315` |
| [tests/test_model_manuals.py](../tests/test_model_manuals.py) | `0464242ce43944fa71cb5e6c36acc0603ae8d68788ff6c18ab0be83883c00a7a` |
| [tests/test_parser.py](../tests/test_parser.py) | `7455239e947d11c5d52f0d0e084bc077592df2ffebf163e81d113cd296a22cab` |
| [tests/test_rag.py](../tests/test_rag.py) | `436b74c902d9320f1d1b51a69ebf89e0f78be98260f858b4bc500244c946843f` |
| [tests/test_reconciliation_domain.py](../tests/test_reconciliation_domain.py) | `516003d45999f93774303f23420ace3ddb2fc834fb5545c7038d06f35f73cd70` |
| [tests/test_reconciliation_ui.py](../tests/test_reconciliation_ui.py) | `7f0735513be25f0fc435b08f67f00537a5e631689e840a12116384b5e92679e0` |
| [tests/test_record_repository.py](../tests/test_record_repository.py) | `0f6162ce1103a702e4e356ffba6def11748ea896db6dcdffc4b8a3d00d8910a0` |
| [tests/test_retriever.py](../tests/test_retriever.py) | `eaf57f5bb3dd066f5348c07eb299914939d10539be45902ad2042026081062f3` |
| [tests/test_router.py](../tests/test_router.py) | `9eaa45fa203357be8a0d542f0a856300afea9b68930cde234408db5a3ac9b23c` |
| [tests/test_sql_validator.py](../tests/test_sql_validator.py) | `2cf862712b29c2d7514974e1b67ca680e211686bbb134c2f8bee61b7e03ed05b` |
| [tests/test_stabilization_pdf.py](../tests/test_stabilization_pdf.py) | `2e43235afdf5f4754d1d4c85328c37efc7cf3149a8ec648de20f2649e201dfa8` |
| [tests/test_stabilization_postgres.py](../tests/test_stabilization_postgres.py) | `14c8ecea543a4c53679f1e4c42c4223cbaa990a6a86cefec544e1ef66de160bf` |
| [tests/test_streamlit_environment.py](../tests/test_streamlit_environment.py) | `7e8566ea43256f3682e913989029215bcc8570825509120958896addca5ec55f` |

## 7. Reprodukálási parancsok – ebben az auditban nem futtatva

A teljes tesztkör saját ideiglenes PostgreSQL-klaszterekbe ír. Ez nem módosítja az alkalmazás `DB_*` célját, de több percig tartó integrációs teszt, ezért a jelen dokumentációs auditban nem indítottuk el. Az alábbiak a jelenlegi forrásból levezetett **újrafuttatási minták**, nem hiányzó történeti shellnapló rekonstruált másolatai. A 515 PASS nem előre garantált eredmény.

Előfeltételek:

- Python 3.11.9 és a mentett `source_environment.json` csomaglistájával összevetett virtuális környezet. A `requirements-dev.txt` tartalmazza a tesztfüggőségeket, de a pypdf pin/install eltérés miatt önmagában nem pontos lockfile.
- PostgreSQL `initdb` és `pg_ctl`; a vizsgált futás 18.3. Nem alapértelmezett binárisút esetén `MATCHING_TEST_PG_BIN` szükséges.
- Helyi Docling-modellek; a PDF-kapcsoló nélkül a megfelelő tesztek kihagyódnak. A példában a Hugging Face offline mód megakadályozza az új modellletöltést; hiányos cache esetén ez hibát okozhat.
- Az eredeti T02 PDF a teszt által elfogadott útvonalon, ellenőrzött SHA-256-tal. A gyártói PDF-ek a `app/rag/manuals.py::PDF_DIRECTORY` és `data/model_manuals/manifest.json` szerint, helyi cache-ben. Nélkülük a vonatkozó tesztek skipet adnak; teljes kézikönyvet nem kell repositoryba másolni.
- A régi mérési fájlokat ne használd kimenetnek. A hat kézi `main()` segédprogram nem helyettesíti a pytestet; egy részük élő API-t hívhat vagy Qdrantot írhat.

### 7.1. Új futási könyvtár és teljes suite

PowerShell, a projekt gyökerében. A T02 útvonalát a saját meglévő fájlhoz kell igazítani; nem automatikus letöltés.

```powershell
$runDir = Join-Path (Get-Location) (".cache/thesis-repeat-" + [guid]::NewGuid().ToString("N"))
New-Item -ItemType Directory -Path $runDir | Out-Null
git rev-parse HEAD | Set-Content -Encoding UTF8 (Join-Path $runDir "head.txt")
git --no-optional-locks status --porcelain=v1 |
    Set-Content -Encoding UTF8 (Join-Path $runDir "working_tree_before.txt")
.\venv\Scripts\python.exe -X utf8 -B -m pip list --format=json |
    Set-Content -Encoding UTF8 (Join-Path $runDir "packages.json")

$oldClean = $env:CLEAN_INVENTORY_REPORT_DIR
$oldBenchmark = $env:MATCHING_BENCHMARK_OUTPUT
$oldPdf = $env:STABILIZATION_T02_PDF
$oldOffline = $env:HF_HUB_OFFLINE
try {
    $env:CLEAN_INVENTORY_REPORT_DIR = Join-Path $runDir "clean"
    $env:MATCHING_BENCHMARK_OUTPUT = Join-Path $runDir "inventory_search_benchmark.json"
    $env:STABILIZATION_T02_PDF = "C:\Users\vincz\Downloads\T02_document.pdf"
    $env:HF_HUB_OFFLINE = "1"
    if (-not (Test-Path -LiteralPath $env:STABILIZATION_T02_PDF)) {
        throw "Az eredeti T02 PDF hiányzik; add meg a meglévő fájl útvonalát."
    }
    $pdfHash = (Get-FileHash -LiteralPath $env:STABILIZATION_T02_PDF -Algorithm SHA256).Hash
    if ($pdfHash -ne "774f537ab0c8b1ba3b6f0db45b445f9d51629b972d9be714015d66d091476902") {
        throw "A T02 PDF nem a korábban mért fájl."
    }
    .\venv\Scripts\python.exe -X utf8 -B -m pytest -q -p no:cacheprovider --run-docling-pdf --run-matching-postgres "--junitxml=$runDir/test_results.xml" 2>&1 |
        Tee-Object -FilePath (Join-Path $runDir "pytest.log")
    $LASTEXITCODE | Set-Content -Encoding UTF8 (Join-Path $runDir "pytest_exit_code.txt")
}
finally {
    $env:CLEAN_INVENTORY_REPORT_DIR = $oldClean
    $env:MATCHING_BENCHMARK_OUTPUT = $oldBenchmark
    $env:STABILIZATION_T02_PDF = $oldPdf
    $env:HF_HUB_OFFLINE = $oldOffline
}
```

Kimenetek: új `test_results.xml`, `pytest.log`, exit code, `clean/matching_postgres.json`, `clean/postgres_verification.json`, `clean/scalability.json`, query benchmark. A pytest ideiglenes könyvtárába további fixture-artefaktumok kerülhetnek; egyedi `--basetemp` használatakor kizárólag erre szánt, új útvonalat adj meg. A kimeneti XML tényleges node-/skip-/error száma a mérvadó. A CSV-ben szereplő végső 515-ös node-listával lehet összevetni.

Verzióhoz kötött új bizonyítékhoz a futás előtt és után a forrás-, teszt-, prompt-, fixture- és bemeneti fájlok hash-eit is rögzíteni kell; a HEAD és a csomaglista önmagában nem elég. A jelen audit ezt nem állítja már elvégzett jövőbeli lépésnek. A meglévő `source_environment.json` fájlköre kiindulási lista, új fájlok esetén bővítendő; a mérés XML-jének/naplójának hash-e kerüljön az új artefaktumjegyzékbe.

### 7.2. Csak az offline matchingbenchmark

A fentihez hasonló új, üres `$runDir` mellett; nincs adatbázis vagy élő AI.

```powershell
.\venv\Scripts\python.exe -X utf8 -B -m scripts.evaluate_matching --dataset tests/fixtures/matching_evaluation.json --repeats 5 --output "$runDir/matching"
```

Kimenet: `matching/matching_metrics.json`, `matching/matching_cases.csv`. A két stratégia ugyanazon fagyasztott 74 fixture-eseten fut. A szimulált DB-hiba-esethez ConnectionError naplóbejegyzés tartozhat; a teljes parancs eredménye és a report az irányadó. Az időadat változhat; a döntések ismétlésenkénti stabilitását a runner ellenőrzi.

### 7.3. Clean offline referencia és célzott PG-benchmark

```powershell
.\venv\Scripts\python.exe -X utf8 -B -m scripts.evaluate_clean_inventory --dataset data/synthetic --expected-count 1000 --report "$runDir/matching_offline.json"
```

Ismert strukturált bemenet, nincs parser/LLM/DB. A fagyasztott referencia két eltérése miatt a CLI 1-es exit code-ot adhat: ez riportált referenciaeltérés, nem feltétlenül összeomlás. A `checks` és `passed/failed` mezőket olvasd. Ez nem az eredeti izolált PostgreSQL-futás környezete.

```powershell
$previousBenchmark = $env:MATCHING_BENCHMARK_OUTPUT
try {
    $env:MATCHING_BENCHMARK_OUTPUT = Join-Path $runDir "targeted_inventory_search_benchmark.json"
    .\venv\Scripts\python.exe -X utf8 -B -m pytest -q -p no:cacheprovider --run-matching-postgres tests/test_matching_postgres.py::test_isolated_inventory_search_benchmark
}
finally {
    $env:MATCHING_BENCHMARK_OUTPUT = $previousBenchmark
}
```

Ez a célzott mérés saját ideiglenes PostgreSQL-adatokat hoz létre; az új kimeneti név nem írja felül a teljes suite benchmarkját. A lokális 100 logikai oldalas próbához **nem adunk kitalált reprodukciós parancsot**: a pontos mérőprogram/timerhatár nem került elő. Új, később megírt mérőprogram külön módszer lenne.

### 7.4. Élő és kézi próbák

A korábbi `live_checks.py`, `ingest_once.py` és betöltési segédek forrásbizonyítékok, nem automatikusan biztonságos újrafuttatási utasítások. Régi útvonalakra írhatnak, API-költséget okozhatnak vagy pontokat tölthetnek fel. Ezeket most nem futtattuk. A 15 dokumentumos kézi mérés reprodukciójához előbb a felhasználó eredeti fájljai, rubrikája és körönkénti konfigurációja szükséges; a stubos pytest nem helyettesíti őket.

## 8. Hiányzó bizonyítékok nyilvántartása

| Hiány | Besorolás | Következmény |
|---|---|---|
| Két kézi kör nyers PDF/CSV/képernyőkép/15 ground_truth, rubrika | USER_MANUAL_RESULT / nyers alap NOT_AVAILABLE | A megadott eredmények megőrzöttek, önálló esetenkénti újraértékelés még nincs. |
| Baseline teljes pontos shellparancs | NOT_AVAILABLE | XML-ből számok/node-ok és skip-ok igazolhatók, nem a teljes környezet. |
| CPU/RAM, Windows pontos kiadás/build | NOT_AVAILABLE | Történeti idők hardverre normalizált összehasonlítása nem állítható. |
| 100 oldalas próba timerforrása és 5 nyers időmintája | NOT_AVAILABLE | Átlag/max megőrizhető; szórás/minimum/teljes pipeline-idő nem számítható. |
| Kézi kör élő LLM snapshot/paraméterek és teljes API-napló | NOT_AVAILABLE | A konfigurált modellnév nem bizonyítja a tényleges történeti szolgáltatói verziót. |
| Teljes DDL-/jogosultság előtte/utána snapshot | NOT_AVAILABLE | Sorhash és ellenőrzött séma/kulcsok igazolhatók, minden DB-objektum változatlansága nem. |
| Kódlefedettség-mérés | NOT_AVAILABLE | Nincs coverage százalék. |

Egy korábbi Markdown beszámoló önmagában REPORTED_ONLY. A főjelentés mérési számai elsődleges XML/JSON/CSV/log alapot kaptak; a kézi minősítéseket kifejezetten USER_MANUAL_RESULT-ként kezeli.
