# 1. Architektura informačního systému

[Rozcestník](README.md) · [L2 →](02-sluzby.md)

*Lecture 1 · lecture1-1p.pdf · čísla stran podle prezentace*

## Jeden systém, šest různých otázek · s. 3–7

**Co všechno se stane po kliknutí na Objednat?** Jediným diagramem všechno přehledně nepopíšeš. Pohled říká, co právě zkoumáš. Úroveň abstrakce říká, jak konkrétně to popisuješ. (3–15)

| Pohled | Otázka nad stejným nákupem |
|---|---|
| Enterprise | Které aplikace spolupracují? CRM zná zákazníka, OMS řídí objednávku, billing účtuje. |
| Procesní | V jakém pořadí ověřím zákazníka, přijmu objednávku a vystavím účet? |
| Funkční | Kdo poskytuje operaci založení objednávky? |
| Datový | Co znamená stav objednávky a jak souvisí se zákazníkem? |
| Softwarový | Která služba volá které rozhraní? |
| Hardwarový | Na kterých strojích běží aplikace a databáze? |

Na konceptuální úrovni potřebuji evidovat nákup. Logicky popíšu objednávku, položky a vazby. Fyzicky určím konkrétní tabulky a umístění databáze. Zákaznická organizace určuje potřebu a akceptační kritéria, integrátor navrhuje a dodává řešení. Enterprise architekt hlídá celek, solution architekt řeší konkrétní návrh.

Při čtení obrázku začni tím, co představuje obdélník. Pokud je to „přijetí objednávky“, šipka může znamenat přechod k další činnosti. U „CRM“ může šipka znamenat výměnu zpráv. U dvou serverů může značit síťové spojení. **Z počtu kroků procesu tedy nelze odvodit počet aplikací ani strojů.** Jedna aplikace může obsloužit víc kroků a jeden krok může vyžadovat spolupráci několika aplikací.

Na pyramidě na s. 7 čti odspodu, komu systém pomáhá. OSS zajišťuje provoz, u operátora například aktivaci služby v síti. BSS podporuje obchodní činnosti jako prodej a účtování. EIS zpřístupňuje informace vedení. OIS podporuje kancelářskou práci napříč podnikem. Vztahy s bankou, dodavateli či dalšími partnery vedou přes hranici organizace. Nejde o schéma fyzického toku každé objednávky.

## Kdo odpovídá za kterou otázku · s. 8–10

Operátor chce zákazníkům umožnit změnu tarifu online. Zákaznická organizace určí požadovaný výsledek a podle čeho řešení převezme. Systémový integrátor navrhne a propojí konkrétní aplikace. Vendor vyvíjí a udržuje obecný produkt použitelný i jinde. Vlastní požadavek operátora tedy může integrátor vyřešit konfigurací produktu nebo doplněním integrace.

| Role | Otázka nad změnou tarifu | Výstup |
|---|---|---|
| Enterprise architect | Který ze dvou systémů má být dlouhodobým zdrojem údajů o zákazníkovi? | Mapa aplikací, cílový stav a plán změn |
| Solution architect | Jak propojit portál, objednávky, síť a účtování pro tuto změnu? | Návrh celého řešení, rozhraní a datové toky |
| Technical architect | Kolik instancí potřebujeme a jak změříme chování při špičce? | Technický návrh nasazení a výkonové ověření |

Specializace technického architekta se pozná podle problému. Cloud řeší umístění a migraci, data správu a tok informací, API jednotnost rozhraní, security ochranu a identity, DevOps cestu od změny k nasazení a monitorování.

## Rozbor telco příkladu Order to Cash · s. 12–19

Na s. 13 je proces, na s. 15 struktura objednávky a na s. 18 komunikace aplikací. Zkus všechny tři obrázky převyprávět pro změnu tarifu.

1. **Order Capture.** Obsluha v CRM identifikuje zákazníka a zaznamená požadovanou změnu. Zákazník a objednávka jsou odlišné objekty. Jeden zákazník může podat víc objednávek.
2. **Sales Order Fulfillment.** Správa objednávek převezme požadavek. Z hlavičky zná zákazníka, z položek pozná, co přidat, změnit nebo odstranit. Operace na položce má vlastní význam. Smazání celé objednávky by mělo jiný účinek.
3. **Provision Order.** V síti má skutečně dojít ke změně služby. Uložený záznam v CRM ještě nedokazuje její aktivaci.
4. **Bill Fulfillment Order.** Účtování potřebuje znát zákazníka i skutečně provedenou změnu. Proto se v sekvenčním diagramu objevuje vedle toku objednávky samostatná synchronizace zákazníka.
5. **Update Order.** Stav objednávky se musí vrátit tam, kde jej obsluha vidí. Selže-li tento krok po aktivaci, mohou existovat dva různé pohledy na výsledek.

V sekvenčním diagramu plyne čas shora dolů. Svislá linie patří účastníkovi, vodorovná šipka přenáší zprávu. Na s. 18 poznáš prostředníka AIA mezi aplikacemi. Při čtení si označ místo vzniku požadavku, místo změny dat a cestu výsledku zpět. Pro pochopení stačí rozpoznat, proč se před účtováním přenášejí zákaznická data.

**Integrace** spojuje aplikace do procesu, třeba od objednávky po inkaso (Order to Cash). Syntakticky správný JSON s částkou 100 obě strany přečtou. Jestli jedna čeká koruny a druhá haléře, chybí shoda v doménové sémantice. Rozhraní stanoví dohodu, mediátor může přeložit odlišné reprezentace. Separation of concerns oddělí odpovědnosti tak, aby změna prezentace nevyžadovala přepis účtování. (14–24)

EAI propojuje aplikace uvnitř podniku. B2B překračuje hranici podniků. Rozhoduje hranice odpovědnosti, nikoli to, zda zpráva jde přes internet. Stejná objednávka může nejdřív projít EAI mezi CRM a OMS a potom B2B směrem k externímu partnerovi.

## Rozhraní jako hranice změny · s. 21–24

U zákaznického API si polož čtyři otázky. Které údaje posílám a co znamenají (data)? Jak zákazníka načtu nebo založím (funkce)? V jakém stavu to smím udělat (proces)? Jak se připojím a ověřím (technika)? Třeba GET /customers/42 vyjadřuje operaci nad konkrétním zdrojem. HTTPS a autentizace určují podmínky přístupu. Záměna úložiště může být pro klienta neviditelná, pokud všechny čtyři dohody zůstanou v platnosti.

Prezentace sbírá vstup a zobrazuje výsledek. Aplikační vrstva prosazuje pravidla změny tarifu. Datová část uchovává záznamy a hlídá jejich integritu. Tato dělba odpovědnosti dává smysl i na jednom stroji. Teprve při rozložení mezi stroje přibude komunikace a možnost, že protistrana nebude dosažitelná.

## Vývoj nasazení a cena každého kroku · s. 26–32

Výchozí monolit na s. 26 je historický příklad samostatné aplikace. Vstup, pravidla i data leží na jednom počítači. Dobře ukazuje, proč je obtížné zajistit více uživatelům stejná data a distribuovat změny. Monolit dnes může běžet i na serveru v deseti kopiích. Rozhodující je, které části se musí vydávat společně.

- U dvouvrstvé varianty ze slidů má tlustý klient prezentaci i logiku a všichni sdílejí DB. Změnu logiky musíš roznést ke klientům.
- Ve třech vrstvách přebírá logiku aplikační server. Klient se ztenčí, server ale může omezit výkon. Další vrstvy mohou zprostředkovat komunikaci, směrování a integraci. Middleware může rozdělovat zátěž (LB), přenášet zprávy nebo převádět protokoly.
- Centralizovaný server bez náhrady je jediný bod selhání. V P2P mohou práci převzít další uzly. U klient/server řešíš dostupnost třeba replikací serverové části. (21)

| Pozorovaný problém | Zásah | Co tím zůstane otevřené |
|---|---|---|
| Lokální instalace mají různé kopie dat | Společný DB server | Aktualizace logiky tlustých klientů |
| Nové cenové pravidlo musím roznést na všechny stanice | Přesun pravidla na aplikační server | Dostupnost a kapacita tohoto serveru |
| Každý pár aplikací převádí zprávy zvlášť | Sdílený mediátor v middleware | Správa společné komponenty a její kapacita |
| Vytížená je pouze fakturace | Samostatně nasaditelná fakturace | Dohoda o datech a řešení částečných poruch |

Middleware rozliš podle účelu. Fronta tlumí náraz práce, balancer vybírá instanci, procesní server řídí pořadí kroků, registr pomáhá službu najít, mediátor sjednocuje formáty a gateway může ověřovat přístup. Přidání prostředníka má smysl, když pojmenuješ konkrétní problém, který přebírá.

## Ověř si porozumění

<details><summary>Na Kubernetes běží tři kopie jednoho ERP. Máme mikroslužby?</summary>

Máme replikaci a možnost nahradit vadnou instanci. Pokud se objednávky i fakturace vydávají jako jeden celek, pořád nasazujeme monolit. Zeptej se, zda lze samostatně vydat a škálovat jen fakturaci. (30–31)

</details>

<details><summary>Na síti už je nový tarif, v portálu stále svítí „zpracovává se“. Kde začneš?</summary>

Porovnám výsledek provisioningu se stavem v OMS a pak s CRM. Pokud OMS změnu eviduje, hledám přerušení zpětné komunikace do portálu. Opakování aktivace naslepo by mohlo zopakovat již provedenou práci.

</details>

<details><summary>Zákaznické API vrací stejný JSON, ale identifikátor už označuje smlouvu. Co se rozbilo?</summary>

Syntaxe zůstala platná. Změnila se sémantika a klient může načíst údaje o jiném objektu. Je třeba opravit smluvený význam nebo dohodnout jednoznačné mapování.

</details>

<details><summary>Proč nestačí nakreslit tři vrstvy a prohlásit systém za vysoce dostupný?</summary>

Schéma vrstev vysvětluje rozdělení práce. Pro dostupnost potřebuji vědět, kde běží kopie, jak poznáme poruchu a kdo převezme práci včetně potřebného stavu.

</details>

---

[Rozcestník](README.md) · [L2 →](02-sluzby.md)
