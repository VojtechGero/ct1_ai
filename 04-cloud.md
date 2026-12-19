# 4. Cloud

[Rozcestník](README.md) · [← L3](03-mikrosluzby.md) · [L5 →](05-kontejnery.md)

*Lecture 4 · lecture4-1p.pdf · čísla stran podle prezentace*

## Kapacita v čase · s. 3–10

**Proč si výkon pronajmout?** Nákup na špičku znamená počáteční investici (CAPEX) a volnou kapacitu mimo špičku. U průběžně měřené služby se náklady přesouvají k provozu (OPEX). Samoobsluha na vyžádání, přístup po síti, sdílený fond zdrojů, rychlá elasticita a měření spotřeby umožní kapacitu přidat i vrátit. Výsledná cena závisí na využití. (4–10)

V grafu poptávky si představ dvě křivky. První říká, kolik kapacity právě potřebuješ. Druhá, kolik jí máš připravené. Mezera nad poptávkou je zaplacená nevyužitá kapacita. Tam, kde poptávka přesáhne nabídku, hrozí čekání nebo odmítnutí práce. Cloud umožní druhou křivku průběžně posouvat, ale vytvoření VM či kontejneru chvíli trvá. Žádost o další kapacitu ještě neznamená, že je dostupná zákazníkům.

**Modelový výpočet.** Po 22 hodin potřebuje obchod dva stejně velké servery, další dvě hodiny deset. Při kapacitě napevno na špičku drží 10 × 24 = 240 serverohodin. Při ideálním přizpůsobení potřebuje 22 × 2 + 2 × 10 = 64 serverohodin. Rozdíl 176 serverohodin je rozdíl v přidělené kapacitě. Pro výpočet ceny bys ještě potřeboval znát sazby a další účtované zdroje. Pokud i v cloudu necháš všech deset VM běžet celý den, tato úspora nevznikne.

### Pět vlastností poznaných ze situace

| Co pozoruješ | Vlastnost | Proč záleží na architektuře |
|---|---|---|
| Tým získá VM voláním API bez zásahu operátora | On-demand self-service | Přidání prostředků lze automatizovat |
| Službu lze využít po síti z různých klientů | Broad network access | Klient zná přístupový bod, fyzické umístění může být skryté |
| Uvolněnou kapacitu dostane další zákazník | Resource pooling | Špičky různých zákazníků se mohou časově doplňovat |
| Po skončení kampaně vrátím přidané instance | Elasticita | Náklady a velikost prostředí lze přizpůsobovat zátěži oběma směry |
| Vidím objem použitých nebo přidělených zdrojů | Measured service | Musím rozumět tomu, co přesně poskytovatel účtuje |

Škálovatelnost hodnotí, jestli aplikace s větší kapacitou dokáže obsloužit víc práce. Elasticita se projeví v čase tím, jak kapacita následuje potřebu. Systém může škálovat přidáním serverů, ale ruční tříměsíční nákup mu rychlou elasticitu nedá.

## Model služby podle toho, co předávám poskytovateli · s. 12–17

| Model | Co dodávám nebo spravuji já (12–17) |
|---|---|
| On-premises | Celý systém včetně fyzické infrastruktury |
| IaaS | OS virtuálního stroje, middleware, aplikaci a data |
| CaaS | Image, konfiguraci a škálování workloadu. U spravovaného K8s může zůstat volba workerů. |
| PaaS | Aplikaci a data, platforma zajistí běhové prostředí |
| FaaS | Funkci a událost, která ji spustí |
| SaaS | Používám a nastavuji hotovou aplikaci |

### Jeden obchod, pět různých předání odpovědnosti

1. **IaaS.** Potřebuji vlastní systémovou instalaci. Vyberu velikost VM, síť a disk. Poskytovatel zajistí virtualizaci a hardware. Aktualizaci hostovaného OS i runtime řeší můj tým. Za spuštěnou VM se účtuje čas i tehdy, když právě nepřijímá objednávky.
2. **CaaS.** Dodávám stejnou image jako při lokálním testu. U spravovaného clusteru se poskytovatel stará o řídicí část a tým může pořád platit celé worker uzly. V serverless variantě kontejnerů nemusím uzly vybírat a účtují se třeba vCPU-sekundy a GB-sekundy běhu.
3. **PaaS.** Dodám aplikaci pro podporovaný runtime. Platforma ji sestaví a nasadí, může zajišťovat škálování i rozdělení zátěže. Získávám méně provozních úkolů, ale musím se vejít do nabídky platformy. Spravovaná DB může podobně převzít provoz databáze a zálohy.
4. **FaaS.** Po nahrání fotografie zboží událost spustí zmenšení obrázku. Mezi událostmi může kapacita klesnout na nulu. První volání pak může čekat na inicializaci (cold start). Výsledek ukládám mimo funkci. Předem ověřím dobu běhu, vazbu na konkrétní spouštěče a účtování za počet volání a spotřebovaný čas s přidělenou pamětí.
5. **SaaS.** Pro obchodní tým pořídím hotové CRM. Nastavím uživatele a procesy, případně použiji jeho API. Typická jednotka je uživatel za měsíc. Dodavatel CRM přitom může provozovat svou aplikaci přes CaaS.

Serverless je širší pojem než FaaS. Podstatné je, že zákazník neplánuje a nespravuje jednotlivé servery. I kontejner nebo databáze mohou být nabízeny tímto způsobem.

## Pro koho je prostředí a kdo s kým sdílí prostředky · s. 10 a 19–23

Model nasazení řeší, komu cloud slouží. Public je nabízen veřejnosti, private jedné organizaci, community skupině organizací. Hybrid propojuje různá prostředí, multi-cloud využívá více cloudových poskytovatelů. Sovereign cloud řeší jurisdikci nad daty a provozem. (10)

**Multitenancy** (19–23). Tenant je zákazník sdíleného systému. Společná tabulka s identifikátorem tenanta je levná, ale chybějící filtr může odhalit cizí řádky. Pravidla přístupu lze vynutit v DB. Vlastní schéma oddělí tabulky. Samostatná DB usnadní izolovanou obnovu za vyšší provozní cenu. Izolaci dat řeš zvlášť od izolace procesů pomocí kontejnerů nebo VM.

### Dvě různá selhání izolace

Představ si, že firma A i B mají objednávku číslo 1. Dotaz pouze podle čísla 1 je v jedné tabulce nejednoznačný. Přístup musí být omezen také identitou tenanta odvozenou z důvěryhodného kontextu přihlášení. Kontrola musí platit při čtení, změně i mazání. Row-level security může toto pravidlo vynutit u samotných řádků.

Když A spustí hromadný export a B se zpomalí, jde o **noisy neighbour**. Data mohla zůstat dokonale oddělená. Najdi sdílený omezený prostředek. Je-li to CPU kontejneru, pomůže řízení spotřeby. Pokud se oba exporty potkají v jediné přetížené DB, samotný přesun aplikací na dva hostitele neřeší příčinu.

| Volba | Výhoda | Cena nebo omezení |
|---|---|---|
| Jedna aplikace, společné tabulky | Jedno vydání a společná změna schématu | Důsledná izolace každého přístupu k řádkům |
| Schéma na firmu | Oddělené tabulky v jedné DB | Migrace schémat opakuji pro firmy |
| DB na firmu | Samostatná obnova a volba umístění | Víc zdrojů a správy |
| Kontejner na firmu | Vlastní procesy a limity, rychlé spuštění | Společné jádro hostitele |
| VM na firmu | Vlastní jádro a izolace hypervizorem | Režie samostatného OS |

První tři řádky popisují uspořádání dat. Poslední dva běhové prostředí. Lze je kombinovat podle požadavků.

## Edge jako rozdělení práce · s. 25–27

Nakresli zařízení → lokální uzel → cloud. U každé šipky řekni, jaká data přes ni musejí projít a co se stane, když se přeruší.

- **Ostrava.** Čtyřicet kamer po 8 Mb/s dává 320 Mb/s před započtením režie. Lokální analýza může odesílat jen události a souhrny. Velikost úspory závisí na četnosti a velikosti událostí.
- **Liberec.** Průmyslový protokol lze ukončit v místní bráně a údaje posílat dál přes HTTPS nebo MQTT. Pro řídicí smyčku rozhoduje i kolísání odezvy. Nízký průměr nezaručuje včasný výsledek v každém cyklu.
- **Brno.** Nemocnice může zpracovat citlivá data na místě a mimo areál poslat jen potřebné agregace. Starší zařízení nemusí být přímo dostupná z internetu.
- **Praha.** Prodejna při výpadku linky pokračuje v místních operacích. Uzel dočasně uchová data a po obnovení spojení je synchronizuje. Cloud dál zpracovává přehled za všechny pobočky.

## Ověř si porozumění

<details><summary>Továrna musí fungovat i při výpadku linky do Frankfurtu. Kam dáš řízení a proč? (25–27)</summary>

Řídicí smyčku ponech blízko strojů na edge. Zůstane autonomní a odpadne cesta do regionu při každém rozhodnutí. Do cloudu mohou později odejít souhrny. U videa rozhoduje také objem přenosu, u nemocnice umístění citlivých dat.

</details>

<details><summary>Jeden dodavatel provozuje hotelový systém pro sto hotelů. Je to automaticky multi-cloud?</summary>

Jedná se o více tenantů, pokud sdílejí prostředky aplikace a každý má své uživatele a data. Multi-cloud popisuje využití více poskytovatelů. Počet zákazníků o tom nic neříká.

</details>

<details><summary>Proč může být první požadavek po hodině klidu pomalý, i když databáze odpovídá rychle?</summary>

Při škálování na nulu se nejprve musí připravit běhové prostředí. Změř dobu inicializace odděleně od práce funkce a jejího přístupu do DB.

</details>

<details><summary>Aplikace potřebuje vlastní runtime, ale tým nechce spravovat uzly. Jak obhájíš volbu?</summary>

Vlož runtime do image a zvaž serverless kontejnery. Samotné označení managed Kubernetes ještě neurčuje, kdo vybírá a platí worker uzly.

</details>

---

[Rozcestník](README.md) · [← L3](03-mikrosluzby.md) · [L5 →](05-kontejnery.md)
