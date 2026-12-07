# A véglegesített 3–4. fejezet ellenőrzési jegyzete

**Ellenőrzés: 2026-11-16.** Branch: `main`; HEAD: `3d1b4db2c58826f0a54978a08676306ee198df23`. Az ellenőrzés olvasásra és a fejezetdokumentumok szerkesztésére korlátozódott. Új teszt, alkalmazásfuttatás, LLM-hívás vagy adatbázis-művelet nem történt.

**Módosított terjedelmi cél:** a felhasználó új kérése szerint a 3. fejezet 4–5, a 4. fejezet 9–10, együttesen körülbelül 14–15 szakdolgozati oldal. A már elkészült szöveget célzottan bővítettem, a meglévő fájlnevet és alfejezetszerkezetet megtartottam. A korábbi 8–9 oldalas cél már nem érvényes.

## Felhasznált meglévő anyagok

- [uj_modul.docx](<C:/Users/vincz/Desktop/SZAKDOGA/uj_modul.docx>): a 3.1–3.3 követelmény-, architektúra- és döntéstámogatási szövege adta a tervezési fejezet alapját. A 4. fejezet használható felelősségmegosztását és integrációs leírását is megtartottam, a tesztkörnyezet részletezése nélkül.
- [Korábbi szakdolgozat PDF](<C:/Users/vincz/Desktop/SZAKDOGA/Szakdolgozat_VinczeBalazs (2).pdf>): 2. fejezet, PDF 10–26. oldal, stílusminta és ismétlésellenőrzés; 3. fejezet, 27–28. oldal, korábbi terv. A PDF 4. fejezete csak címsorvázlat. A korábban megadott helyi fájlt használtam, nem feltételeztem újabb PDF-változatot.
- [Végleges implementációs leírás](thesis_document_processing_final_implementation.md): a nyolc alfejezetet négybe vontam össze. Az adatmodellek, forráskötés, normalizálás, csoportosítás, keresés, diff és javaslatok leírását a jelenlegi kóddal összevetve használtam fel.
- [Stabilizálási leírás](document_processing_stabilization_2026-11-14.md): a javítások technikai tartalmát vetettem össze a kóddal. A mérési és tesztértékelési részeket nem vettem át.

Minden szükséges korábbi alapanyag elérhető volt; nincs kitalált pótlás. A törzsszöveg nem tartalmaz tesztszámokat, PASS/PARTIAL/FAIL arányokat vagy pontossági eredményeket.

## A célzott bővítés tartalma

A 3. fejezet kiegészült az ellenőrizhetőség és a korlátozott feldolgozás követelményeivel, a sablonalapú és egylépcsős megoldásokkal való összevetéssel, a köztes adatmodellek szerepével, valamint a determinisztikus matching indokaival. Az alternatívák leírása architekturális mérlegelés, nem új összehasonlító mérés vagy bizonyított fejlesztéstörténet.

A 4. fejezetben részletesebb a darabolás, a JSON-javítás, az előfordulások forráshoz kötése, a kötegelt mezőmegfeleltetés, a csoportképzés és a keresési bemenet előállítása. Bővült az egyediségvizsgálat, a pontozás, a döntési sorrend, a mezőszintű diff és az állapotkezelés leírása. Rövid példák mutatják be a számítás és mezőérték különbségét, az ismételt leltári szám kezelését és a modellszámkonfliktust. Ezek működési szemléltetések, nem új tesztfutási eredmények. Egy kis táblázat foglalja össze a normalizálás és bizonytalanságkezelés néhány szabályát; az egyetlen architektúraábra változatlan.

## Pontosított vagy elhagyott korábbi állítások

| Korábbi szöveg/terv | A véglegesített változat kezelése |
|---|---|
| A régi PDF/TXT-ingestion kibővítése indítaná a strukturált feldolgozást. | Az új PDF/DOCX-elemzés külön ág, két szolgáltatási szakasszal. |
| Dokumentumtípusonként rögzített extraction-adatmodell. | Általános mezőelőfordulások és külön célséma-megfeleltetés szerepel. |
| Az item_code önmagában stabil fizikai azonosító; embedding/LLM is végezhet matchinget. | Elsődleges leltári szám, futásidejű egyediségvizsgálat és determinisztikus exact/fuzzy döntés. |
| Azonos címke–érték–idézet minden ismétlése összevonható. | A külön oldali/forrásbeli előfordulás megmarad; az átfedésből származó duplikáció szűrhető. |
| Több eszköz vagy belső konfliktus egységesen blokkolja a feldolgozást. | Biztonságos eszközcsoportok külön egyeztethetők; a belső konfliktus és a hozzárendeletlen mező külön kezelendő. |
| Másodlagos azonosítókonfliktus mellett elvész az elsődleges találat. | A megtalált leltári rekord megőrizhető, elfogadása azonban konfliktus miatt tiltott lehet. |
| OCR-adat vagy normalizált összeg automatikusan megbízható. | Előjelmegőrzés, számítás/mezőérték szétválasztás, szigorú számtan és explicit OCR-bizonytalanság. |
| Review-felülethez jóváhagyást követő persistence szolgáltatás tartozik. | Csak megjeleníthető javaslat van; nincs tényleges csatolás, leltári írás vagy tartós jóváhagyási folyamat. |

A korábbi implementációs Markdown forrásjegyzéke még a régi HEAD-re és commitolatlan fájlokra hivatkozik. Ezt a történeti megjegyzést nem másoltam a törzsszövegbe; a jelen ellenőrzés verzióját fent rögzítettem. A régi dokumentumot nem módosítottam.

## A lényegi technikai állítások kódalapja

| Szövegrész | Ellenőrzött forrás |
|---|---|
| Két feldolgozási szakasz, szigorú adatátadás | [processing_service.py](../app/document_processing/processing_service.py), [models.py](../app/document_processing/models.py), [reconciliation_service.py](../app/record_matching/reconciliation_service.py) |
| Docling, extraction, megfeleltetés, bizonyíték | [docling_parser.py](../app/document_processing/docling_parser.py), [extraction_service.py](../app/document_processing/extraction_service.py), [provenance.py](../app/document_processing/provenance.py), [field_mapper.py](../app/document_processing/field_mapper.py) |
| Darabolási és kötegelési alapértékek, JSON-javítás | [feldolgozási konfiguráció](../app/document_processing/config.py), [llm_json.py](../app/document_processing/llm_json.py) |
| Normalizálás, csoportok, belső konfliktus | [validation_service.py](../app/document_processing/validation_service.py), [grouping.py](../app/record_matching/grouping.py), [preparation.py](../app/record_matching/preparation.py) |
| Keresés, kulcsok, pontozás, diff | [repository.py](../app/record_matching/repository.py), [matching_engine.py](../app/record_matching/matching_engine.py), [candidate_service.py](../app/record_matching/candidate_service.py), [comparison_service.py](../app/record_matching/comparison_service.py) |
| Súlyok és döntési küszöbök | [egyeztetési konfiguráció](../app/record_matching/config.py) |
| Javaslat, UI és export | [suggestion_engine.py](../app/record_matching/suggestion_engine.py), [egyeztetési modellek](../app/record_matching/models.py), [document_preview.py](../app/web/document_preview.py), [reconciliation_preview.py](../app/web/reconciliation_preview.py), [document_exports.py](../app/web/document_exports.py) |

Az LLM-kimenet forrásellenőrzése nem teljes szemantikai bizonyítás. A magas OCR-score nem helyességi garancia, a matchingpontszám nem valószínűség. Ezeket a korlátokat a törzsszöveg megtartja. Nem állítja, hogy minden többeszközös irat feldolgozható vagy minden új eszköz felismerhető.

A hiányzó idézet és a kifejezetten bizonytalan kinyerés nem azonos programállapot. A `preparation.py` a hiányzó idézetet figyelmeztetéssel kezeli, miközben a validált mező még részt vehet a jelöltkeresésben. A `comparison_service.py` az ilyen adatot bizonytalannak jelöli; a `suggestion_engine.py` tisztasági feltétele pedig megköveteli a bizonyítékot. A bővített szöveg ezt a határt külön megnevezi, nem állít minden forráshiány esetén keresési tilalmat. Az egyeztetés `hybrid` stratégiáját is megkülönbözteti a régi SQL/RAG HYBRID útvonaltól.

## Emberi végellenőrzés és kapcsolódás a 2. fejezethez

A technikai leírás a jelenlegi kódhoz ellenőrzött; külön történeti bizonyíték nélkül nem állítja, hogy minden módosítás pontosan ugyanabban a fejlesztési körben készült. Beillesztéskor a szerzőnek az oldaltöréseket, a képlet megjelenését, az ábra olvashatóságát és számozását kell ellenőriznie. Az új szöveg és ábra AI-közreműködésének jelölését a PDF meglévő eszközhasználati jegyzékével is össze kell hangolni. A Mermaid forrását nem rendereltem Word/PDF oldalképpé.

A 2. fejezettel rövid fogalmi érintkezés a PostgreSQL, Streamlit, sémakezelés és LLM-kapcsolat említése. A 3. fejezet ezekre kapcsolódási pontként utal; nem ismétli meg a routingot, embeddinget, Qdrant-payloadot vagy a Text-to-SQL folyamatot. A 2. fejezet történeti „nincs rekordegyeztetés” megállapítása a kiinduló állapotra vonatkozó bevezető mellett továbbra is értelmezhető. A későbbi gyártói kézikönyves HYBRID-bővítés nem tárgya ennek a két fejezetnek.

**Későbbi rövidítési lehetőség a 2. fejezethez:** a 2.1 fejlődéstörténetből a megőrzött architekturális döntésekre lehet szűkíteni a leírást. A 2.3–2.6 részekben az ismételt adatfolyam-felsorolások és függvényenkénti magyarázatok összevonhatók a meglévő ábrák köré. A 2.8 biztonsági és 2.9 korlátleírásból megőrzendő az olvasási határ és a strukturált dokumentumegyeztetés akkori hiánya; az általános célmondatok ismétlései rövidíthetők. E részeket most nem írtam át, oldalszám-megtakarítást új tördelés nélkül nem garantálok.

## Terjedelem és megőrzés

| Bővített törzsszöveg | Szószám | Becsült terjedelem |
|---|---:|---:|
| 3. fejezet | 1041 | kb. 4,5–5 oldal, az ábrával |
| 4. fejezet | 2385 | kb. 9,5–10 oldal, a táblázattal |
| Összesen | **3426** | **kb. 14–15 oldal** |

A számlálás a szóközzel elválasztott, betűt vagy számot tartalmazó szövegegységekre épül, a címsorokkal, képaláírásokkal és a táblázat szövegével együtt. A Mermaid-kód, a Markdown szerkezeti jelölései és az önálló írásjelek nem részei a számlálásnak; a Word számlálója kismértékben eltérhet. A külön ellenőrzési jegyzet nem része a fejezetek terjedelmének.

Az oldalbecslés a csatolt PDF-ben megfigyelt szövegsűrűséghez közeli, körülbelül **250 szó/törzsoldal** mellett készült. A szöveg önmagában 4,16, illetve 9,54 oldalnak felel meg; az ábra hozzávetőleg féloldalas helye, a táblázat elrendezése és a tördelési térközök adják a fenti becslést. Ez nem a Word-sablonban ellenőrzött oldalszám. A tényleges terjedelmet a betűméret, sortáv, margó, ábraméret és fejezetkezdés határozza meg; a teljes dolgozat terjedelme csak végső összeállításkor ellenőrizhető.

Az ábra a Markdownban és a külön [Mermaid-fájlban](thesis_new_module_architecture.mmd) ugyanaz az egy ábra. Az 1., 2. és 5. fejezet, az eredeti PDF/DOCX, az alkalmazáskód, a konfiguráció és a mérési riportok változatlanul maradnak. A korábban elkészített négy `evaluation/thesis_*` dokumentumhoz sem nyúltam.
