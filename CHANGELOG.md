# Changelog

Všechny významné změny v tomto projektu budou zdokumentovány v tomto souboru.

Formát je založen na [Keep a Changelog](https://keepachangelog.com/cs/1.0.0/),
a tento projekt dodržuje [Semantic Versioning](https://semver.org/lang/cs/).

## [Unreleased]

### Security
- **Snyk: dočasná ignorace nálezů acl/attr v base image** (30.11.2026)
  - Nový `.snyk` ignoruje na 90 dní (do 28.02.2027) CVE-2026-54369, CVE-2026-54370 (`libacl1`) a CVE-2026-54371 (`libattr1`) z `python:3.14-slim`. Debian 13 je vede jako `no-dsa` – oprava (acl 2.4.0, attr 2.6.0) je jen ve forky/sid a do trixie přijde až point releasem, takže v image ji zatím nainstalovat nejde. Knihovny odebrat nejde, závisí na nich coreutils, tar, sed a passwd
  - Ignorace je bezpečná, protože zranitelné cesty v kontejneru nic nevolá: nástroje `getfacl`/`setfacl`/`chacl`/`getfattr`/`setfattr` v image nejsou a Python s knihovnami nelinkuje. Vypršení je schválně krátké, aby se nález znovu ukázal a po vydání opravy stačil build s `--pull`
  - Návrh Snyku přejít na `python:3.16-rc-alpine` jsme nepřijali: jde o předběžnou verzi Pythonu a projekt Alpine opustil kvůli kompilaci závislostí a vykreslování PDF. Nižší počet nálezů u Alpine je hlavně jiným způsobem evidence

### Added
- **Potvrzení příjemky hlídá cenu řádově mimo obvyklou** (09.11.2026)
  - Potvrzovací stránka porovná cenu každé položky s **mediánem potvrzených nákupů** suroviny ve stejné jídelně (aspoň 3 příjemky, jedna příjemka = jeden vzorek, jen ceny ve stejné skladové jednotce – kvůli tomu si položka příjemky nově pamatuje skladovou jednotku, za kterou je cena). Cena 10× vyšší nebo nižší se ukáže v červeném rámečku s obvyklou cenou a příjemka jde potvrdit až po zaškrtnutí, že je cena ověřená na dokladu
  - Důvod: analýza sezóny 2026 našla 7 řádků s řádově chybnou cenou (banán, nektarinky a jablka po 1 241–2 480 Kč/kg na jedné příjemce, toaletní papír za 3 238 Kč za balení, bramborové těsto za 865 Kč/kg). Dohromady nafoukly hodnotu příjmu o ~2,36 mil. Kč, propsaly se do skladových karet a odtud do všech výdejek ovoce v červenci a srpnu. Ruční příjemky do té doby žádnou kontrolou ceny nešly, upozornění na odchylku měl jen import z fotky
  - Srovnává se s mediánem, ne s poslední cenou: po jedné chybně potvrzené příjemce by poslední cena byla sama chybná a další řádová chyba by prošla. Kontrola neblokuje natvrdo, protože cena může být opravdu jiná (kartón místo kusu). Hlídá ji přímo `GoodsReceipt.confirm()`, ne jen view, a stav i položky čte pod zámkem – dva souběžné potvrzovací požadavky tak už nenaskladní příjemku dvakrát a cenu nejde mezi kontrolou a naskladněním změnit z jiného okna. Cizí jídelny se do mediánu nepočítají, aby potvrzovací stránka neprozradila jejich cenovou hladinu
- **Synonyma surovin jako globální aliasy** (13.10.2026)
  - Synonymum je alias bez dodavatele: další jméno suroviny, které platí pro všechny. Je to **jeden model, jeden formulář a jeden seznam** jako u aliasů, takže se upravuje stejně. Na stránce aliasů přibylo tlačítko *Přidat synonymum* (a předvyplnění suroviny z jejího seznamu) a štítek *synonymum* v seznamu
  - Nově se název synonyma započítává i do **fuzzy hledání**: synonymum `zemáky` u suroviny Brambory dotáhne `ZEMÁKY RANÉ PRAKTIK 1*5KG`, ne jen přesný název. Bez toho by globální alias fungoval jen na celý název a dlouhé názvy z dokladů by nezabíraly
  - Slovník `SYNONYMS` v kódu (`VEPŘ.` → vepřová, `Cheddar` → čedar) zůstává: je to normalizace zkratek na úrovni slov, při které se mění klíče, takže ho uživatelsky editovat nejde bez přepočtu uložených klíčů
- **Správa aliasů dodavatelských názvů v aplikaci** (13.10.2026)
  - Nová stránka **Aliasy dodavatelských názvů** (menu Sklady, a tlačítko s řetízkem a počtem u každé suroviny v seznamu surovin): seznam s hledáním podle názvu, kódu a suroviny, filtr podle dodavatele, aliasů **bez kódu** a nezbožních řádků. Alias jde přidat, opravit i smazat; dřív to šlo jen v administraci
  - Důvod: špatně naučený alias se opakuje při každém dalším importu a nikdo ho nenajde. V datech se `Chléb konz. BK Rohlik` → Rohlík trefil u čtyř položek, než se na něj přišlo
  - Formulář hlídá unikátnost názvu u dodavatele jako chybu u pole (ne chybu serveru), bere desetinnou čárku v přepočtu a nedovolí nezbožní alias se surovinou ani alias bez suroviny. `raw_key` a `core_key` počítá model z názvu, takže se nemohou rozejít
  - Aliasy jsou sdílené napříč jídelnami (dodavatel a surovina jsou globální katalogy), zápis blokuje `ReadOnlyUserMiddleware` pro uživatele jen ke čtení
- **Upozornění na dny bez výdejky a na jídla ve dvou jídelnících** (13.10.2026)
  - Položky výdejek vznikají s výrobním příkazem, ale doklad (a blokace) až při generování za zvolený rozsah dnů. Den, který nikdo nevybral, zůstal bez dokladu a upozornění na nezavřené výdejky ho nevidělo, protože hledá jen položky v dokladech. V produkční kopii visely 3 příkazy (30 položek) na Růžené
  - Úvodní stránka teď ukáže pruh **Dny bez výdejky** a rozliší **duplicitu** (totéž jídlo včetně receptu má výdejku v jiném jídelníčku, správně se smaže), **částečně vydané jídlo** (generátor ho přeskakuje, položka se doplní do stávající výdejky) a **chybějící výdejku** (správně se vytvoří). Respektuje jídelny uživatele; náhrady ze záměn se nepočítají, stejně jako v generátoru. Hledá jen posledních 180 dní, aby úvodní stránku nezdržoval starý odpad
  - Příčina byla ve výměnné sobotě: starý turnus končí sobotou, nový jí začíná a stejné jídlo je v obou jídelnících (v datech 6 takových dvojic, 5 v sobotu). Detail jídelníčku a import ze šablony proto upozorní, že stejná jídelna, den a typ jídla je už v jiném jídelníčku; stejný recept označí jako téměř jistou chybu, jiný recept jako možný záměr (dvě skupiny najednou)
  - Nic se nemaže ani nevytváří samo: smazáním duplicity nebo vytvořením výdejky rozhoduje člověk, který ví, jestli se vařilo
- **Kód položky u dodavatele se ukládá a používá při párování** (12.10.2026)
  - Alias (`SupplierItemAlias`) si pamatuje kód z dokladu (OCR `kod`, `itemId` z Bidfood XML, EAN z CSV). Nová vrstva `alias_code` pozná zboží podle kódu u daného dodavatele i tehdy, když dodavatel změnil jeho název; předvyplňuje se bez dotazu a má přednost před názvem
  - Kód, který u jednoho dodavatele vede na různé suroviny (dodavatel ho použil znovu), se nepředvyplní a rozhodne člověk. Prázdný kód dřív uložený kód nepřepíše
  - Existující aliasy kód nemají, doplní se postupně při dalších importech. Proto zatím nejde změřit přínos přes `replay_matching`: u historických dokladů se kód neukládal
- **Čištění názvů z dokladů a slovník zkratek** (12.10.2026)
  - `core_name()` odstraňuje čárový kód (`GTIN: 8594…`, oddělovač `_`), balení zapsané hvězdičkou (`4*500G`, `1*2,25 KG`), samostatné jednotky a obaly `folie`, `doza`. Dřív z `BEZLEPKO.CHLEBY KRÁJENÉ 4*500G` zůstalo `4 500g` v jednom kuse a číselné pravidlo ho nepoznalo
  - Nový slovník `SYNONYMS` v `naming.py` sjednocuje zkratky a zápisy téhož slova (`VEPŘ.` → vepřová, `Cheddar` → čedar, `Džem` → marmeláda). Aplikuje se i na názvy surovin v systému, takže obě strany porovnání mají stejný tvar
  - Migrace `inventory/0029` přepočítá uložený `core_key` u existujících aliasů, jinak by se staré aliasy s kódem nebo balením v názvu přestaly trefovat. Mění jen odvozený sloupec
  - Změřeno `replay_matching` (323 položek): nepoznáno 25 % → 15 %, automaticky předvyplněno 37 % → 39 % (97 % správně), fuzzy návrh 90 % → 89 % správně. Slovník je vyladěný na stejném vzorku, takže skutečný přínos bude o něco menší
  - Vyzkoušené a zamítnuté: zahazovat zkratku země jen na konci názvu (`ZEL.POD SVÍČ.` by zůstalo celé) měření zhoršilo (fuzzy 89 → 86 %, nepoznáno 49 → 52)
- **Změření párování názvů z dokladů: příkaz `replay_matching`** (12.10.2026)
  - Zpětně přehraje položky potvrzených příjemek (s názvem z dokladu) přes `IngredientResolver` se stavem aliasů **před** daným dokladem a porovná odpověď se surovinou, kterou člověk potvrdil. Jen čte, nic nezapisuje. Volby `--supplier` a `--json`
  - Proč: než se začne vylepšovat porovnávání názvů (rapidfuzz, synonyma, embedding), je potřeba vědět, kde dnes systém selhává. Dnešní aliasy by použít nešlo, každá položka by si odpověděla sama, protože alias z ní vznikl
  - První měření (323 položek na 57 dokladech): 37 % řádků se předvyplní automaticky a z toho 97 % správně; fuzzy návrh trefí 90 %; 25 % řádků systém nepozná vůbec (zkratky `BK`, `DV`, `ARO`, kódy GTIN, balení `1*5KG`, překlepy)
  - Z `IngredientResolver` se vyčlenila metoda `_alias_source()`, aby šel zdroj aliasů vyměnit bez kopírování logiky vrstev. Chování párování se nemění
- **Uložení jídelníčku jako šablony** (12.10.2026)
  - Na detailu jídelníčku přibylo tlačítko **Uložit jako šablonu**. Funguje pro jídelníček vytvořený ručně i pro už uvařený; dřív šlo šablonu založit jen z XML nebo ve vizuálním editoru od nuly. Před uložením stránka ukáže, kolik jídel a dnů se přenese a co se vynechá
  - Přenáší se jen rozvržení (den, recept, typ jídla). Počty porcí, koeficienty variant, úpravy surovin a prodejní DPH se nepřenášejí — patří ke konkrétní skupině a nastavují se při použití šablony
  - U zaměněného jídla se do šablony uloží **náhrada**, tedy to, co se skutečně vařilo
  - Polévka a druhá večeře se **vynechávají**: jsou to technické karty s pseudo-receptem („Polévka", „Výdej") a formát šablony je nezná — `MEAL_TYPE_MAPPING` by je při zpětném čtení tiše změnil na oběd
  - Jídla v dni jsou v pořadí snídaně → večeře (ne abecedně, což by dalo večeři před oběd)
  - Zachovává se **celý rozsah jídelníčku**, i prázdné dny na konci. Průvodce importu odvozuje konec z nejvyššího posunu dne, takže bez nich by se jídelníček zkrátil; v produkční kopii by se tak zkrátily 4 z 39 jídelníčků, dva o 6–7 dní
  - Jídlo, které nejde přenést (recept bez kódu, typ jídla, který formát nezná), se **odmítne**, místo aby se potichu vynechalo nebo změnilo na oběd. Příliš dlouhý název vrátí chybu ve formuláři místo chyby serveru
  - Stránka upozorňuje, že šablony jsou společné pro všechny jídelny
  - XML se neskládá ručně, ale stejným zápisem harmonogramu jako vizuální editor, který výsledek ověří parserem importu. Kulatý test prožene šablonu skutečným průvodcem importu a porovnává strukturu
  - Ověřeno na všech 39 jídelnících v produkční kopii: všechny se převedou, 1 271 jídel, 0 varování parseru; vynecháno 34 zaměněných originálů a 114 technických karet

### Fixed
- **Příjemka naskladňuje každou položku do jejího skladu** (9.11.2026)
  - Formulář příjemky i importy (fotka, Bidfood XML, CSV) nechají u položky zvolit jiný sklad než výchozí, ale `GoodsReceipt.confirm()` to ignorovalo a všechno přičetlo do skladu z hlavičky. V produkční kopii z 9. 11. 2026 takhle skončilo 91 položek v jiném skladu, než bylo zvoleno, z toho 67 položek bufetu Růžená za 42 tis. Kč v kuchyni Růžená. Bufet pak měl na kartách méně, než skutečně přijal, kuchyně víc
  - Potvrzení teď zamyká a navyšuje karty podle dvojice (surovina, sklad položky). Položky řadí podle (surovina, sklad), aby dvě příjemky zakládaly nové karty ve stejném pořadí a nezasekly se
  - Řádky skladů položek se v potvrzení zamykají a `is_locked` se čte až pod zámkem – stejný zámek bere zahájení inventury. Bez toho mohla inventura snapshotnout stav těsně před naskladněním a jejím dokončením by se příjem přepsal
  - Oprávnění ke skladům položek ověřuje `confirm(user=…)` nad zamčenými položkami, ne view mimo transakci. Importy (fotka, Bidfood, CSV) přijmou jen sklad jídelny uživatele; hlášky cizí sklady nejmenují
  - Detail, seznam, úprava i potvrzení příjemky jsou vidět jen tomu, komu patří sklad hlavičky **i všech položek** – stránky vypisují sklady položek a jinak by prozradily cizí sklady. Filtr podle skladu v seznamu najde příjemku i podle skladu položky
  - Úprava položek a srovnání jednotek běží pod zámkem hlavičky (`GoodsReceipt.lock_draft()`), takže úprava souběžná s potvrzením už nemůže potvrzené příjemce změnit sklad nebo množství
  - Záloha ukládá u položky i jídelnu skladu; dřív se po obnově položka se skladem jiné jídelny přiřadila skladu stejného názvu v jídelně hlavičky. Starší zálohy bez jídelny u položky se čtou jako dřív
  - Detail a potvrzovací stránka příjemky ukazují sklad u každé položky, v adminu se položky filtrují podle svého skladu. Historická data se neopravují, jen kód
  - Testy `test/test_receipt_item_warehouse.py`, `test/test_receipt_item_warehouse_concurrency.py`
- **Nečíselný filtr v adrese už neshodí stránku na HTTP 500** (6.11.2026)
  - Lokální ZAP test našel, že např. `/inventory/goods-receipts/?warehouse=x` skončilo `ValueError: Field 'id' expected a number` a chybou serveru. Týkalo se filtrů podle skladu, dodavatele, jídelny a kategorie receptu v seznamech příjemek, převodek, odpisů, skladu, inventur, jídelníčků, receptů a v analytice
  - Filtry teď čtou ID přes helper `apps/core/http.py` (`get_int_param`, `get_int_list_param`): nečíselná hodnota se ignoruje, jako by filtr nebyl zadán. Scopeování podle jídelen uživatele se nemění, helper jen čte parametr
  - Regresní test `test/test_nonnumeric_filters.py`
- **Import bufetu: chybějící kontrola přístupu v kroku 2 a pád na nečíselném ID** (5.10.2026)
  - Krok 2 (náhled položek) jako jediný nekontroloval, že uživatel smí k jídelně zvoleného skladu; kroky 1 a 3 to dělaly. Nešlo o běžně zneužitelnou díru, protože sklad do session nastavuje krok 1 po kontrole, ale o nedůslednost, která by se projevila např. při odebrání jídelny uživateli uprostřed nahrávání. Sjednoceno s ostatními kroky, hlídá to test
  - Nečíselné ID skladu nebo suroviny ve formuláři nebo session končilo chybou 500 (`ValueError` se neodchytával); nově se uživatel vrátí na začátek nahrávání
  - Do pohledů nahrání importu přibyly první testy; dosud se testoval jen parser

### Changed
- **`BufetImport.write_off_id` je nově cizí klíč na odepsání** (5.10.2026)
  - Dřív to bylo holé celé číslo bez referenční integrity, takže po smazání odepsání zůstalo v importu číslo, které nikam nevede. Nově je to `ForeignKey` s `SET_NULL`: smazání odepsání historii importu nesmaže, jen zruší vazbu
  - Migrace vazby **zachovává**. Automaticky generovaná varianta by pole smazala a založila znovu, takže by u stávajících importů vazba zmizela. Před změnou typu se vynulují odkazy na už neexistující odepsání, jinak by cizí klíč migraci shodil; každý takový import migrace vypíše i s původním číslem, aby po něm zůstala stopa v logu nasazení. Zpětná migrace vynulované odkazy neobnoví (ukazovaly na odepsání, která neexistují). Ověřeno na kopii produkční databáze: platná vazba se zachovala, visící se vynulovala a migrace jde vrátit zpět

### Added
- **Upozornění na nezavřené výdejky na úvodní stránce** (5.10.2026)
  - Žlutý pruh se ukáže, jakmile je v dokumentu výdejky starším než 14 dní nezavřená položka. Pro každou jídelnu uvádí počet položek a dokumentů, datum nejstaršího a odkaz na něj. Respektuje jídelny uživatele; superuživatel vidí všechny
  - Papírové výdejky se přepisují zpětně a zapomenutá položka drží blokaci na skladu a zkresluje objednávkový report. Varvažov přestal zapisovat kolem 6. 7. a nezavřené položky se nakupily na tisíce; práh 14 dní by pruh rozsvítil asi 20. 7., tedy přibližně 11 týdnů před vyřešením
  - Pruh **nic nezavírá automaticky**: při nulovém zápisu by vyráběl smyšlená data
  - Hranice je přísně „starší než": dokument ze dne před přesně 14 dny ještě pruh nevyvolá

### Fixed
- **Upozornění na probíhající inventury na úvodní stránce ukazovalo inventury všech jídelen** (5.10.2026)
  - Zaměstnanec jedné jídelny tak viděl sklady a jména kolegů z ostatních. Nově se ukazují jen inventury jídelen uživatele (`UserProfile.canteens`); superuživatel vidí všechny, uživatel bez profilu žádné. Je to pravidlo z `CLAUDE.md` a při přibývajících jídelnách by to vadilo čím dál víc
  - Dotaz navíc nacházel jídelnu každé inventury zvlášť (šablona vypisuje `warehouse.canteen.name`); `select_related` to srazilo na jeden dotaz

### Removed
- **Čítač „Aktuálně přihlášených uživatelů" z úvodní stránky** (5.10.2026)
  - Reálné použití se neukázalo. Byl to navíc context processor, který běžel při **každém** načtení **každé** stránky a pokaždé dekódoval všechny neexpirované session; jeho odstranění je tedy i drobné zrychlení celé aplikace

### Added
- **QR kód na tištěné výdejce** (5.10.2026)
  - Každá stránka PDF výdejky nese vpravo nahoře QR kód s odkazem na editaci dokumentu. Telefon ho otevře fotoaparátem bez aplikace a papír jde jednoznačně spárovat s výdejkou — to je podmínka pro pozdější načítání naskenovaných papírů
  - Kód je v běžící hlavičce stránky, takže se tiskne na každé stránce dne, ne jen na první. Horní okraj stránky kvůli tomu vzrostl z 10 na 16 mm; počet stránek ověřeného vícedenního dokumentu zůstal stejný (9)
  - Bez absolutní adresy serveru (PDF generované mimo request) se kóduje jen označení dokumentu místo odkazu
  - Ověřeno načtením z vyrenderovaného PDF: kód se přečetl na všech 9 stránkách při 200 dpi, černobíle i po JPEG, a **nečte se při 120 dpi a méně**. Papíry proto skenovat v rozlišení alespoň 200 dpi. Čtení skutečným telefonem z vytištěného papíru zatím ověřené není
  - Využívá `reportlab`, který už v závislostech je; žádná nová knihovna

### Changed
- **Nula ve výdejce znamená „vydáno nic“** (21.9.2026)
  - Zadáním `0` do skutečně vydaného množství se řádek uzavře: blokace na skladu se uvolní a neodečte se nic. Dosud pole nulu odmítalo hláškou o neplatném množství, takže jedinou cestou, jak říct „tohle se nevydalo“, byl koš — jenže ten řádek smaže a s ním i informaci, že se surovina vydávat měla
  - Na sklad má nula i koš stejný dopad; liší se tím, co po nich ve výdejce zůstane. Nula se hodí tam, kde se později dohledávají rozdíly na inventuře
  - Stejnou dvojici (`quantity_actual = 0` + dokončeno) používá záměna jídla u původních surovin už dřív, takže model ani sklad se měnit nemusely

### Added
- **Záznam o průběhu převodu na PostgreSQL** (21.9.2026)
  - `plans/prevod-na-postgresql-jak-probehl.md` shrnuje osm pastí, které plán nepředvídal — od čtyř různých pořadí zámků přes `flush` mezi `migrate` a `loaddata` až po orphan kontejner, který compose nezastaví, protože o té službě neví, a který kvůli tomu celou dobu zapisoval do staré databáze
  - Není to návod k opakování (zpátky na SQLite se nechystáme), ale záznam toho, co z těch pastí platí dál: chování Docker Compose, Django `loaddata` a PostgreSQL pod souběhem

- **Příručka: práce se zálohou databáze** (17.9.2026)
  - Kapitola 11 nově popisuje ruční `pg_dump`, prohlížení obsahu zálohy (`pg_restore -l`, převod na SQL, výpis dat jedné tabulky) a tři scénáře obnovy — do prázdné databáze, jedna tabulka, přepis ostré databáze
  - Zdokumentovaná past: výpis obsahu zálohy jako jediný nefunguje z roury (`did not find magic string in file header`), protože `pg_restore` potřebuje v souboru skákat. Soubor se musí nejdřív zkopírovat do kontejneru
  - Všechny příkazy ověřené proti běžící databázi, ne psané po paměti

- **Automatický build image přes GitHub Actions** (17.9.2026)
  - Po merge do `main` se spustí celá testovací sada nad PostgreSQL a teprve pak se staví image. Dosud se stavěl ručně a publikoval bez ohledu na to, jestli kód funguje
  - Image se publikuje do GitHub Container Registry (`ghcr.io/dreryos/jidelna_projekt`) místo Docker Hubu — pro veřejné image zdarma, autentizace vestavěným `GITHUB_TOKEN` bez tokenu k opatrování a bez limitů na stahování
  - Kromě `latest` vzniká i tag `sha-<commit>`. Bez něj není na co zavěsit návrat na verzi, která běžela minulý týden
  - Runner je nativní arm64 (`ubuntu-24.04-arm`) kvůli cílovému Oracle Ampere A1; na x86 runneru by se muselo emulovat přes QEMU. Pro veřejné repozitáře jsou tyhle runnery zdarma a bez limitu minut
  - **Hlavní důvod je bezpečnostní:** CI staví z čistého `git clone`, takže netrackované soubory (`.env`, `backups/`, `logs/`) se do build kontextu nemají jak dostat. Přesně tímhle způsobem se do dřív publikovaného image dostaly dvě kompletní kopie ostré databáze

### Fixed
- **Aplikace nenaběhla v čerstvém klonu ani v čerstvém kontejneru** (17.9.2026)
  - `LOGGING` píše do `logs/audit.log`, jenže `logs/` není v gitu ani v build kontextu image. Chybějící adresář shodí `dictConfig` rovnou při `django.setup()` hláškou „Unable to configure handler 'file'" — aplikace vůbec nenastartuje a z hlášky není poznat, že jde jen o chybějící adresář. Adresář se teď zakládá v `settings.py`
  - Dosud to nebylo vidět, protože `logs/` se do image dostával omylem z pracovní kopie. Odhalilo to CI při prvním běhu nad čistým checkoutem

- **Tajemství a zálohy se dostávaly do Docker image** (17.9.2026)
  - `Dockerfile` kopíruje celý projekt (`COPY . /app/`) a `.dockerignore` nevylučoval `.env`, `data/` ani `backups/`. Po lokálním `cp .env.example .env` nebo po vytvoření dumpu by rebuild vložil heslo k databázi, `SECRET_KEY` i kompletní zálohu do vrstvy image. Co jednou skončí ve vrstvě, z image nezmizí — smazání v pozdější vrstvě soubor neodstraní a `docker history` ho vydá dál
  - Nejhorší byl adresář `backups/` v kořeni: obsahuje dvě celé kopie ostré databáze (`db_provoz31_7.sqlite3`, `db_provoz_16.8..sqlite3`). Vzor `db.sqlite3` je nepokryl, protože platil doslova
  - Opraveny i vzory `__pycache__` a `*.pyc`: Docker je bez `**/` vyhodnocuje jen proti kořeni kontextu, takže bajtkód z `apps/` do image chodil taky. Kontext klesl z 629 na 411 souborů

- **49 testů se nikdy nespouštělo** (17.9.2026)
  - pytest ve výchozím nastavení sbírá jen soubory `test_*.py`, jenže Django zakládá testy jako `tests.py`. Testy v `apps/core`, `apps/inventory` a `apps/bufet` tak sadou tiše propadávaly — `pytest apps test` hlásil 436 zelených a o dalších 49 nevěděl. Po doplnění `python_files` do `pytest.ini` jich běží 485
  - Zmizel prázdný `apps/production/tests.py` (tři řádky vygenerované Djangem, žádný test). Kolidoval s adresářem `apps/production/tests/` a shazoval kolekci hláškou „import file mismatch"; kvůli němu nefungoval ani `manage.py test`

- **Zamykání skladových karet při souběžné práci víc jídelen** (16.9.2026)
  - Každý zápis do skladové karty (`StockItem`) si teď bere zámek — dosud si příjemka, převodka, inventura i odpis načetly množství, přičetly k němu své a uložily výsledek bez ochrany. Dva doklady na stejnou surovinu ve stejnou chvíli si přečetly totéž číslo a druhý zápis ten první přepsal; naskladněné zboží tiše zmizelo. Na SQLite to nešlo vidět, protože zamyká celou databázi a řádkové zámky umí jen ignorovat — s druhou a třetí rekreačkou a PostgreSQL by se to začalo dít
  - Odpis zboží a jeho rušení nově běží v transakci; kontrola „je toho dost na skladu" a samotné odepsání byly dosud dva nezávislé kroky, mezi které se vešel jiný odpis
  - Převodka bere všechny zámky předem a v jednotném pořadí (`StockItem.lock_existing()`). Bez toho by se dvě převodky v opačném směru mezi týmiž sklady zaklesly navzájem a PostgreSQL by jednu z nich zabila chybou uprostřed ukládání
  - **Stejné pořadí zámků teď drží i příjemka, inventura, odpis a hromadné mazání položek výdejky.** Každý z nich si dosud bral zámky po svém — příjemka a inventura podle suroviny, odpis v pořadí řádků formuláře, mazání výdejky podle `id` položky. Pořadí skladových karet podle `pk` se od pořadí podle suroviny může lišit, takže příjemka držela kartu, na kterou čekala převodka, a naopak. Reprodukováno testem: bez opravy PostgreSQL hlásí `deadlock detected`
  - Nový souběhový test dvou protisměrných řad převodek; na SQLite se přeskakuje, protože tam neověřuje nic

### Changed
- **Databáze převedena na PostgreSQL 17** (16.9.2026)
  - PostgreSQL běží jako služba `db` v `docker-compose.yml`, ven neposlouchá na žádném portu. Aplikace na něj čeká přes healthcheck, takže migrace v entrypointu už nestartují do nenaběhlé databáze
  - PostgreSQL se používá i při vývoji a testech; SQLite fallback tu schválně není, protože `select_for_update()` tiše ignoruje a testy by pak neověřovaly právě to zamykání, kvůli kterému se převod dělá. K vývoji stačí `docker compose up -d db`
  - České řazení názvů zajišťuje ICU kolace `czech` vytvořená migrací `core/0011_czech_collation`. Musí vzniknout dřív než tabulky, které ji používají — PostgreSQL kolaci hledá už při plánování dotazu a neexistující jméno je tvrdá chyba i nad prázdnou tabulkou
  - Základ image je nově `python:3.14-slim` místo `python:3.15-rc-alpine`: `psycopg` má hotová wheels jen pro glibc a z produkce tím zároveň mizí release candidate Pythonu. Přibyl `postgresql-client-17` kvůli `pg_dump`
  - Gunicorn jede na 3 workerech s timeoutem 120 s a recyklací po 200 requestech — `command:` v compose dosud přebíjel entrypoint a spouštěl jediný worker s výchozím timeoutem 30 s, takže delší PDF padalo na timeout. WeasyPrint navíc nechává růst RSS, proto recyklace
  - Hesla (`SECRET_KEY`, heslo k databázi, heslo superuživatele) se berou z `.env`, ne z hodnot napsaných natvrdo v compose

- **Zabezpečení pro provoz za HTTPS** (17.9.2026)
  - Nová proměnná `HTTPS_ONLY` zapne bezpečné session i CSRF cookie, HSTS a přesměrování na HTTPS. Výchozí hodnota je `False` schválně: na instalaci běžící po HTTP by se uživatelé rázem nepřihlásili a přesměrování by se zacyklilo. Zapněte ji, až aplikace pojede za HTTPS
  - Bez toho by se přes `/backup/` dala po nešifrovaném spojení odposlechnout kompletní záloha databáze. Se zapnutou proměnnou nemá `manage.py check --deploy` jediný nález

- **Odstraněny konstrukce závislé na SQLite** (16.9.2026)
  - Test databázového omezení ve výdejkách předává čas parametrem místo funkce `datetime('now')`, kterou zná jen SQLite
  - Příkaz `fix_conversion_factors` používá `F()` místo dávno zastaralého `.extra()`

### Added
- **Záloha celé databáze** (16.9.2026)
  - Na `/backup/` přibylo tlačítko **Stáhnout zálohu databáze** — kompletní `pg_dump`, streamovaný rovnou z databáze, takže na serveru nezůstává soubor, který by odtud mohl někdo odnést. Dosavadní XML export zálohou nikdy nebyl: nepokrývá naučené mapování dodavatelských názvů (`SupplierItemAlias`) ani bufet
  - Stažení může vyvolat **jen superuživatel** a jen POST s CSRF; každé se zapisuje do logu s uživatelem a IP. Dump obsahuje hashe hesel, e-maily a data všech jídelen bez ohledu na `UserProfile.canteens` — kdo ho má, má celou aplikaci. Přístup jde zavřít proměnnou `DB_DUMP_DOWNLOAD_ENABLED` bez nasazení nové verze
  - Soubor zálohy vzniká s právy `0600` v adresáři `0700` — s výchozí umaskou by ho v kontejneru přečetl kdokoli, kdo se dostane k volume. Zapisuje se pod dočasným názvem a hotový se teprve přejmenuje, aby po pádu uprostřed zápisu nezůstala nedopsaná záloha, kterou stránka ukáže jako platnou
  - Noční automat `manage.py dump_database --keep 7` ukládá zálohy do `data/backups/` a maže starší než 7 dní. Na stránce je vidět čas a velikost té poslední, aby se poznalo, že se zálohy přestaly dělat
  - XML export a import se přesunuly do sbalené sekce **Pokročilé — přenos dat mezi instalacemi**. Kód zůstává: je to jediný způsob, jak přenést suroviny a receptury z jedné instalace do druhé se slučováním, což `pg_restore` neumí — ten celou databázi přepíše
  - Postup obnovy (`pg_restore --clean --if-exists`) je popsaný v příručce, kapitola 11

- **Hromadné odebrání surovin ve výdejce** (15.9.2026)
  - Na stránce editace výdejky (`/production/vydejky/<id>/edit/`) lze zaškrtnout více nevydaných surovin naráz a odebrat je jedním tlačítkem **Smazat vybrané**
  - Funguje v obou tabulkách – v rámci plánovaných jídel i u položek vydaných mimo jídlo; zaškrtnout jde jen položka, která ještě nebyla vydána
  - Hromadné mazání jede stejnou cestou jako dosavadní koš u jednotlivého řádku, včetně uvolnění blokace na skladu

- **Podpora dokladů MAKRO v rozpoznávání z fotky** (7.9.2026)
  - Webshopový **dodací list k objednávce** (otočená tabulka Dodáno/Objednáno, Balení, Jedn. cena bez DPH) se rozpozná jako celek
  - Doplněno chybějící přenásobení `pocet_v_baleni` — doklad uvádí zvlášť počet balení a kolik kusů je v balení; bez násobení se naskladnilo jedno balení místo celého závozu a chyba se projevila až na inventuře
  - **Pokladní účtenka MAKRO** netiskne sazbu DPH v procentech, ale interní kód sazbové skupiny: kód 23 → 12 %, kód 0 → 21 %. Překlad nuly se pouští jen u účtenky MAKRO (podle IČO a typu dokladu), jinde zůstává 0 % platnou sazbou
  - Rozpoznávání slev najde fráze „množstevní sleva" nebo „kup víc = plať míň" kdekoli v textu, nejen na začátku řádku

- **Víc fotek jednoho dokladu naráz** (7.9.2026)
  - Do kroku 1 fotoimportu lze vybrat několik fotek; server je poskládá do jednoho PDF a pošle do OCR jako jeden vícestránkový doklad
  - Vícestránkový dodák (typicky MAKRO) už nemusí uživatel skládat do PDF sám
  - Jeden soubor se posílá beze změny jako dřív; limit 25 MB platí na součet všech souborů, PDF mezi víc souborů se odmítne

- **Filtrování a vyhledávání v seznamu příjmů zboží** (7.9.2026)
  - Přibylo hledání podle čísla dokladu, filtr podle dodavatele a rozsah data příjmu; sklad a stav fungují beze změny
  - Nabídka dodavatelů zahrnuje i deaktivované, pokud na ně ukazuje aspoň jedna příjemka — jinak by staré doklady nešlo dohledat
  - Sloupec Dodavatel ukazuje přednostně přiřazeného dodavatele místo starého volného textu

- **Import příjemky z fotky dokladu (OCR)** (2.–7.9.2026)
  - Nový třífázový průvodce `/inventory/photo-import/`: nahrání fotky → kontrola rozpoznaných dat → vytvoření příjemky
  - Rozpoznávání dodacích listů, prodejek a faktur přes Mistral OCR (`apps/inventory/ocr/`: `client`, `normalize`, `quirks`, `schema`, `storage`)
  - Přijímá JPEG, PNG, HEIC a PDF do 25 MB; fotka se před odesláním zmenšuje
  - Krok 2 zobrazuje rozpoznané řádky proti dokladu: množství, jednotka, přepočet, navržená surovina, sklad a cena bez DPH — vše editovatelné
  - Neztržní řádky (doprava, obaly, zaokrouhlení) se rozpoznají a rovnou odškrtnou (`ocr/quirks.py`)
  - Chybějící suroviny lze založit přímo z řádku importu
  - Neblokující pojistky v kroku 2 (`apps/inventory/receipt_checks.py`): duplicitní číslo dokladu, odchylka ceny od poslední známé, přesnost ceny
  - Dodavatel se hledá podle názvu i IČO; import vždy končí **konceptem** příjemky, potvrzení zůstává ruční
  - Nový model `GoodsReceiptScan` — fotka se po potvrzení příjemky maže, rozpoznaná anotace a přepis dokladu zůstávají natrvalo kvůli dohledatelnosti
  - Nedokončené skeny vyprší po `OCR_SCAN_RETENTION_DAYS` (výchozí 7 dnů); úklid se veze na dalším nahrání, ručně `manage.py purge_receipt_scans`
  - Diagnostický příkaz `manage.py ocr_replay` přehraje uložené anotace bez volání API
  - Nastavení: `MISTRAL_API_KEY`, `MISTRAL_OCR_MODEL` (výchozí `mistral-ocr-latest`), `OCR_SCAN_RETENTION_DAYS`; bez klíče je funkce vypnutá a zbytek aplikace běží dál
  - Testy běží nad anotacemi ve `test/fixtures/ocr/` — nesahají na síť ani na placené API

- **Učení dodavatelských názvů surovin** (2.9.2026)
  - Nový model `SupplierItemAlias` a resolver `apps/inventory/matching.py`
  - `IngredientResolver` hledá surovinu v sedmi vrstvách od nejjistější (alias dodavatele na přesný název) po nejméně jistou (fuzzy podobnost, práh 0,4)
  - První čtyři vrstvy jsou potvrzené člověkem a předvyplní se jako hotová věc; zbytek je jen návrh se štítkem („naučeno u tohoto dodavatele", „naučeno globálně", „odhad podle podobnosti názvu")
  - `remember()` při dokončení importu uloží, co uživatel vybral — první dodák od nového dodavatele je ruční práce, druhý už z velké části sedí sám
  - Potvrzený alias import nepřepíše

- **Srovnání měrných jednotek u příjemek** (2.9.2026)
  - Nový modul `apps/inventory/units.py` rozlišuje jednoznačný převod (kg↔g, l↔ml) od nejednoznačného (ks→kg, bal→ks)
  - Položka s jednotkou, která neodpovídá skladové jednotce suroviny, blokuje potvrzení příjemky (`GoodsReceiptItem.has_unit_conflict`)
  - Nová obrazovka **Srovnat měrné jednotky** (`/inventory/goods-receipts/<pk>/resolve-units/`) pro doplnění přepočtu
  - Zadaný poměr se uloží k položce i do aliasu dodavatele — na totéž zboží se systém podruhé neptá

- **Katalog skutečných dodavatelů** (5.9.2026)
  - Datová migrace `0028_create_real_suppliers` doplňuje Bidfood, Makro, Bolero a DK Open včetně IČO
  - Katalog dosud obsahoval jen interní zástupce, takže se u reálných dokladů nepřiřadil dodavatel a systém si nezapamatoval vůbec nic
  - Nové pole `Supplier.ico` pro párování dodavatele podle IČO z dokladu

- **Odemknutí skladu při smazání inventury** (2.9.2026)
  - Signál `pre_delete` (`apps/inventory/signals.py`) uvolní zámek skladu, když se inventura smaže — osiřelý zámek už nevznikne

- **Šablona jídelníčku pro prázdninový provoz** (16.8.2026)
  - Nová ukázková šablona `static/sablona_tydenni_prazdniny.xml`

- **Vynulování skladu při inventuře** (13.8.2026)
  - Tlačítko **Vynulovat sklad** na stránce počítání nastaví spočtené množství na 0 u všech položek a inventuru rovnou dokončí
  - Určeno pro konec turnusu, kdy provoz vyprodá celý sklad; metoda `InventoryVerification.zero_out_and_complete()` běží v jedné transakci
  - `complete()` si při dokončení znovu zamkne řádek a ověří stav, aby dva souběžné požadavky nedokončily tutéž inventuru dvakrát

- **Polévka ve výdejce** (23.7.2026)
  - Prázdná karta zařazená před obědem pro polévku, kterou kuchař uvaří nad rámec jídelníčku (`MealType.SOUP`)
  - Karta vzniká až prvním přidáním suroviny, nepoužitá se sama uklidí; na papírovou PDF výdejku se netiskne

- **Zrušení výdeje u vydané položky** (23.7.2026)
  - Tlačítko **Zrušit výdej** vrátí skutečné množství na sklad a přepne řádek zpět na ČEKÁ se zablokovaným plánem
  - Umožňuje opravit chybně vydané množství bez zásahu do databáze

- **Záměna jídla ve výdejce** (12.7.2026)
  - Plánované jídlo lze zaměnit za jiný recept; suroviny se přepočtou podle jeho normy na stejný počet porcí (`ProductionOrder.replacement_of`)
  - Původní jídlo zůstává vidět přeškrtnuté s odkazem „zaměněno za…", odběr surovin je nulový; záměnu lze vrátit

- **Druhá večeře ve výdejce** (11.7.2026)
  - Volitelná karta mimo jídelníček (`MealType.DINNER_SECOND`, recept „Výdej") pro strávníky s režimem druhé večeře
  - Tiskne se jako běžné jídlo

- **Automatický sklad u položek přidávaných do výdejky** (11.7.2026)
  - Při ručním přidání suroviny do výdejky se předvyplní sklad, na kterém surovina je

- **Modul Nápověda — příručka v aplikaci** (9.7.2026)
  - Kompletní česká uživatelská příručka v `docs/prirucka/` (13 kapitol pro uživatele, správce i vývojáře)
  - Web nápovědy generuje MkDocs (theme Material) do `staticdocs/`, servíruje se na `/napoveda/` za přihlášením
  - Build se spouští v `docker-entrypoint.sh`, při vývoji `mkdocs build` / `mkdocs serve`

- **Rozšířené zálohování s výběrem entit** (29.1.2026)
  - Export zálohy nyní podporuje výběr, které entity zálohovat
  - Nové entity dostupné pro zálohu:
    - Seznam surovin, kategorie jídel, recepty (existující)
    - Jídelny, sklady, dodavatelé
    - Stav skladů (StockItem)
    - Šablony jídelníčků (MenuTemplate)
    - Jídelníčky (MenuPlan) včetně koeficientů
    - Výrobní příkazy (ProductionOrder) včetně variant porcí a override ingrediencí
    - Příjmy zboží (GoodsReceipt) včetně položek
    - Převodky (StockTransfer) včetně položek
    - Inventury (InventoryVerification) včetně položek
    - Odpisy (StockWriteOff) včetně položek
  - XML formát verze 2.0 s atributem `exportDate`
  - Automatické řešení závislostí mezi entitami (např. pro recepty se automaticky přidají suroviny a kategorie)
  - Rozšířené UI v `/backup/` s checkboxy pro výběr entit a JavaScript validací závislostí
  - Management command `export_backup_xml` s parametry `--<entity>` pro každou entitu a `--all` pro všechny
  - Příkaz `export_backup_xml --list-entities` pro výpis dostupných entit
  - Zachování zpětné kompatibility: XML verze 1.0 lze stále importovat

- **Soft delete pro suroviny** (23.1.2025)
  - Přidána podpora pro deaktivaci surovin místo trvalého smazání
  - Nová pole v modelu `Ingredient`: `is_active`, `deactivated_at`, `deactivated_by`
  - Metoda `can_be_deactivated()` kontroluje, zda lze surovinu bezpečně deaktivovat (kontrola skladů, výdejek, příjmů, inventur, převodek)
  - Metody `deactivate(user)` a `activate()` pro správu stavu suroviny
  - Admin akce pro hromadnou deaktivaci/aktivaci surovin
  - Deaktivované suroviny se nezobrazují v běžných seznamech a autocomplete polích, ale zůstávají v historických záznamech
  - Ochrana historických dat: archivované výdejky, dokončené inventury a potvrzené příjmy zachovávají odkazy na deaktivované suroviny
  - Přidáno 9 testů pokrývajících všechny aspekty soft delete

### Changed
- **Ceny se ukládají na šest desetinných míst** (2.9.2026)
  - `GoodsReceiptItem` a `StockItem` počítají cenu za skladovou jednotku dělením ceny za balení
  - Při dvou desetinných místech se drobné položky zaokrouhlily na nulu a surovina se naskladnila zdarma

- **Import jídelníčku bez minimálního data** (16.8.2026)
  - `MenuImportForm` už neomezuje datum začátku na dnešek a dál — jídelníček jde doplnit i zpětně
  - Záměr: když se na akci zapomene jídelníček založit předem a akce už začala (zpravidla o den), musí ho jít doplnit; zákaz zpětného data by vedl jen k založení na špatný den

- **Optimalizace fuzzy matchingu surovin při importu šablon jídelníčků** (31.7.2026)
  - Zrychlené vyhledávání snižuje timeouty při zpracování větších šablon (`apps/production/xml_parser.py`, `template_views.py`)

- **Párování bufetu přes našeptávač** (23.7.2026)
  - Surovina se u položky vybírá v textovém poli s našeptávačem místo rozbalovacího seznamu; všechny řádky sdílejí jeden `<datalist>`
  - Samostatný `<select>` se všemi surovinami v každém z několika set řádků nafoukl stránku tak, že import spadl na timeout (chyba 520); render klesl z ~1,0 s na ~0,03 s

- **Zadávání skutečných množství ve výdejce** (22.7.2026)
  - Pole **Skutečně vydáno** je nově vždy prázdné, plán (nebo už vydané množství) ukazuje jen placeholder
  - Vyplněné pole = vydat a odečíst ze skladu, prázdné = beze změny, položka zůstává ČEKÁ s blokací
  - Předvyplněný plán sváděl k tomu, aby ho kuchař nechal být a systém tiše vydal plán místo skutečnosti
  - Desetinná čísla lze psát s čárkou i tečkou

- **Zjednodušení importu bufetu na název a množství** (9.7.2026)
  - Z exportu FiskalPRO se čte název a množství; ceny, DPH ani skupiny se nepoužívají, náklad určuje skladová cena po spárování

- **PDF formát výdejek a reportů objednávek**: Změna z A4 landscape na A5 portrait
  - Původní změna na A4 landscape s CSS columns způsobovala timeout a problémy v Docker prostředí
  - WeasyPrint má problémy se složitým column layoutem (break-inside, column-fill)
  - Nyní generuje A5 portrait stránky, které lze vytisknout 2 na list (nastavení tiskárny)
  - Optimalizované velikosti fontů (7pt body, 6-7pt tabulky) pro A5 formát
  - Zmenšené marginy (8mm) pro maximální využití plochy
  - Jednodušší CSS bez columns = rychlejší generování a menší paměťová náročnost

- **DPH a cena bez DPH u StockItem změněny na readonly pole** (28.1.2026)
  - Pole `vat_rate` a `price_without_vat` v adminu jsou nyní pouze pro čtení
  - Ve view `/inventory/edit/<id>/` jsou tato pole odstraněna z editace
  - Hodnoty se zobrazují jako informační zpráva s vysvětlením
  - Tyto hodnoty se nastavují automaticky při potvrzení příjmu zboží (`GoodsReceipt.confirm()`)
  - Řeší problém, kdy uživatel změnil DPH v adminu, ale hodnota se přepsala po dalším příjmu zboží
  - Konzistentní chování: DPH vždy odpovídá poslednímu dodacímu listu
  - Formulář explicitně nastavuje pole jako `disabled=True` pro vynucení readonly stavu
  - Admin `save_model()` používá SQL UPDATE pro vynucení readonly hodnot i po přepočtech v `save()`
  - Přidány testy: `test_admin_stockitem_readonly_fields_cannot_be_changed`, `test_stockitem_form_has_disabled_fields`

### Fixed
- **Zamrznutí formuláře nového jídelníčku po smazání varianty porcí** (10.9.2026)
  - Smazání koeficientu, který nebyl posledním řádkem, nechalo v indexaci formsetu mezeru; Django takový POST vyhodnotil jako neplatný a stránka se jen znovu vykreslila beze změny
  - Řádky se po smazání přečíslují na souvislou řadu, chyby formsetu (`non_form_errors`) jsou nově vidět
  - Poslední variantu porcí nejde smazat — ochrana doplněna i do editace existujícího jídla, kde dosud chyběla
- **Analytika kuchařů padala na produkci do 520** (7.9.2026)
  - Bez zadaného filtru se počítaly všechny výdejky od začátku provozu včetně dopočtu ceny porce k datu výdejky; neomezený rozsah vytížil workera do timeoutu
  - Bez filtru se použije posledních 30 dní (stejná konvence jako u analytiky odpisů) a datumová pole se tím rovnou předvyplní
- **Neplatné datum ve filtru příjmů zboží** (7.9.2026)
  - Ručně upravené `date_from`/`date_to` v URL spadlo na `ValueError` místo hlášky; neplatné datum se nově tiše ignoruje
- **Seznam naučených aliasů v adminu padal na 500** (7.9.2026)
  - `format_html()` bez formátovacího argumentu je od Djanga 5.0 tvrdá chyba; changelist spadl, jakmile v něm byl jediný odškrtnutý alias (doprava, obaly, zaokrouhlení)
  - Admin je přitom jediné místo, kde jde špatně naučené mapování opravit
- **Import příjemky z fotky — opravy z ostrého provozu** (2.–7.9.2026)
  - Nevyplněný přepočet jednotek se bere jako 0, ne jako 1 — naučená jednička už nenaskladní balení místo kilogramů; NaN a nekonečno jsou odmítnuty
  - Přepočet přesně 1 lze zadat i pro nesouměřitelné jednotky a bere se jako platná odpověď
  - Přepočet se nabídne i po ručním přepárování suroviny, příznak `touched` se při změně suroviny resetuje
  - Cenu na kroku 2 jde doplnit ručně — doklady bez vytištěné ceny se dřív naskladnily za nulu
  - Omezena záměna kódu položky a OM čísla za množství a IČO při rozpoznávání
  - Opraven JSON od OCR s neescapovanou uvozovkou; oprava se nezaměňuje s jinou chybou JSONu
  - Úklid starých skenů nesmí shodit nahrání dokladu (ošetřen i souběh a zmizelý den v `_purge_day`)
  - Návrh i zápis příjemky z fotky nespadnou do holé 500 — ošetřeno celé tělo view i plánování řádků, s logem a konkrétní hláškou
  - Kolize jména a slugu dodavatele nezpůsobí nebezpečný rollback katalogu
  - Přechodný výpadek Mistral API (503, 429, síť bez odpovědi) se zopakuje až třikrát — uživatel nemusí vícestránkový doklad nahrávat znovu; chyba v požadavku (401, 400) se hlásí hned napoprvé
  - Přenásobení `pocet_v_baleni` probíhá před dopočtem jednotkové ceny z řádkového součtu, ne po něm — jinak vyšla cena za kus `pocet_v_baleni`-krát předražená
- **Víceřádkový `{# … #}` komentář v šablonách** (6.9.2026)
  - Django víceřádkový `{# #}` komentář neodstraní a text unikal do stránky — nahrazeno `{% comment %}`
- **Lokalizace ID v atributech formulářů** (3.9.2026)
  - ID v atributech šablon se nelokalizují (`|unlocalize`), jinak české oddělovače tisíců rozbily párování polí; hlídá `test_template_id_localization.py`
- **Chyba 520 při importu velkého exportu z FiskalPRO** (23.7.2026)
  - Jednoznačné mapování ingrediencí, stabilnější JS lookup a ošetření neočekávaných výjimek parseru s logem — poškozený soubor skončí hláškou, ne pádem workeru
- **Chybová hlášení ve formuláři převodky** (22.7.2026)
  - Chyby se zobrazí uživateli; doplněno logování pro neexistující uživatelské profily
- **Ukládání položek přidaných do výdejky** (11.7.2026)
  - Opravena lokalizace ID a duplicity; zápis override a položky výdejky běží atomicky, duplicitu hlídá DB constraint
  - Override skutečného množství na porci s hodnotou `None` způsoboval množství 0 při přegenerování výdejky
- **Chyba 500 při generování PDF výdejky na více dní** (9.7.2026)

- **Chyba 500 při mazání surovin** (23.1.2025)
  - Přidáno ošetření `ProtectedError` v `IngredientAdmin`
  - Uživatelsky přívětivé chybové hlášky místo chyby serveru
  - Metody `delete_model` a `delete_queryset` ošetřují případy, kdy surovina nemůže být smazána kvůli existujícím vztahům
  - Při pokusu o smazání se nyní zobrazí detailní informace o tom, které záznamy brání smazání (výdejky, příjmy zboží, inventury atd.)
  - Přidány testy pro ověření správného chování
- **XML import šablon jídelníčku**: Opravena chyba "UNIQUE constraint failed: core_ingredient.name"
  - Nahrazeno `bulk_create` za `get_or_create` při vytváření ingrediencí během XML importu
  - Import nyní správně používá existující suroviny místo pokusu o vytvoření duplicit
  - Umožňuje bezproblémový import XML šablon obsahujících běžné suroviny
- **Generování výdejek s 0 jednotkami**: Opravena chyba, kdy se v PDF výdejce objevovaly suroviny s 0 kg
  - Odstraněno předčasné volání `generate_picking_list()` v metodě `save()` ProductionOrder
  - Metoda `generate_picking_list()` se nyní volá až po vytvoření `portion_variants`
  - Přidáno chybějící volání `generate_picking_list()` při importu jídelníčku z XML šablony
  - Přidána automatická kontrola a regenerace picking list položek s nulovými množstvími
  - Přidána automatická tvorba výchozí varianty porcí pro staré záznamy bez variant
  - Zajištěno, že množství surovin se počítá správně na základě všech variant porcí

- **Docker PDF generování timeout**: Opraveny problémy s generováním PDF v Docker prostředí
  - Přidány chybějící fonty do Docker image (fontconfig, ttf-dejavu, ttf-liberation, font-noto)
  - Zvýšen gunicorn timeout z 30s na 120s pro náročnější operace
  - Přidáno graceful shutdown timeout (30s)
  - Zvýšen počet workers na 2 pro lepší paralelizaci
  - Opraveno varování "No fonts configured in FontConfig" z WeasyPrint

### Changed
- **Inventory: Stock write-offs — odstraněno sledování tržeb a marží** (28.1.2026)
  - Odebrána kategorie `BUFFET` z `StockWriteOff.Category`
  - Odebráno pole `selling_price` z `StockWriteOffItem` a související metody `get_total_revenue`, `get_total_margin`, `get_total_selling_price`, `get_margin`
  - Šablony aktualizovány: `stock_write_off_form.html`, `stock_write_off_list.html`, `stock_write_off_detail.html`, `stock_write_off_pdf.html` — odstraněny sloupce pro prodejní cenu, tržby a marži
  - Admin: odstraněny zobrazení/metody související s tržbami/marží
  - Analytics: refaktorováno `write_off_analytics` — statistiky nyní zobrazují pouze náklady (bez tržeb a marže)
  - Migrace vytvořena a aplikována: `inventory/0015_remove_stockwriteoffitem_selling_price_and_more.py`

### Fixed
- **Inventory: Oprava chybné funkce vytvoření odepsání při jedné položce** (28.1.2026)
  - Opraveno, že tlačítko "Vytvořit odepsání" nic nedělalo, pokud byla pouze jedna položka ve formuláři
  - JavaScript: synchronizace autocomplete vstupů s hidden selecty na blur a při submitu (fallback)
  - Formset: `extra=0` a klientské přidání výchozího prázdného řádku při načtení
  - `can_delete=True` + přidán skrytý `DELETE` input pro mazání řádků
  - Views: lepší validace (kontrola, že existuje alespoň jedna vyplněná položka), správné přiřazení `formset.instance` před uložením a lepší zpracování chyb

### Removed
- **Inventory: Odebrány pole a metody související s tržbami a marží** (28.1.2026)
  - `StockWriteOffItem.selling_price` (pole) odstraněno
  - Metody `get_total_revenue()`, `get_total_margin()`, `get_total_selling_price()`, `get_margin()` odstraněny
  - Kategorie `BUFFET` odstraněna z `StockWriteOff.Category`

### Added
- **XML záloha a obnova receptů a surovin (superuser)**
  - Export do XML: GET /core/backup/xml/ (superuser only), k dispozici i management command `export_backup_xml`
  - Import s merge: POST /core/backup/xml/import/ (superuser only) + command `import_backup_xml`, možnost `--dry-run`
  - Merge chování: kategorie/ingredience/recepty doplňují chybějící hodnoty, nepřepisují existující; RecipeIngredient se aktualizují
  - XML schema: Ingredients, Categories, Recipes s navázanými ingrediencemi a normami

## [0.10.0] - 2026-01-21

### Added
- **Šablony příjmu zboží podle dodavatelů**: Rychlá funkcionalita pro příjem od nejčastějších dodavatelů
  - Model `Supplier` pro správu dodavatelů s možností šablon surovin
  - Model `SupplierIngredientTemplate` pro přednastavené suroviny s výchozími cenami a DPH sazbami
  - Hybrid systém: přidán `supplier_obj` ForeignKey do `GoodsReceipt` vedle stávajícího `supplier` CharField
  - AJAX API endpoint `/inventory/api/supplier-template/<slug>/` s automatickým cache management (15 min cache + invalidation při změnách)
  - Template selector v příjmu zboží s touch-friendly tlačítky "Zelinář" a "Pekárna"
  - JavaScript funkcionalita s in-memory undo systémem a silent fallback handling
  - Automatické předvyplnění formset řádků při výběru šablony s možností manuálních úprav
  - Exclusive template selection s loading states a inline error alerts
  - Cache invalidation přes Django signals (`post_save`) při změnách dodavatelů nebo šablon
  - Admin interface `SupplierAdmin` s inline editing `SupplierIngredientTemplateInline`
  - Data fixtures: "Zelinář" (12 surovin - ovoce/zelenina) a "Pekárna" (7 surovin - pečivo)
  - Migrace `inventory/0012` - vytvoření tabulek Supplier a SupplierIngredientTemplate
  - Migrace `inventory/0013` - data migrace s výchozími dodavateli a šablonami surovin
  - Responsivní design s Bootstrap konzistentním stylingem a mobile optimalizací
  - Automatické nastavení výchozích DPH sazeb (12%) a synchronizace skladů
  - Cache strategie: `@cache_page(15 min)` + automatic invalidation pro optimální performance
- **Automatické generování čísla dokladu**: Funkcionalita pro rychlé vytváření čísel příjmů zboží
  - Tlačítko "Auto-generate" vedle pole číslo dokladu s ikonou <i class="fas fa-magic"></i>
  - Server-side generování ve formátu `PZ-YYYY-MM-NNNN` na základě databáze s automatickou sekvenční numerací
  - AJAX endpoint `/inventory/api/generate-receipt-number/` pro získání dalšího čísla v pořadí
  - Intelligent fallback na client-side generování při network chybách (formát `PZ-YYYY-MM-TTTT`)
  - Kontrola jedinečnosti čísla před uložením + visual feedback (zelený/žlutý border)
  - Automatický focus na další pole (datum příjmu) po vygenerování
  - Loading states s spinner během generování pro lepší UX
  - Tooltip nápověda a responsive design pro touch zařízení
- **Bulk úprava DPH**: Hromadná změna DPH sazby všech položek příjmu zboží
  - Přehledný interface nad tabulkou položek s dropdown výběrem DPH sazby (0%, 12%, 21%)
  - Tlačítko "Aplikovat na všechny" s smart enable/disable podle výběru sazby
  - Automatické přepočítání cen s DPH u všech ovlivněných řádků
  - Vizuální feedback s krátkodobým zvýrazněním aktualizovaných řádků
  - Inteligentní přeskakování smazaných řádků a chybné handling
  - Success/warning alerts s počítadlem aktualizovaných položek a auto-dismiss
  - Responsive design s mobile optimalizací a tooltip nápovědou
  - Integrace s template loading system (automatické vyčištění alertů)
  - Loading states během aplikace pro lepší UX
- **DPH pole v úpravě receptů**: Možnost nastavení výchozí DPH sazby u receptů
  - Přidáno pole "DPH %" do formuláře pro vytváření a úpravu receptů
  - Dropdown s výběrem standardních českých sazeb DPH (0%, 12%, 21%)
  - Integrace s existujícím `selling_vat_rate` polem v Recipe modelu
  - Umístěno vedle názvu receptu v přehledném 3-sloupcovém layoutu (Kategorie | Název | DPH)
  - Tooltip nápověda s vysvětlením použití pro výchozí sazbu při prodeji
  - Bootstrap form styling konzistentní s ostatními poli
  - Dostupné jak při vytváření nového receptu, tak při úpravě existujícího

## [0.9.1] - 2026-01-15

### Added
- **Převodky mezi sklady**: Kompletní systém pro správu přesunů zboží mezi sklady
  - Model `StockTransfer` s workflow stavy (DRAFT → IN_TRANSIT → COMPLETED/CANCELLED)
  - Model `StockTransferItem` pro položky převodky
  - Automatické mezisklady (transit warehouses) - jeden pro každou jídelnu
  - Migrace `canteens/0004` a `0005` - přidání pole `is_transit_warehouse` a automatické vytvoření meziskladů
  - Migrace `inventory/0011` - vytvoření tabulek pro převodky
  - Metody workflow: `start_transfer()`, `complete_transfer()`, `start_and_complete()`, `cancel()`
  - Automatické přenesení ceny ze zdrojového skladu při výběru suroviny
  - Výpočet vážené průměrné ceny při dokončení převodu na cílový sklad
  - AJAX endpoint `/inventory/api/stock-item-price/` pro načtení ceny a dostupnosti suroviny
  - Admin rozhraní `StockTransferAdmin` s dynamickými readonly poli podle stavu
  - Formuláře `StockTransferForm` a `StockTransferItemFormSet` s validací dostupnosti zásob
  - Views: list, create, detail, workflow akce (start, complete, cancel)
  - PDF export převodky s podpisovými poli
  - Šablony: `stock_transfer_list.html`, `stock_transfer_form.html`, `stock_transfer_detail.html`, `transfer_pdf.html`
  - Validace: zámek skladů, dostupné množství, ochrana proti převodu na stejný sklad
  - Transakční bezpečnost s `select_for_update()` pro thread-safe operace
  - Integrace do navigace a homepage
  - UI vylepšení: tlačítka pro smazání řádků místo checkboxů
  - Dokumentace v `docs/inventory.md`
- **Vizuální editor šablon jídelníčků**: Nové drag-drop rozhraní pro úpravu šablon
  - Interaktivní editor s přetahováním jídel mezi dny (`menu_template_visual_edit.html`)
  - JavaScript modul s SortableJS a Select2 integrac (`menu_template_visual_edit.js`, 700+ řádků)
  - Helper metody v `MenuTemplate` modelu: `parse_schedule_to_dict()`, `update_schedule_from_dict()`, `get_stats()`
  - 5 AJAX endpointů pro operace: add-meal, remove-meal, reorder, copy-day, clear-day
  - Live statistiky (počet dnů, jídel, unikátních receptů)
  - Bulk operace: kopírování celého dne, vymazání dne
  - Autocomplete pro výběr receptů (Select2 4.1.0-rc.0)
  - Touch podpora pro tablety a mobily (SortableJS 1.15.0)
  - Confirm dialogy pro destruktivní akce
  - Toast notifikace pro zpětnou vazbu
  - Přepínač mezi vizuálním a XML režimem
  - Transparentní efekty v dark mode
  - Server-side validace s transaction atomicity
  - Dokumentace v `docs/visual_editor.md`
- **Import jídelníčku z XML šablony**: Trojkrokový proces importu jídelníčků
  - Krok 1: Výběr XML šablony pro import
  - Krok 2: Náhled importovaného menu s možností nastavení koeficientů pro jednotlivé varianty porcí
  - Krok 3: Potvrzení a finální import jídelníčku
  - Správa šablon: vytváření, editace, mazání a seznam šablon pro import jídelníčků
  - Notifikace a indikátory průběhu během celého importu
  - Podpora jmen pro varianty porcí a typu jídla (snídaně, svačina, oběd, večeře)
  - XML parser pro zpracování souborů jídelníčků (`apps/production/xml_parser.py`)
- **Import dodacího listu Bidfood z XML**: Nová funkce pro import skladových příjmů z XML souborů dodavatele Bidfood
  - Odstraněn zastaralý CSV import, nahrazen moderním XML importem
  - Parser pro XML dodací listy Bidfood (`apps/inventory/bidfood_parser.py`)
  - Dvoustupňový proces importu s náhledem a možností úprav před potvrzením
  - Šablony `bidfood_import_step1.html` a `bidfood_import_step2.html`
  - Automatické zpracování DPH s podporou různých sazeb (10%, 12%, 15%, 21%)
  - Migrace dat pro přidání polí DPH do existujících záznamů
  - Propojení skladových položek se sklady (`warehouse` pole v `GoodsReceiptItem`)
- **Inventarizace zásob**: Kompletní systém pro provádění inventur skladů
  - Seznam inventur s filtrováním podle skladu a stavu (`inventory_verification_list.html`)
  - Formulář pro vytvoření nové inventury (`inventory_verification_form.html`)
  - Potvrzovací stránka pro zahájení inventury (`inventory_verification_start_confirm.html`)
  - Rozhraní pro počítání zásob během inventury (`inventory_verification_count.html`)
  - Detail dokončené inventury s přehledem rozdílů (`inventory_verification_detail.html`)
  - Potvrzení dokončení inventury (`inventory_verification_complete_confirm.html`)
  - Potvrzení zrušení inventury (`inventory_verification_cancel_confirm.html`)
  - PDF export výsledků inventury (`verification_pdf.html`)
  - Modely `InventoryVerification` a `InventoryVerificationItem` pro správu inventur
  - Zamykání skladů během inventury (`is_locked`, `locked_by_inventory` pole v modelu `Warehouse`)
  - Automatické vytváření položek inventury ze stávajících skladových zásob
- **Jednotná stránka pro správu jídelen a skladů**: Nové rozhraní pro centralizovanou správu
  - Šablona `management.html` s modaly pro vytváření, editaci a mazání jídelen a skladů
  - AJAX operace pro všechny akce bez nutnosti reload stránky
  - JavaScript modul `management.js` (697 řádků) pro interaktivní správu
  - Zobrazení KPI statistik (počet jídelen, skladů, zamčených skladů, položek)
- **Editace jídel v konkrétním jídelníčku**: Kompletní systém pro úpravu ingrediencí bez vlivu na globální recepty
  - Modely `ProductionOrderRecipeOverride` a `ProductionOrderIngredientOverride` pro ukládání úprav
  - Možnost přidávání, odebírání a modifikace ingrediencí přímo v jídelníčku
  - Migrace `production/0016` s novým polem `is_customized` u PickingList
  - 5 AJAX endpointů: `get_meal_ingredients`, `save_meal_ingredients`, `copy_meal_overrides`, `search_ingredients`, `bulk_reset_overrides`
  - Modal "Upravit ingredience" s tabulkou ingrediencí a autocomplete vyhledáváním
  - Autocomplete pro výběr ingrediencí s 2-znakowym minimem a 300ms debounce
  - Ikona `fa-clipboard-list` pro tlačítko úpravy
  - Možnost kopírování úprav mezi jídly ve stejném jídelníčku (modal "Kopírovat do jiného jídla")
  - Hromadný reset úprav pro více vybraných jídel s potvrzovacím dialogem
  - Označení upravených jídel v tabulce jídelníčku pomocí "Upraveno" badgea s ikonou `fa-edit`
  - Customization badge (✏️ UPRAVENÉ INGREDIENCE) v PDF výdejkách
  - Přepočet nákladů a prodejní ceny s DPH na základě úprav (`calculate_cost()`, `calculate_selling_price()`)
  - Ochrana před editací jídel s vydanými výdejkami
  - Kopírování omezeno na stejný MenuPlan pro integritu dat
  - Oprávnění: přístup pouze pro vlastníky příslušné jídelny
  - Admin rozhraní s inline editací přesunů a hromadnou akcí pro reset
  - UI vylepšení: checkboxy pro hromadné operace, confirmation dialogy, toast notifikace
- **Analýza nákladů na osobu**: Nový pohled v analytice zobrazující průměrné náklady na jednoho strávníka
  - Výpočet cen na porci pro různé varianty porcí
  - Možnost filtrování podle jídelny a časového období
- **Dokumentace modulů**: Přidána kompletní dokumentace v adresáři `docs/`
  - `analytics.md` - popis modulu analytiky
  - `core_admin.md` - správa receptů a surovin
  - `inventory.md` - skladové hospodářství
  - `visual_editor.md` - vizuální editor šablon jídelníčků
  - `production.md` - výrobní plánování
  - `reports.md` - reporty
  - `overview.md` - celkový přehled projektu
  - `price_history.md` - historie cen
- **XML šablony pro jídelníčky**: Ukázkové šablony pro import
  - `static/sablona_14denni.xml` - šablona pro 14denní jídelníček
  - `static/sablona_4denni.xml` - šablona pro 4denní jídelníček
  - Ukázkové dokumenty v `docs/14denní.xml` a `docs/4denní švp.xml`
- **Upload XML souborů pro šablony jídelníčků**: Možnost nahrání XML souboru přímo z disku
  - Přidáno pole `xml_file` do formuláře `MenuTemplateForm` pro nahrání souboru
  - Uživatel může nahrát XML soubor místo kopírování jeho obsahu do textového pole
  - Automatická validace nahraného souboru s kontrolou kódování UTF-8
  - Informativní alert s odkazy na ukázkové šablony ke stažení
  - Vizuální oddělovač "NEBO" mezi nahráním souboru a textovým polem
  - Podpora formátů: `.xml`, `text/xml`, `application/xml`
- **Automatický tmavý režim**: Implementace dark mode podle systémových preferencí
  - Nový CSS soubor `static/css/dark-mode.css` s `@media (prefers-color-scheme: dark)` pravidly
  - Automatické přepínání mezi světlým a tmavým vzhledem podle nastavení operačního systému
  - Kompletní styly pro všechny komponenty: navbar, tabulky, formuláře, karty, dropdown menu, tlačítka, alerty, modal okna, pagination
  - Tmavé pozadí (#212529) se světlým textem (#f8f9fa) pro lepší čitelnost při nočním používání
  - Upravené barvy pro Bootstrap utility třídy (.bg-success, .bg-warning, .bg-danger, atd.) v tmavém režimu
  - Optimalizované pruhování tabulek s jemnými odstíny šedé místo černé a bílé
  - Podpora pro starší prohlížeče s fallback na světlý režim
  - Odstranění 111 výskytů hardcoded barev ze 16 template souborů
  - Nahrazení inline stylů Bootstrap utility třídami (.bg-light, .bg-*.bg-opacity-25, .text-muted)
  - Vyčištěné šablony: goods_receipt_detail.html, bidfood_import_step2.html, goods_receipt_form.html, stock_list.html, goods_receipt_list.html
  - CSS variables pro tabulky (--bs-table-bg, --bs-table-striped-bg, --bs-table-hover-bg)
  - Správné zobrazení .table-dark, .table-secondary, .table-light v obou režimech
- **DPH v modulu Analytika**: Počítání a zobrazování cen s DPH u jídelníčků a receptů
  - Nový soubor `apps/core/constants.py` s definicí `VAT_RATE_CHOICES` (21%, 12%, 0%)
  - Pole `selling_vat_rate` v modelu `Recipe` - výchozí DPH sazba 12% s možností volby
  - Pole `selling_vat_rate` v modelu `ProductionOrder` - DPH sazba pro každý výrobní příkaz
  - Signal `copy_vat_rate_from_recipe` v `apps/production/signals.py` - automatické kopírování DPH z receptu při vytváření nového příkazu
  - Rozšíření metody `Recipe.calculate_portion_price()` o parametr `vat_rate` a výpočet cen s DPH
    - Nový výstup: `{'total', 'per_portion', 'total_with_vat', 'per_portion_with_vat', 'vat_amount', 'vat_amount_per_portion', 'vat_rate'}`
    - Správné zaokrouhlování na 2 desetinná místa
  - Rozšíření admin rozhraní ProductionOrder o fieldset "Prodejní informace" s DPH sazbou
  - Aktualizace views `menu_detail_analytics` a `recipe_cost_detail` s výpočtem DPH
  - Rozšíření templates `menu_detail.html` a `recipe_cost_detail.html` o zobrazení cen s DPH
    - Zobrazení nákladové ceny bez DPH a prodejní ceny s DPH
    - Výpis výše DPH a DPH sazby
    - Celkové součty včetně DPH
  - Testovací skript `test_vat_implementation.py` pro ověření funkcionality
  - Migrace: `core/0005_recipe_selling_vat_rate.py`, `production/0015_productionorder_selling_vat_rate.py`

### Changed
- **Rebranding z "Jídelna" na "Spíž"**: Kompletní přejmenování projektu
  - Aktualizace všech odkazů v TODO.md a HTML šablonách
  - Přejmenování Django nastavení, URL a WSGI/ASGI konfigurací
  - Změna názvu služby v Docker Compose
  - Přejmenování adresáře `jidelna_project` na `spiz_project`
  - Aktualizace všech šablon (`base.html` a 40+ dalších)
  - Upgrade Django z verze 5.2.6 na 6.0.1
  - Aktualizace README.md s novým názvem projektu
- **Dockerfile optimalizace**: Přechod na Alpine Linux
  - Změna base image z `python:3.12-slim` na `python:3.15-rc-alpine3.23`
  - Přepis z `apt-get` na `apk` pro Alpine kompatibilitu
  - Přidání dodatečných závislostí pro Pillow (zlib-dev, jpeg-dev, libjpeg)
  - Bezpečnostní upgrade pro odstranění zranitelností (Snyk scan)
  - Přidán entrypoint skript `docker-entrypoint.sh` pro inicializaci
- **Vylepšení formuláře pro příjem zboží**: Rozšířené možnosti pro ruční vytváření příjmů
  - Přidání polí pro DPH (sazba, částka bez DPH, částka DPH)
  - Interaktivní výpočty DPH v JavaScriptu
  - Lepší validace a automatické výpočty cen
  - Vylepšené tlačítko pro mazání řádků s vizuální zpětnou vazbou
- **Admin rozhraní pro UserProfile**: Přidána správa uživatelských profilů
  - Možnost přiřazení jídelen k uživatelům
  - Lepší přehled oprávnění uživatelů
- **Vylepšení stránky detailu jídelníčku**: Interaktivnější UI
  - Aktualizované modaly pro přidávání jídel s podporou variant porcí
  - Vylepšený JavaScript pro dynamické přidávání variant
  - Template filtry v `production_filters.py` pro lepší formátování
- **Nastavení projektu**: Rozšířená konfigurace v `spiz_project/settings.py`
  - Přidány nové nastavení pro logování
  - Konfigurace pro podporu PDF generování
  - Nastavení pro správu souborů a médií
- **Formulář pro šablony jídelníčků**: Vylepšení UX při vytváření XML šablon
  - Přidána možnost nahrání XML souboru přímo z disku místo kopírování obsahu
  - Formulář `MenuTemplateForm` rozšířen o pole `xml_file` typu `FileField`
  - Pole `xml_content` je nepovinné při vytváření nové šablony (pokud se nahrává soubor)
  - Šablona `menu_template_form.html` s atributem `enctype="multipart/form-data"`
  - Informativní alert s odkazy na stažení ukázkových šablon
- **Aktualizace dependencies**: Upgrade všech balíčků na nejnovější stabilní verze
  - `django-bootstrap5`: 25.3 → 26.1
  - `pillow`: 12.0.0 → 12.1.0 (bezpečnostní oprava)
  - `fonttools`: 4.60.1 → 4.61.1
  - `reportlab`: 4.4.5 → 4.4.9
  - `sqlparse`: 0.5.3 → 0.5.5
  - `weasyprint`: 66.0 → 67.0
  - `pydyf`: 0.11.0 → 0.12.1
- **Čištění testů v production modulu**: Odstranění nepotřebných testů a zlepšení bezpečnosti
  - Odstraněny TODO testovací soubory bez skutečných testů (`test_import_views.py`, `test_xml_parser.py`)
  - Odstranění hardcoded hesel ze všech testů (bezpečnostní best practice)
  - Použití `force_login()` místo `login()` s heslem pro autentizaci v testech
  - Změna `create_user(username, password)` → `create_user(username)` bez hesla
  - Úpravy v souborech: `test_ajax_endpoints.py`, `test_archive.py`, `test_stock_blocking.py`
  - Celkem odstraněno 77 řádků, zachováno 35 funkčních testů

### Fixed
- **Přihlašovací stránka**: Opraveno zobrazování zavádějících validačních zaškrtávacích políček při chybě přihlášení
  - Validační checkmarky se nyní nezobrazují při neúspěšném přihlášení
- **Desetinná čísla v HTML5 vstupech**: Opraveno zobrazení desetinných čísel v polích pro množství surovin
  - HTML5 number inputy vyžadují tečku jako desetinný oddělovač
  - `DecimalInputWidget` byl chybně převáděl tečky na čárky, což způsobovalo odmítnutí hodnot jako "7,5"
  - Nyní widget správně zachovává tečku pro kompatibilitu s prohlížečem
- **Autocomplete dropdown v receptech**: Opravena viditelnost dropdown nabídky při výběru surovin
  - Dropdown byl oříznut kontejnerem `.table-responsive`
  - Přidány specifické CSS selektory pro správné zobrazení
  - Konsolidace CSS pravidel
- **Počítadlo položek v přehledu výrobních příkazů**: Opraveno zobrazení součtu místo konkatenace čísel
  - Výpočet počtu položek přesunut z šablony do view
  - Správné sčítání místo spojování textových řetězců
- **Ukládání receptů s novými surovinami**: Opravena chyba při vytváření nových surovin přímo z formuláře receptu
  - Odstraněna XSS zranitelnost při vytváření nových surovin
  - Odebrání zobrazení počtu porcí z formuláře receptu
  - Lepší zpracování dynamicky vytvořených surovin
- **Odstranění funkce pro přidání skladové položky**: Refaktoring views a šablon
  - Zjednodušení kódu pro správu skladových zásob
  - Odstranění duplicitní funkcionality

### Removed
- **CSV import**: Odstraněny zastaralé šablony a dokumentace pro CSV import
  - Smazány `import_csv_step1.html` a `import_csv_step2.html`
  - Odstraněna dokumentace `docs/IMPORT_CSV.md`
  - Odstraněn mock soubor `docs/mock_příjem1.csv`

### Security
- **Dockerfile security upgrade**: Oprava bezpečnostních zranitelností identifikovaných Snyk
  - SNYK-DEBIAN13-APT-5675173
  - SNYK-DEBIAN13-COREUTILS-10259260
  - SNYK-DEBIAN13-COREUTILS-5673914
  - SNYK-DEBIAN13-GLIBC-5680884
- **XSS prevence**: Opravena XSS zranitelnost při vytváření nových surovin v receptech

### Technical Details
- **Nové modely**:
  - `MenuTemplate` - šablony pro import jídelníčků
  - `InventoryVerification` - hlavní záznam inventury
  - `InventoryVerificationItem` - položky inventury
- **Nová pole**:
  - `ProductionOrder.meal_type` - typ jídla (snídaně, svačina, oběd, večeře)
  - `ProductionOrderPortionVariant.name` - název varianty porce
  - `GoodsReceiptItem.vat_rate`, `price_without_vat`, `vat_amount` - DPH pole
  - `GoodsReceiptItem.warehouse` - propojení se skladem
  - `Warehouse.is_locked`, `locked_by_inventory` - zamykání skladu
- **Migrace databáze**:
  - `production/0013_menutemplate_productionorder_meal_type.py`
  - `production/0014_productionorderportionvariant_name.py`
  - `inventory/0006_add_vat_to_goods_receipt.py`
  - `inventory/0007_populate_vat_fields.py`
  - `inventory/0008_add_warehouse_to_receipt_item.py`
  - `inventory/0009_inventoryverification_inventoryverificationitem.py`
  - `canteens/0002_warehouse_is_locked.py`
  - `canteens/0003_warehouse_locked_by_inventory.py`
- **Nové views**:
  - `apps/production/template_views.py` - 481 řádků pro správu šablon a import
  - Inventory verification views - seznam, vytvoření, zahájení, počítání, dokončení, zrušení, PDF
  - AJAX views pro správu jídelen a skladů v `management.html`
- **Nové parsery**:
  - `apps/production/xml_parser.py` - 245 řádků pro parsing XML jídelníčků
  - `apps/inventory/bidfood_parser.py` - 141 řádků pro parsing Bidfood XML
- **Nové testy**:
  - `apps/production/tests/test_import_views.py`
  - `apps/production/tests/test_xml_parser.py`

## [0.9.0] - 2025-11-25

### Added
- **Analytika a statistiky**: Přidána nová sekce na hlavní stránku (dashboard)
  - Karta "Analytika a statistiky" mezi sklady a výrobou
  - Odkazy na přehled nákladů jídelníčků a vývoj cen receptů
- **Favicon**: Přidána ikona aplikace (`favicon.png`)
  - Vytvořena struktura pro statické obrázky (`static/img`)
  - Implementováno v `base.html` pro zobrazení na všech stránkách
- **Automatické vytváření surovin ve skladu**: Při vytvoření výrobního příkazu s receptem obsahujícím novou surovinu
  - Surovina je automaticky vytvořena ve skladu s množstvím 0 ks, pokud ve skladu jídelny ještě neexistuje
  - Cena je nastavena na 0 (není známa)
  - Surovina je vytvořena v prvním skladu jídelny
  - Prevence vytváření záznamů se zápornými hodnotami
  - Zajištění, že všechny potřebné suroviny jsou viditelné v inventáři
- **Tabulka vygenerovaných výdejek**: Přidána tabulka na stránku `production/vydejky/` pro trvalý přístup k vygenerovaným výdejkám
  - Umožňuje snadnější editaci reálně vydaných položek
  - Zachování historie vygenerovaných výdejek pro budoucí reference
  - Rychlý přehled všech výdejek v systému
- **Template filtr `get_item`**: Nový filtr pro získání hodnoty ze slovníku v Django šablonách
  - Umístění: `apps/core/templatetags/core_filters.py`
  - Použití: `{{ dictionary|get_item:key }}`
  - Vrací prázdný list pokud klíč neexistuje nebo slovník je None
- **Select2 autocomplete pro výběr receptů**: Implementace vyhledávacího pole s našeptávačem v modulu tvorby jídelníčku
  - Integrace knihovny Select2 4.1.0 s Bootstrap 5 témem
  - Česká lokalizace vyhledávacího pole
  - Výrazně zlepšená použitelnost při práci s velkým množstvím receptů (171+)
  - Okamžité vyhledávání podle názvu receptu
  - Klávesová navigace a podpora mobilních zařízení
- **Rozšiřitelnost base šablony**: Přidány bloky `extra_css` a `extra_js` do `base.html`
  - Umožňuje snadné přidání dalších CSS a JavaScript knihoven do jednotlivých šablon
  - Bloky vloženy za Bootstrap CSS a JavaScript pro správné pořadí načítání
- **Uživatelské profily s přiřazením jídelen**: Nový model `UserProfile` pro správu oprávnění uživatelů
  - Model `UserProfile` propojuje uživatele s jídelnami, které smí spravovat
  - Automatické vytváření profilu při registraci uživatele pomocí Django signálů
  - Many-to-Many vztah mezi uživateli a jídelnami
- **Autorizační systém pro jídelny**: Kompletní systém kontroly přístupu k datům podle přiřazených jídelen
  - `CanteenOwnerMixin` - mixin pro class-based views s automatickou filtrací podle jídelen
  - `user_can_access_canteen_object()` - dekorátor pro function-based views
  - Superuživatelé mají přístup ke všem jídelnám
  - Běžní uživatelé vidí pouze data z přiřazených jídelen
- **Strukturované logování**: Implementace loggeru pro sledování chyb a bezpečnostních událostí
  - Logování autorizačních selhání
  - Logování chyb v AJAX endpointech
  - Detailní záznamy s traceback pro debugging

### Changed
- **Zjednodušení formuláře receptů**: Odstraněno pole "Základní počet porcí"
  - Recepty se nyní vždy počítají na 1 porci (databázově default=10, ale v UI skryto)
  - Upraven layout formuláře pro lepší využití prostoru (název a kategorie vedle sebe)
- **Konfigurace statických souborů**: Aktualizováno nastavení `STATICFILES_DIRS` v `settings.py` pro správnou podporu vlastních statických souborů (obrázků)
- **PDF výdejky optimalizované pro černobílý tisk**: Upraveno generování PDF dokumentů výdejek
  - Veškeré prvky generovány pouze v černobílých barvách
  - Zajištění dobré čitelnosti i na černobílých tiskárnách
  - Optimalizace kontrastu a čitelnosti textu pro ČB tisk
- **Vylepšená čitelnost sekce "Skutečně vydáno"**: Změněn vzhled PDF výdejek
  - Odstraněno pruhované pozadí v sekci "Skutečně vydáno" pro lepší čitelnost
  - Jednodušší a přehlednější layout pro vyplňování skutečně vydaných množství
- **Filtrování položek podle skladu jídelny**: Při generování PDF výdejky se nyní filtrují položky
  - Blokují se pouze položky ze skladu přidruženého k dané jídelně
  - Ostatní sklady se při generování výdejky neberou v úvahu
  - Přesnější řízení zásob podle jednotlivých jídelen
- **Redesign stránky editace jídelníčku**: Předělání z kartové struktury na tabulkovou
  - Stránka `/production/jidelnicky/<id>/` nyní používá tabulkový layout konzistentní se seznamem výrobních příkazů
  - **MenuPlanDetailView** (`apps/production/views.py`):
    - Přidána logika pro seskupení výrobních příkazů podle data
    - Nový context `orders_by_date` - slovník ve formátu `{datum: [seznam příkazů]}`
    - Optimalizace dotazů pomocí `select_related('recipe', 'menu_plan')` a `prefetch_related('portion_variants')`
  - **Šablona `menu_detail.html`**:
    - Změna z karet na tabulku s 5 sloupci: Den (rowspan), Jídlo, Varianty porcí, Efektivně, Akce
    - Zjednodušené CSS - odstraněny styly specifické pro karty
    - Prázdné dny se zobrazují s tlačítkem "Přidat" napříč celým řádkem
    - Vizuální oddělovače mezi dny
    - Zachování všech JavaScript handlerů s původními CSS třídami
- **Přidávání jídel do jídelníčku**: Při přidávání nového jídla do jídelníčku lze nyní rovnou definovat více variant porcí (např. malé a velké porce)
  - Nový modal `addMealModal` s podporou dynamického přidávání variant
  - Upravený view `add_meal_to_menu` podporuje pole variant místo jednoho koeficientu
  - Automatické vytvoření všech variant `ProductionOrderPortionVariant` při přidání jídla
- **Generování výdejky dne**: Aktualizováno pro práci s novým systémem variant porcí
  - View `daily_picking_list` počítá množství surovin ze všech variant porcí každého výrobního příkazu
  - Šablony `daily_picking_list.html` a `daily_picking_list_pdf.html` zobrazují varianty porcí místo `portions_adult` a `portions_child`
  - Celkový počet porcí je nyní součet efektivních porcí ze všech variant
  - Detail použití suroviny zobrazuje varianty ve formátu "30×1.0 + 20×0.75"
- **Všechny views modulu production**: Přepracovány pro podporu víceuživatelského prostředí
  - `MenuPlanListView`, `MenuPlanCreateView`, `MenuPlanDetailView`, `MenuPlanDeleteView` - použití `CanteenOwnerMixin`
  - `ProductionOrderListView`, `ProductionOrderCreateView`, `ProductionOrderUpdateView`, `ProductionOrderDeleteView` - použití `CanteenOwnerMixin`
  - AJAX views - použití `@user_can_access_canteen_object` dekorátoru
  - Filtrace jídelen v seznamech podle uživatelských oprávnění
  - Předávání uživatele do formulářů pro validaci přístupu
- **RecipeIngredient model**: Přidán explicitní `related_name="recipeingredient_set"`
  - Umožňuje přímý přístup k normám receptu: `recipe.recipeingredient_set.all()`
  - Zlepšuje čitelnost a kompatibilitu kódu
- **Transakční bezpečnost**: Přidány `@transaction.atomic` dekorátory pro všechny operace měnící data
  - Zajišťuje konzistenci dat při selhání části operace
  - Ochrana před částečnými změnami v databázi
- **Zpracování chyb v AJAX views**: Přepracováno pro lepší robustnost
  - Explicitní validace HTTP metod
  - Specifické zachytávání výjimek místo obecného `Exception`
  - Strukturované error handling s logging
  - Konzistentní JSON error responses

### Fixed
- **Ošetření nedostupných položek na skladě**: Implementováno řešení pro případ, kdy položky na blokaci nejsou na skladě
  - Systém korektně zpracovává situace s nedostatečnými zásobami
  - Upozornění nebo alternativní handling při nedostupnosti surovin
  - Prevence chyb při generování výdejek s chybějícími položkami
- **Zobrazení efektivních porcí**: Opraveno zobrazení počtu efektivních porcí v tabulce jídelníčku
  - Přidána `@property total_effective_portions` do modelu `ProductionOrder` (dříve jen metoda `get_total_effective_portions()`)
  - Aktualizovány šablony `daily_picking_list.html` a `daily_picking_list_pdf.html` na použití property místo metody
  - Nyní se správně zobrazuje číslo, ne jen text "porcí"
- **Tlačítko pro přidání jídla k dni**: Opravena CSS třída v JavaScript handleru
  - Handler hledal `.open-add-meal-modal`, ale HTML používalo `.add-meal-to-day-btn`
  - Změna selektoru v `menu_detail.html` na řádku ~412
  - Odstraněno nefunkční tlačítko `bulkAddMealBtn` z hlavičky (funkce duplikována tlačítky u jednotlivých dnů)
- **Formuláře pro jídelníčky a výrobní příkazy**: Opravena chyba při vytváření nového jídelníčku
  - Formuláře `MenuPlanForm`, `ProductionOrderForm` a `ProductionOrderFormAdvanced` nyní správně přijímají argument `user`
  - Implementována filtrace jídelen podle uživatelských oprávnění přímo ve formulářích
  - Uživatelé vidí v select boxech pouze jídelny, ke kterým mají přístup

### Removed
- **Rychlé stažení výdejky ze seznamu jídelníčků**: Odstraněna sekce pro stažení výdejky na konkrétní den
  - Odstraněn formulář s výběrem data a jídelny z `menu_list.html`
  - Odstraněna JavaScript funkce `setToday()`
  - Funkce je stále dostupná v jiných částech aplikace

### Security
- **Kontrola přístupu k jídelnám**: Implementována granulární kontrola přístupu na úrovni objektů
  - Uživatelé nemohou zobrazit ani upravovat data z jiných jídelen
  - Ochrana na úrovni views i querysetů
  - Validace oprávnění před každou operací
- **AJAX endpoint security**: Všechny AJAX endpointy chráněny autorizací
  - Validace přístupu k menu plánům a výrobním příkazům
  - HTTP 403 response při pokusu o neoprávněný přístup
  - Logging bezpečnostních událostí

### Technical Details
- **Type hints**: Přidány type hints pro lepší type safety
  - Použití `TYPE_CHECKING` pro import typů
  - Anotace návratových typů metod
  - Cast operace pro Django User objekt
- **Migrace databáze**:
  - `0003_alter_recipeingredient_recipe_userprofile.py` - vytvoření UserProfile modelu a úprava RecipeIngredient
  - `0008_migrate_orders_to_menu_plans.py` - migrace na menu-first architekturu
    - Automatická migrace všech `ProductionOrder` bez `menu_plan` do nově vytvořených jídelníčků
    - Seskupení výrobních příkazů podle kombinace (jídelna, datum)
    - Validace existence `canteen` u všech migrovaných záznamů
    - Management command `check_orphan_orders` pro kontrolu dat před migrací
    - Podpora rollback s automatickým vymazáním vytvořených jídelníčků
    - Detailní dokumentace v `apps/production/migrations/MIGRATION_0008_README.md`

## [0.3.0] - 2025-10-27

### Added
- **Systém kategorií receptů**: Nový model `Category` pro organizaci receptů podle kategorií z receptáře (P1, P2, HJ, PO atd.)
- **Konverze jednotek**: Automatický převod mezi receptovými (g, ml) a skladovými (kg, l) jednotkami
  - Nová pole v modelu `Ingredient`: `base_unit`, `recipe_unit`, `conversion_factor`
  - Metody `convert_to_base_unit()` a `convert_to_recipe_unit()`
- **Management command `import_recipes_xml`**: Import receptů z XML souboru
  - Automatické vytváření chybějících surovin s detekcí správných jednotek
  - Import 171 receptů a ~150 surovin z `docs/recipebook.xml`
  - Parametry: `--clear` (vymazat existující), `--update` (aktualizovat)
- **Koeficient velikosti porce**: Flexibilní úprava velikosti porcí (např. 0.5 pro poloviční, 1.5 pro větší)
  - Nové pole `portion_coefficient` v modelu `ProductionOrder`
- **Kódy receptů**: Pole `code` v modelu `Recipe` pro identifikaci receptů z XML
- **Referenční počet porcí**: Pole `base_portions` v modelu `Recipe` (obvykle 10)
- **České formátování čísel**: Kompletní lokalizace pro desetinná čísla
  - Custom widget `DecimalInputWidget` s podporou čárky jako oddělovače
  - Template filtry `format_decimal` a `format_price`
  - Automatické odstranění zbytečných koncových nul
  - Podpora až 3 desetinných míst
- **CRUD pro sklady**: Kompletní správa skladů
  - Nové views: `WarehouseListView`, `WarehouseCreateView`, `WarehouseUpdateView`, `WarehouseDeleteView`
  - URL cesty: `/inventory/warehouses/`, `/inventory/warehouses/add/`, apod.
  - Šablony s Bootstrap 5 designem
- **Filtrování skladových položek**: Možnost filtrovat zásoby podle jednoho nebo více skladů najednou
- **Lokalizační soubory**: `locale/cs/formats.py` pro české formáty data a čísel

### Changed
- **Zjednodušení modelu `RecipeIngredient`**: 
  - Odstraněna pole `quantity_adult` a `quantity_child`
  - Přidáno jediné pole `quantity_per_portion` (množství na 1 porci)
  - Přidáno pole `notes` pro poznámky k surovině
- **Aktualizace výpočtu ceny**: `Recipe.calculate_portion_price()` nyní podporuje koeficient porce
  - Nová signatura: `calculate_portion_price(canteen, portions=1, portion_coefficient=1.0)`
  - Návratová hodnota: `{'total': ..., 'per_portion': ...}`
- **Optimalizace databázových dotazů**: 
  - Použití `select_related()` pro snížení počtu SQL dotazů ve views
  - Prefetch pro agregované hodnoty (počty položek ve skladech)
- **Aktualizace formulářů**: Všechny views nyní používají vlastní form classes s custom widgety
  - `RecipeForm`, `RecipeIngredientForm`, `IngredientForm` v `apps/core/forms.py`
- **Vylepšení admin rozhraní**: 
  - Přidán `CategoryAdmin` pro správu kategorií
  - Aktualizace `RecipeAdmin`, `IngredientAdmin`, `ProductionOrderAdmin` pro nová pole
  - Inline editace `RecipeIngredientInline` s novými poli

### Fixed
- **Exponenciální zápis čísel**: Opraveno zobrazování větších celých čísel (100, 1000) - místo exponenciálního zápisu (1E+2) se zobrazí normálně (100)
- **Formátování desetinných čísel**: Odstranění zbytečných koncových nul při zachování přesnosti

### Technical Details
- **Migrace databáze**:
  - `core/0002_category_...`: Vytvoření Category, rozšíření Ingredient a Recipe, změna RecipeIngredient
  - `production/0004_productionorder_portion_coefficient_...`: Přidání portion_coefficient
- **Nové moduly**:
  - `apps/core/widgets.py`: Custom widgety pro formuláře
  - `apps/core/forms.py`: Formulářové třídy
  - `apps/core/templatetags/core_filters.py`: Template filtry pro formátování
  - `apps/core/management/commands/import_recipes_xml.py`: Import z XML
- **Aktualizované šablony**:
  - `templates/core/recipe_form.html`: Nová struktura formuláře s novými poli
  - `templates/production/order_detail.html`: Použití custom filtrů
  - `templates/production/daily_picking_list.html`: České formátování čísel
  - `templates/inventory/stock_list.html`: Filtrování a české formátování
  - `templates/inventory/warehouse_*.html`: Nové šablony pro správu skladů

## [0.2.0] - 2025-10-XX

### Added
- Modul `production` pro plánování výroby
- Modul `reports` pro reporty
- MenuPlan model pro plánování jídelníčků
- PickingList model pro výdejky surovin

### Changed
- Aktualizace Django na verzi 4.2.25
- Přechod na Bootstrap 5

## [0.1.0] - 2025-10-XX

### Added
- Základní struktura Django projektu
- Modul `core` pro recepty a suroviny
- Modul `inventory` pro skladové hospodářství
- Modul `canteens` pro správu jídelen
- Admin rozhraní pro všechny moduly
- Přihlašování uživatelů

[Unreleased]: https://github.com/dreryos/spiz/compare/v0.9.0...HEAD
[0.9.0]: https://github.com/dreryos/spiz/compare/v0.3.0...v0.9.0
[0.3.0]: https://github.com/dreryos/spiz/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/dreryos/spiz/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/dreryos/spiz/releases/tag/v0.1.0
