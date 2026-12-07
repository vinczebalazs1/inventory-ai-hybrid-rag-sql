# 3 A dokumentumfeldolgozó bővítés tervezése

## 3.1 A továbbfejlesztés célja és követelményei

A korábbi fejezetben bemutatott InventoryAI rendszer továbbfejlesztésének célja a dokumentumalapú leltárellenőrzés kialakítása volt. Az új modulnak a feltöltött dokumentumokból strukturált leltári adatokat kell előállítania, meg kell határoznia azok kapcsolatát a nyilvántartott fizikai eszközökkel, majd jeleznie kell az eltéréseket és a szükséges ellenőrzéseket. Ez a meglévő információ-visszakereső funkciókhoz képest új feldolgozási feladatot jelent.

A funkcionális követelmények között a PDF- és DOCX-állományok kezelése, a címke–érték párok felismerése, az adatbázissémához illesztés és a típushelyes normalizálás szerepelt. A megoldásnak meg kell őriznie az eredeti értékeket és dokumentumbeli előfordulásaikat, hogy az értelmezés később ellenőrizhető legyen. Többoldalas iratoknál különbséget kell tenni ugyanannak az eszköznek az ismételt leírása, a több különálló eszköz és az egymásnak ellentmondó adatok között.

Az elfogadható eredmény ezért több egy kitöltött adatbázissor előállításánál. A felhasználónak meg kell tudnia állapítani, melyik dokumentumrész támasztja alá az értéket, milyen átalakítás történt rajta, és miért kapcsolódik egy adott rekordhoz. Hiányos iratnál is megőrzendő a használható információ, de a hiányt nem szabad becsült adattal elfedni. Egy ismeretlen helyszín például nem azonos az üres adatbázisértékkel, és egyik sem engedélyezheti a nyilvántartott hely törlését. A követelmény tehát az értelmezés mellett annak ellenőrizhetősége is.

A rekordazonosítást mezőszintű összehasonlításnak és indokolt műveleti javaslatnak kell követnie. A dokumentumcsatolás, a rekordfrissítés és az új rekord létrehozása ebben a fejlesztési hatókörben javaslatot jelent. A nem funkcionális követelmények ezért az olvasási adatbázis-hozzáférésre, a visszakövethetőségre, a bizonytalanság látható kezelésére és a komponensek elkülönítésére összpontosultak. A nyelvi modell kimenete ellenőrizendő bemenet; közvetlenül nem jogosíthat fel adatváltoztatásra.

A feldolgozási korlátok szintén a követelményrendszerhez tartoznak. A fájlméret, az oldalszám, a nyelvi modellnek átadott szöveg és az adatbázisban vizsgált jelöltek mennyisége határolt. Ezek a korlátok a válaszidő és az erőforrásigény kezelhetőségét szolgálják, ugyanakkor hatással lehetnek az eredmény teljességére. Emiatt külön eredményként kell jelezni a nem feldolgozható bemenetet, az elégtelen azonosítóadatot és a hiányos keresést. Egy technikai hiba nem jelenhet meg sikeres, találat nélküli ellenőrzésként.

## 3.2 Az új modul architektúrájának tervezése

Az architektúra két szolgáltatási egységre épül: a dokumentumfeldolgozásra és a rekordegyeztetésre. Az első a fájl tartalmából séma szerint értelmezett mezőelőfordulásokat készít, a második ezekből keresési, összehasonlítási és javaslati eredményt állít elő. A külön indítható szakaszok lehetővé teszik, hogy a dokumentumelemzés adatbázis-lekérdezés nélkül elkészüljön, és egy későbbi kapcsolódási hiba ne tegye szükségessé az egész értelmezési folyamat megismétlését.

A tervezett adatfolyamot a 3.1. ábra foglalja össze. A Docling a szöveg és a dokumentumszerkezet feltárásához biztosít egységes bemenetet. Erre épül az általános mezőkinyerés, majd a kinyert címkék szemantikus megfeleltetése a célséma oszlopainak. A két nyelvi feladat szétválasztása elkerüli, hogy minden dokumentumtípushoz külön rögzített üzleti sablonra legyen szükség. A típusellenőrzés, az eszközök elkülönítése és a rekordegyeztetés már ellenőrizhető programszabályokra támaszkodik.

Egyszerű szövegkinyerő használatával kevesebb dokumentumszerkezeti adat állna rendelkezésre a táblázatok és a mezőelőfordulások ellenőrzéséhez. Rögzített sablonokkal pontos szabályok írhatók egy ismert űrlapra, de új elrendezéshez vagy eltérő mezőcímkékhez újabb kivételek szükségesek. A választott megoldás a dokumentumszerkezetet feltáró könyvtárra és a rugalmas nyelvi értelmezésre épít, az üzleti döntéseket pedig saját szabályrendszerben tartja. Ez tervezési mérlegelés; a megoldás nem állít általános teljesítményelőnyt valamennyi sablonalapú módszerrel szemben.

```mermaid
flowchart TB
    A["PDF / DOCX feltöltése"] --> B["Docling<br/>Szöveg, szerkezet és forrásadatok"]
    B --> C["LLM: mezőkinyerés<br/>majd szemantikus mezőmegfeleltetés"]
    C --> D["Normalizálás és validáció<br/>Eszközcsoportosítás"]
    D --> E["Jelöltkeresés<br/>és ellenőrzött rekordazonosítás"]
    DB[("PostgreSQL")] -->|"Séma, kulcsok és rekordok<br/>csak olvasás"| E
    E --> F["Mezőszintű összehasonlítás<br/>Szabályalapú javaslatkészítés"]
    F --> G["Streamlit<br/>Emberi ellenőrzés és export"]
```

*3.1. ábra: Az új modul adatfolyama és olvasási kapcsolata a PostgreSQL-adatbázissal. Saját szerkesztés a megvalósítás alapján.*

A kétlépcsős LLM-feldolgozás alternatívája egyetlen, közvetlenül leltári mezőket előállító kérés lenne. A különválasztás előnye, hogy először a dokumentum saját címkéi és értékei maradnak láthatók, és csak ezután történik a célsémához rendelés. Így megkülönböztethető egy kinyerési hiba egy hibás oszlopválasztástól, továbbá a nem megfeleltetett adat sem vész el. A második szakasz rövidebb, mezőszintű bemenetet kap, viszont már csak a kinyert bizonyítékokra támaszkodhat. A felosztás többlethívásokkal járhat, és önmagában nem szünteti meg a szemantikai tévedést. A két lépcső két logikai feladatot jelent, nem dokumentumonként pontosan két API-kérést.

A köztes adatmodellek a nyers értéket, a megfeleltetett mezőt, a forrásbizonyítékot és az ellenőrzési állapotot együtt hordozzák. A Pydantic használata az adatátadási szerződések szigorú ellenőrzését szolgálja. Az új ág újrahasznosítja a meglévő LLM-kommunikációt, sémakezelést és kapcsolati infrastruktúrát; a fizikai eszközök egyeztetéséhez azonban nincs szüksége Qdrantra vagy embeddingekre. A korábbi leltári mezőszerkezet megtartható, a tényleges kulcsfeltételeket pedig az egyeztetéskor kell ellenőrizni.

Az adatmodellben három külön szint jelenik meg: a dokumentum reprezentációja, a mezőelőfordulás és az eszközhöz rendelt egyeztetési eredmény. Az előfordulás nem egyszerű kulcs–érték pár, hanem forráshoz kapcsolt megfigyelés, ezért ugyanahhoz a célmezőhöz több példánya tartozhat. Az egyeztetés e megfigyelésekből készít keresésre alkalmas értékeket, a részletes eredményt azonban nem szűkíti egyetlen összevont sorra. Ez a felépítés lehetővé teszi a belső ellentmondások bemutatását és az eredeti adat későbbi ellenőrzését anélkül, hogy a normalizálás visszafordíthatatlanná válna.

## 3.3 A rekordegyeztetés és döntéstámogatás tervezési elvei

A rekordegyeztetés alapelve a fizikai példány és az eszköztípus megkülönböztetése. Az azonos modellnév vagy cikkszám több eszközhöz is tartozhat; a leltári szám elsődleges szerepét az egyedi példány azonosítása indokolja. A pontos szöveges találat mellett a tényleges adatbázis-egyediséget is igazolni kell. A szöveghasonlóság a jelöltek megtalálását és rangsorolását segítheti, de önmagában nem bizonyít rekordazonosságot.

A kizárólag pontos egyezést használó eljárás könnyen indokolható, de névelírás vagy hiányos megnevezés mellett kevés jelöltet adhat. A fuzzy összehasonlítás ezt kiegészítheti, az azonosító szabályait azonban nem helyettesítheti. Két, azonos nevű laptop külön leltári számmal két fizikai példány marad. Fordítva, az egyedi leltári szám ismételt megjelenése nem hoz létre új példányt. A tervezés ezért külön kezeli a jelöltkeresést, a rangsorolást és az azonosság elfogadását; a döntéshez mindhárom szakasz eredménye szükséges.

A determinisztikus pontozás választását az indokolja, hogy az eredmény mezőnként visszavezethető összehasonlításokra és konfigurált súlyokra. LLM-alapú vagy vektorhasonlóságra épülő azonossági döntésnél ugyanúgy külön kellene igazolni a kulcsegyezést és kizárni az azonosítók konfliktusát. A megvalósított egyeztetés ezért nem igényel újabb külső modellhívást: az értelmezett mezők után szabályokkal folytatódik. Ez nem teszi hibamentessé a bemenetet, de elválasztja a nyelvi értelmezés bizonytalanságát a döntési logikától.

Az azonosítás és a tartalmi megfelelőség külön döntés. Egy egyező leltári szám mellett eltérő helyszín lehet valós változás, míg egy ellentmondó modell vagy másik azonosító az összerendelés felülvizsgálatát igényli. Ugyancsak külön kezelendő a dokumentumon belüli ellentmondás: két eltérő adat közül a rendszer nem választhat önkényesen aktuális értéket. A hiányzó információ nem értelmezhető törlési szándékként.

A biztonságos döntéshez a keresés hatókörét is ismerni kell. Korlátozott vagy megszakadt keresés esetén a találat hiánya nem bizonyítja, hogy az eszköz nincs a nyilvántartásban. A javaslatoknak ezért a rekordkapcsolat mellett a forrásadatok érvényességét és a keresés teljességét is figyelembe kell venniük. Az emberi felülvizsgálat a bizonytalan helyzetek tisztázásának része; a jelenlegi hatókör nem terjed ki tartós jóváhagyási és adatbázis-mentési folyamatra.

# 4 Az új modul megvalósítása

## 4.1 Dokumentumfeldolgozás és strukturált adatkinyerés

A megvalósításban a dokumentumfeldolgozást az `app/document_processing`, a rekordegyeztetést az `app/record_matching` csomag fogja össze. A két szolgáltatás közötti határt a `ProcessingResult` adatmodell adja, amely a parsereredményt, a kinyert és megfeleltetett mezőket, valamint a validációs jelzéseket tartalmazza. Az egyeztetés külön eredménye a rekordjelölteket, a mezőösszehasonlításokat, a keresési metaadatokat és a javaslatokat őrzi meg. A modellek szigorú típusellenőrzést alkalmaznak, és tiltják a nem deklarált mezőket.

A Docling-adapter a feltöltött fájl bájtjait dolgozza fel. Csak PDF és DOCX fogadható el; az alapkorlát 25 MiB és 200 oldal. PDF esetén a konverzió Markdown-szöveget, oldalankénti tartalmat és rendelkezésre álló parsercellákat biztosít. A képi elemek alá sorolt, már felismert szövegek bejárása megakadályozza, hogy egy adatlaprészlet pusztán az elrendezési besorolás miatt kimaradjon. DOCX-nél a feldolgozás nem állít elő fizikai oldaltérképet, ezért nem rendel feltételezett oldalszámokat a mezőkhöz.

A mezőkinyerés PDF-nél oldalanként, hosszabb tartalom esetén átfedő szövegrészleteken történik. A modell eredeti címkét, szöveges értéket és forrásidézetet ad vissza, szükség esetén helyi kontextussal. A válasz JSON-szerkezetét Pydantic ellenőrzi; hibás szerkezetnél legfeljebb egy javító kérés következik. Ez formai ellenőrzés, ezért a modell által megadott állítások helyességét külön forrásvizsgálatnak kell követnie.

A darabolás alapbeállítása 12 000 karakteres részlet és 500 karakteres átfedés. A program lehetőség szerint bekezdéshatáron vág, hogy egy összetartozó adatblokk ne szakadjon meg szükségtelenül. Az oldalazonosító külön metaadatként halad tovább, nem a modellnek kell azt a szövegből kitalálnia. A kimenet mezőlista, amelyben a dokumentumtípus csak leíró adat; nem választ ki automatikusan külön üzleti feldolgozót. A javító LLM-kérés a hibás válaszhoz sémát és validációs hibaleírást kap. Ha az új válasz sem felel meg, a feldolgozás hibával zárul.

A forráskötés az idézetet a tényleges bemenetben keresi meg, a szóközeltéréseket megengedve, de a tokenhatárokat megtartva. Így egy rövid szám nem kap bizonyítékot pusztán azért, mert hosszabb összeg részeként előfordul. Oldalszám, szövegpozíció, táblázatcella vagy befoglaló téglalap csak igazolható forrásadatból származhat; az LLM által kitalált koordináta és felismerési pontszám nem fogadható el. Az idézet jelenléte ugyanakkor nem bizonyítja a címke és az érték szemantikai kapcsolatát.

A forrásvizsgálat először a feldolgozott részlethez köti az idézetet és a helyi kontextust, majd a teljes oldalon azonosítja ezek előfordulásait. Az egyértelmű parsercella-találatból geometriai hely és felismerési mód is átvehető. Több lehetséges forráshely esetén a program nem választ önkényesen koordinátát. A mező szöveges bizonyítéka és a geometriai bizonyíték így különböző erősségű lehet. Később az egyeztetés előkészítése azt is ellenőrzi, hogy az eredeti mezőérték megtalálható-e az idézetben. A nyilvántartásban szereplő érték egyik ellenőrzés során sem szolgál a dokumentumbeli hiány kipótlására.

A szemantikus mezőmegfeleltetés már a kinyert mezőlistát és a fájlalapú célsémát kapja bemenetként. Minden bemeneti indexhez pontosan egy célmezőt vagy megfeleltetés nélküli eredményt kell visszaadnia. Az ismert magyar és angol címkék ellenőrzött aliasai elsőbbséget kapnak a modell besorolásával szemben. A sorozatszám és a Service Tag nem válik automatikusan leltári számmá; a sémába nem illeszthető adatok külön megmaradnak.

A második LLM-szakasz alapértelmezetten legfeljebb 80 mezőt kap egy kötegben. Bemenetében az index, az eredeti címke és érték, az idézet és az oldal mellett az engedélyezett céloszlopok típusa és leírása szerepel. Teljes dokumentumszöveget ebben a lépésben már nem küld a program. A válasz csak hozzárendelést adhat: a nyers értéket és a bizonyítékot az alkalmazás az eredeti mezőobjektumból másolja tovább. Kimaradó vagy ismételt index és nem létező céloszlop esetén a megfeleltetés nem fogadható el. A kimenet így továbbra is ellenőrizhető eredetű mezőlista.

A nyilvántartott értéket a `value_origin` különíti el a számítási műveletből származó adattól. A számításként jelölt tagok megőrződnek, de nem kerülnek leltári mezőként megfeleltetésre. Egy kivonás mínuszjele ezért nem kezelendő automatikusan negatív értékcsökkenésként. A besorolás továbbra is az LLM értelmezésére épül, nem általános képletértő algoritmusra.

Például az „Értékcsökkenés: 171 306 Ft” nyilvántartott mező, míg a „326 000 − 171 306 = 154 694” ellenőrző számításban ugyanaz a szám kivonandó tag. A két előfordulás megőrizhető, de csak az első szolgálhat közvetlenül értékcsökkenési mezőként. Ha a dokumentum ténylegesen negatív nyilvántartott összeget közöl, annak előjelét a következő feldolgozási szakasz is megtartja.

## 4.2 Adatnormalizálás, validáció és dokumentumszerkezet kezelése

A normalizálás minden mezőelőforduláshoz külön összehasonlítható értéket és állapotot rendel, az eredeti szöveg megőrzésével. Egy hibás előfordulás így nem teszi automatikusan érvénytelenné ugyanannak a mezőnek valamennyi említését. A hiányzó, a kifejezetten ismeretlen, az érvénytelen és az értelmezhetetlen érték elkülönül; a numerikus nulla érvényes adat marad. Az egyeztetés előkészítése ismét ellenőrzi, hogy a normalizált adat levezethető-e a nyers értékből.

A pénzügyi normalizáló a különálló, záró `Ft` vagy `HUF` jelölést eltávolítja, majd szigorúan ellenőrzi a számjegycsoportokat. A normál, nem törhető és keskeny nem törhető szóköz egységesen kezelhető, de a hibás tagolás nem javul meg önkényesen. A `326 000 Ft` értelmezhető, a kétértelmű `1,234` alak viszont nem kap feltételezett ezres- vagy tizedesjelentést. A számfeldolgozás `Decimal` típust használ; egész oszlophoz csak egész érték rendelhető. A valóban negatív, nyilvántartott összeg előjele megmarad, abszolútérték-képzés nincs.

A dátumkezelés ismert formátumokat, köztük az ISO- és a ponttal tagolt magyar alakot fogadja el, majd ISO-dátumot állít elő. Érvénytelen naptári dátumot nem korrigál becsléssel. A pénznem külön normalizált mező. Ha a beszerzési érték, az értékcsökkenés és a jelenlegi érték egyaránt használható, a csoportonkénti előkészítés ellenőrzi a kivonási összefüggést. Ennek sérülése figyelmeztetés; a rendszer nem számolja át vagy pótolja az adatokat.

A típushelyesség és a bizonyíték minősége két külön ellenőrzési szempont. Egy szabályosan értelmezett egész szám is lehet bizonytalan OCR-eredmény, míg egy jól olvasható idézet tartalmazhat értelmezhetetlen dátumot. A 4.1. táblázat az elkülönítés néhány következményét mutatja. A normalizálás kimenete ezért az érték mellett állapotot és indoklást is tartalmaz, az előfordulás pedig külön őrzi a kinyerési bizonytalanságot.

| Bemenet vagy helyzet | Kezelés | Következmény |
|---|---|---|
| `326 000 Ft` pénzügyi mező | Érvényes csoportosítás, összehasonlítható szám | A pénznemet még külön ellenőrizni kell. |
| `32 60 Ft` | Hibás számjegycsoportosítás | Nem használható igazolt mezőértékként. |
| `0` numerikus mező | Érvényes nulla | Nem helyettesíthető hiányjelzéssel. |
| „ismeretlen” | Kifejezetten ismeretlen érték | Nincs kikövetkeztetett pótlás. |
| Eltérő, OCR-rel olvasott adat | Bizonytalan összehasonlítás | Az eredeti kép ellenőrzése szükséges. |

*4.1. táblázat: A típusellenőrzés és a bizonytalanságkezelés néhány szabálya. Saját szerkesztés a megvalósítás alapján.*

A dokumentumszerkezet kezelésének alapegysége a mezőelőfordulás. Az átfedő szövegrészletekből ismételten kinyert azonos megfigyelés kiszűrhető, de a különböző oldalakon ismétlődő adat megmarad. Az elkülönítésben az oldal, a forrásszövegbeli hely, a címke, az érték, az idézet és a kontextus is részt vesz. Ez megőrzi a visszakövethetőséget anélkül, hogy egy többoldalas eszközadatlapot több fizikai eszközzé alakítana.

Az eszközcsoportosítás a használható, nem bizonytalanként jelölt leltári számokra épül. Egyetlen különböző azonosító ismétlései egy csoporthoz tartoznak. Több azonosítónál a mezőket ellenőrzött helyi kontextus, egyértelmű táblázatsor vagy egyetlen eszközhöz köthető oldal alapján rendeli csoporthoz a program. A puszta szövegbeli közelség nem elegendő. A nem hozzárendelhető előfordulások külön láthatók maradnak, és emberi tisztázást igényelnek.

Egy ötoldalas adatlap minden oldalán megismételt `L-00001` ezért ugyanannak a csoportnak a horgonya. Az ismétlődő helyszín vagy pénzügyi mező továbbra is több ellenőrizhető előfordulásként szerepel. Ha viszont két különböző leltári számhoz tartozó táblázatsor jelenik meg, a sorhoz egyértelműen kötött mezők külön csoportokba kerülnek. A közös fejlécben szereplő helyszín hozzárendelése nem történhet pusztán abból, hogy melyik eszköz van közelebb a szövegben. Ez megakadályozza, hogy a hiányos szerkezetértelmezés észrevétlenül összekeverje két eszköz adatait.

A biztonságosan elkülönített eszközök saját egyeztetési eredményt kapnak; a dokumentumszintű állapot ilyenkor `MULTIPLE_ASSETS`. A táblázatos védelem megkülönbözteti a mező–érték űrlapot a valódi eszközsortáblától. Egy tulajdonságlista több sora önmagában nem több eszköz, de közös fizikai azonosító nélkül azonos modellű sorok sem vonhatók össze automatikusan.

Csoporton belül az eltérő normalizált értékek belső konfliktust képeznek. A program nem választ többségi vagy utolsóként olvasott adatot, és a konfliktusos mezőt kizárja a keresési értékek közül. Egy ellentmondó azonosító megállíthatja a keresést, míg két helyszín mellett a használható leltári szám még lehetővé teheti az ellenőrizendő rekord meghatározását. A dokumentum belső ellentmondása így elkülönül a nyilvántartástól való igazolt eltéréstől.

A csoportosítás kimenete csoportonkénti mezőhalmaz és a hozzárendeletlen előfordulások listája. Az előkészítés az érvényesnek normalizált, nem bizonytalanként jelölt és nem konfliktusos értékekből állítja össze a keresési szótárat. A hiányzó forrásidézet figyelmeztetést okoz: a jelöltkeresés lehetséges maradhat, de az adat nem alapozhat meg igazolt eltérést vagy biztonságos frissítési javaslatot. Az azonosnak normalizált ismétlések egy keresési értéket adnak, eredeti előfordulásaik megmaradnak. A hibásan megadott azonosító nem kerülhető meg másik mezőre váltással. A hozzárendeletlen adatok a csoporteredményeket is emberi felülvizsgálathoz kötik.

## 4.3 Rekordegyeztetés és eltérésfelismerés

A PostgreSQL-jelöltkeresés saját, csak olvasást engedélyező `REPEATABLE READ` tranzakcióban fut. Egy eszközcsoport keresési szakaszai azonos adatbázis-pillanatképet látnak. A lekérdezések kötött paramétereket és engedélyezett SQL-azonosítókat használnak; kapcsolat-, végrehajtási és zárolási időkorlát védi a feldolgozást. A repository a tényleges oszlopokat és egyediségi megszorításokat is ellenőrzi, ezért a konfigurált célséma nem helyettesíti az adatbázis vizsgálatát.

A keresés bemenete az előkészített mezőértékek szótára, a várt oszloptípusok és a keresési korlátok. SQL-t ezen az ágon nem nyelvi modell állít elő. Az egyediségvizsgálat csak érvényes, használható, nem részleges és nem kifejezésalapú egyedi indexet fogad el. A rekordhoz rendelt stabil azonosító egy ellenőrzött kulcs értékeiből készül; a találati lista sorszáma nem helyettesíti ezt. A kimenet a rekordok mellett a sémavizsgálatot, az egyes keresési lépéseket és a teljességre vonatkozó információt is tartalmazza.

Elsőként pontos leltáriszám-keresés történik. Egyetlen, igazoltan egyedi találat lezárhatja a keresést akkor is, ha a dokumentum más mezője ellentmond a rekordnak. Az elsődleges találat megőrzése ilyenkor lehetővé teszi a konfliktus konkrét bemutatását. Ha ez nem ad igazolt azonosságot, cikkszám szerinti, megfelelő kulcsfeltételek mellett cikkszám–alszám szerinti keresés, majd névalapú jelöltkeresés következhet.

A keresés alapértelmezett korlátja 100 jelölt és 1000 soros táblavizsgálat. A program egy további jelzősorral észleli a korlát túllépését, a korlátozott lekérdezések pedig már a `LIMIT` előtt figyelembe veszik a relevanciát. Nagyobb táblán szűrt keresés készül, amely nem bizonyít teljes adatbázisbeli hiányt. A csonkolás és az időtúllépés külön metaadatként jelenik meg, és `SEARCH_INCOMPLETE` döntést eredményezhet.

A jelöltértékelés a leltári szám, cikkszám, alszám, név, helyszín és aktiválási dátum súlyozott összevetésére épül. Alapképlete:

\[
S = \frac{\sum_{i \in A} w_i s_i}{\sum_{i \in A} w_i},
\]

ahol az aktív, dokumentumban rendelkezésre álló mezők halmaza $A$, a súly $w_i$, a mezőhasonlóság $s_i$. A dokumentumból hiányzó mező kimarad a nevezőből, a rekordoldali hiány viszont csökkenti az egyezést. A névhasonlóságot a RapidFuzz teljes szöveges és szósorrendet rendező összehasonlításának maximuma adja. Az azonosítókban nincs kisbetűsítés vagy `O`–`0` helyettesítés; az eltérő modellszám külön konfliktusvizsgálat tárgya.

A súlyozást kulcsellenőrzés és konfliktusvétó egészíti ki. Magas névhasonlóságból nem keletkezhet igazolt egyedi rekordazonosság. A valószínű egyezés alapküszöbe 0,72; a vezető elfogadható jelöltek legfeljebb 0,05 pontnyi különbsége kétértelműséget jelezhet. A pontszám rangsorolási eszköz, nem kalibrált valószínűség. Az `identified_record` külön megőrizheti az elsődleges azonosítóval megtalált rekordot akkor is, amikor konfliktus miatt nincs elfogadott `matched_record`.

A leltári szám súlya alapértelmezetten 0,5, a cikkszámé 0,4, a névé 0,3; az alszám, a helyszín és az aktiválási dátum egyenként 0,1 súlyú. Ezek relatív súlyok, összegüknek nem kell egynek lennie. Igazolt kulcsegyezésnél a pontszám 1 lehet, de az ellentmondó azonosító továbbra is elfogadási vétó. Igazolatlan azonosságnál a pontszám a 0,95-ös exact küszöb alatt marad. Például a „Dell Latitude 5540” és „Dell Latitude 5550” szöveg hasonlósága nem írhatja felül az eltérő modellszámot; a technikai konfliktus legfeljebb 0,4-re korlátozza az értéket.

A döntési szabályok sorrendje is lényeges. A több rekordhoz tartozó leltári szám kétértelműséget, a pontos leltáriszám-találat melletti kritikus ellentmondás konfliktust jelez. Ezt követi a keresési teljesség ellenőrzése; hiányos keresésből nem születhet biztos negatív eredmény. A fennmaradó jelöltek közül a konfliktusosak nem fogadhatók el, a közeli pontszámok pedig emberi döntést igényelnek. Az `exact_only` stratégia azonosítóegyezésekre korlátozza az elfogadást; a `hybrid` stratégia itt a pontos és fuzzy egyeztetés kombinációja, nem a korábbi SQL/RAG kérdéskezelési útvonal.

A mezőösszehasonlítás minden előfordulásnál megőrzi a nyers és normalizált dokumentumértéket, az adatbázisértéket és a bizonyítékot. Az egyezés és eltérés mellett külön jelzi a belső konfliktust, a bizonytalan vagy nem összehasonlítható adatot. Pénzügyi értékekhez igazoltan azonos pénznem szükséges; a hiány és az adatbázis `NULL` értéke nem jelent automatikusan változást.

OCR-bemenetnél a hiányzó vagy 0,95 alatti natív felismerési pontszám bizonytalanságot jelez. A magasabb érték sem igazolja önmagában a helyességet: az adatbázistól eltérő OCR-adat az eredeti kép ellenőrzéséig `UNCERTAIN`, nem bizonyított mezőeltérés. A felismert szöveget a rendszer nem írja át a nyilvántartásban várt értékre. A bizonytalan adat így megőrizhető anélkül, hogy igazolatlan frissítési alap lenne.

Az összehasonlítás ezért előbb a mező állapotát és bizonyítékát vizsgálja, és csak utána az értékegyezést. Belső konfliktus vagy érvénytelen adat mellett a numerikus különbség önmagában nem frissítési alap. Ha három külön oldalon ugyanaz az igazolt helyszín tér el a rekordétól, három előfordulási eltérés, de egyetlen érintett mező keletkezik. A kimenet e két számlálót külön tartja, és az eltérésekhez megtartja a céljelöltet, a dokumentumoldalt és az eredeti értéket. Ez közvetlenül felhasználható a javaslat indoklásában.

## 4.4 Javaslatkészítés és integráció

A szabályalapú javaslatkészítés az egyeztetés eredményét a validációval és a forrásbizonyítékokkal együtt értékeli. Igazolt, konfliktusmentes rekordazonosság és megfelelő mezőadatok mellett dokumentumcsatolás javasolható. Bizonyított eltéréshez rekordfrissítési javaslat társulhat, az érintett értékekkel és előfordulásokkal. Nem igazolt célrekord esetén a lehetséges frissítés csak az azonosság előzetes tisztázására vonatkozó korlátozással jelenhet meg.

Új rekord javaslatához teljes, nem csonkolt keresés, használható név és azonosító, valamint a lehetséges duplikáció kizárása szükséges. Érvénytelen adat, belső konfliktus vagy bizonytalan kinyerés emberi ellenőrzést vált ki. Minden javaslat `executable` mezője kötelezően hamis: az alkalmazás nem hajt végre PostgreSQL-frissítést, tartós dokumentumcsatolást vagy jóváhagyást követő mentést.

A javaslatok nem feltétlenül kizáró alternatívák. Egy igazolt eszközhöz a dokumentum csatolása javasolható akkor is, ha valamely érvényes mező eltér; ekkor külön frissítési és ellenőrzési javaslat is készülhet. A frissítés az érintett mezőket és a hozzájuk tartozó előfordulásokat sorolja fel, pénzügyi és azonosítómezőknél külön korlátozással. Bizonytalan célrekordhoz stabil rekordhivatkozás helyett csak megjelenítési jelölt tartozhat. A javaslat így nem puszta műveletnév, hanem indoklással, bizonyítékkal és felülvizsgálati feltétellel ellátott döntéstámogató eredmény.

A Streamlit felületen az `Analyze document` a dokumentumértelmezést, az „Egyeztetés az adatbázissal” gomb a már elkészült adatok összevetését indítja. Az eredmények a munkamenetben maradnak; új fájl vagy új elemzés érvényteleníti a korábbi egyeztetést. A feldolgozás szinkron módon történik. A nézet megjeleníti a mezőket, figyelmeztetéseket, eszközcsoportokat, jelölteket és javaslatokat. Külön számlálja az eltérő előfordulásokat és az egyedi csoport–mező eltéréseket, így az ismétlés nem növeli indokolatlanul a különböző mezőhibák számát. A CSV-export ugyanezekből az eredményobjektumokból készül.

Az állapotkezelés megakadályozza, hogy egy új dokumentum mellett a korábbi fájlhoz tartozó egyeztetés maradjon látható. Az egyeztetés újbóli indítása viszont megőrzi a dokumentumelemzést, ezért nem vált ki újabb mezőkinyerési és megfeleltetési LLM-hívásokat. A felület a nem megfeleltetett mezőket és a validációs hibákat is megmutatja; a részletes nézetből a forrásszöveg ellenőrizhető. Az export a megjelenített eredmény adatmodelljére épül, és védi a CSV-cellákat a táblázatkezelő által képletként értelmezhető kezdetektől. A munkamenetben tárolás nem tartós feldolgozási nyilvántartás.

A bővítés önálló elemzési ágként kapcsolódik a korábbi alkalmazáshoz, a meglévő kérdezési és tudástárfeltöltési funkciók mellett. A megoldás korlátja marad az LLM és az OCR tévedése, az azonosító nélküli összetett dokumentumok bizonytalan csoportosítása és a korlátozott keresés hiányos hatóköre. A modul ezek feloldását nem garantálja; az értelmezhető eredmény és a fennmaradó bizonytalanság együttes bemutatásával támogatja a felhasználói döntést.
