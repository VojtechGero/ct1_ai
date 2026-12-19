# 9. Výkon a vysoká dostupnost

[Rozcestník](README.md) · [← L8](08-site.md) · [Zkouška nanečisto →](zkouska.md)

*Lecture 9 · lecture9-1p.pdf · čísla stran podle prezentace*

## Co musí přežít výpadek · s. 4–6

**Začni tím, co pozoruje klient.** (4–13) Škálovatelnost je schopnost zvládnout větší zátěž přidáním výkonu jedné instance (vertikálně) nebo dalších kopií (horizontálně). Dostupnost vyjadřuje, zda služba funguje v potřebném okamžiku. Failover potřebuje náhradu v jiné poruchové doméně, detekci selhání, přesměrování a dostupný stav. Tři Pody na jediném stroji nepřežijí jeho výpadek.

Při vertikálním škálování se lze obejít bez rozdělení práce mezi více procesů. Narazíš ale na velikost dostupného stroje. Horizontální škálování přidává další instance. Vyžaduje rozdělení provozu a dostupný stav, jinak nová kopie nedokáže pokračovat v práci. Pokud vše končí u stejné pomalé databáze, přidáním HTTP serverů ji nezrychlíš.

Představ si tři Pody, každý zvládá 100 požadavků/s. Běžný příchod je 240/s. Při ztrátě jednoho zbude 200/s. Služba ještě odpovídá, ale provoz ji přetíží. Pro přežití výpadku jedné kopie při této zátěži potřebuješ v ideálním rovnoměrném modelu alespoň čtyři. Při poruše celého uzlu ještě záleží na umístění těchto kopií.

- Rozlož Pody mezi uzly a případně zóny pomocí pravidel rozdělení a anti-affinity.
- Kontrolami zjisti, které instance mohou obsluhovat. Service přesměruje nové spojení ke zdravé kopii. Ta potřebuje přístup ke stavu uživatele.
- Při plánované údržbě může PodDisruptionBudget omezit počet současně dobrovolně odstavených Podů. Nezabrání fyzickému výpadku uzlu.
- Ověř celý řetězec včetně DB a vstupu. Výhoda redundantních API je omezená, pokud jediný nutný backend nemá náhradu.

## SLI, SLO, SLA a dopad na uživatele · s. 5 a 8–12

- SLI je měřená veličina, třeba podíl úspěšných požadavků. SLO je její cíl. SLA je dohoda se zákazníkem včetně následků nedodržení. U časové dostupnosti platí povolený výpadek = délka období × (1 − dostupnost).
- RED sleduje Rate (požadavky za sekundu), Errors (chyby) a Duration (doby odezvy). p95 = 400 ms znamená, že přibližně 95 % požadavků skončilo do 400 ms. Zbytek může být mnohem pomalejší.
- Throughput je dokončená práce za čas. Při saturaci úzkého místa už vyšší příchod nemusí zvýšit throughput. Místo toho roste fronta a latence.

### Tři výpočty, které používají různý jmenovatel

1. **Časová dostupnost.** Třicet dnů má 43 200 minut. Cíl 99,9 % dovoluje 43,2 minuty výpadku. Při 99,99 % zbývá 4,32 minuty, tedy 4 minuty a 19,2 sekundy. Každá další devítka zmenší přípustný výpadek na desetinu. Zaokrouhlená tabulka ve slidech používá přibližnou délku měsíce.
2. **Chybový rozpočet.** Z deseti milionů volání smí při cíli 99,9 % selhat 10 000. Po 7600 selháních zbývá 2400 při daném celkovém počtu. Stejně dlouhý výpadek ve špičce a v noci může spotřebovat různý počet požadavků.
3. **Závislé kroky v řetězci.** Pokud nákup potřebuje všechny tři služby a jejich dostupnosti jsou statisticky nezávislé, pravděpodobnost úspěchu je 0,999³ = 0,997002999, přibližně 99,70 %. Bez předpokladu nezávislosti nelze součin automaticky použít. Nepovinné doporučení zboží navíc nemusí určovat úspěch objednání.

### Jak se může zákazníkovi zhoršit odezva, když se medián nezměnil?

Devadesát devět požadavků trvá 100 ms a jeden 10 000 ms. Průměr je (99 × 100 + 10 000) / 100 = 199 ms. Medián stále 100 ms. Průměr neukazuje, že jediný zákazník čekal deset sekund. Při zkoušce popiš, kolik měření je pod zadanou hranicí a jak se chovají nejpomalejší.

Stránka čeká na všech dvacet souběžných odpovědí. Každé volání má nezávisle 1% pravděpodobnost pomalé odpovědi. Pravděpodobnost, že všech dvacet bude rychlých, je 0,99²⁰ ≈ 81,79 %. Alespoň jedno pomalé volání zasáhne asi **18,21 % stránek**. Proto má smysl měřit také odezvu celého uživatelského kroku.

## Průchod serverem a modely I/O · s. 13–19

**Proč může být CPU volné a služba pomalá?** (13–21) U blokujícího I/O drží požadavek vlákno i při čekání na DB. Neblokující I/O dovolí během čekání obsloužit jinou práci. Muxer spravuje síťové sockety, fronta drží čekající práci a pool omezuje počet současně pracujících vláken. Prověř i odchozí volání. Vyčerpání DB poolu zdrží vstupní požadavky.

### Čtyři klienti, tři vlákna, pomalá databáze

Při blokujícím zpracování získají R1, R2 a R3 po vláknu. Všechna čekají na DB. R4 se nedostane na řadu, přestože procesor téměř nepracuje. Větší pool umožní další souběh jen do chvíle, než se vyčerpají jiné prostředky. Za vlákno platíš zásobníkem a přepínáním kontextu.

V event loop modelu odešle R1 neblokující dotaz a vrátí řízení smyčce. Ta může postupně zahájit R2, R3 i R4. Operační systém hlásí připravené sockety. Při příchodu výsledku R1 smyčka dokončí navazující část. Procesorově náročná operace nebo synchronní čekání uvnitř této jediné smyčky ale zpozdí všechny čekající události. Dlouhou výpočetní práci přesuň na pracovní vlákna.

| Příjem spojení | Odchozí operace | Co čeká |
|---|---|---|
| Vlákno pro každý požadavek | Blokující DB | Vlákno po celou dobu dotazu |
| Neblokující sockety a pracovní pool | Blokující ovladač DB | Síť přijímá další spojení, pracovní vlákna mohou dojít |
| Neblokující smyčka | Asynchronní DB | Rozpracovaný požadavek čeká na událost, smyčka pokračuje |
| Lehká či virtuální vlákna | Volání se synchronním zápisem kódu | Runtime může čekající lehké vlákno odstavit a systémové využít jinde |

Při čtení obrázku odděl muxer obsluhující sockety, frontu přijaté práce, vykonávající pool a nastavenou kapacitu pro konkrétní službu (work manager). Vstup může být neblokující, přesto aplikace spotřebuje všechny pracovníky při volání ven.

## Souběžnost a dimenzování poolů · s. 13 a 19–21

**Littleův zákon** pro ustálený systém je L = λ × W. Počet požadavků současně v systému je průměrná rychlost příchodů za sekundu krát průměrný čas uvnitř v sekundách. Při 200/s a 100 ms dostaneš 20. Po zpomalení na 1 s by pro stejný tok bylo třeba 200. Padesát blokujících vláken s dobou obsluhy 1 s zvládne asi 50/s. Při trvalém příchodu 200/s už fronta bez omezení roste. Pro CPU práci začni kolem počtu jader. Pro DB ověř součet maxim všech poolů napříč replikami.

### Hranice měřeného systému

Při ustáleném toku 400 požadavků/s stráví každý průměrně 120 ms v celé službě, z toho 30 ms drží jedno spojení s DB. Každý požadavek použije právě jedno spojení jednou.

- V celé službě je průměrně 400 × 0,120 = 48 požadavků.
- DB spojení je průměrně obsazeno 400 × 0,030 = 12 současně.
- Pokud čtyři repliky dostávají stejný tok, vychází průměrně 3 obsazená DB spojení na repliku. Nastavit přesně tři by nenechalo rezervu na kolísání.

V každém výpočtu použij průměr pro stejnou část systému jako tok. Nezaměňuj průměrnou dobu obsluhy za p99 ani celou odezvu za dobu držení DB spojení. Dlouhá fronta může vést k velkému počtu požadavků v systému i při stejném počtu pracujících vláken.

**Horní mez.** Databáze přijme 150 spojení, 30 vyhradíme ostatním klientům. Zbývá 120. Osm Podů s poolem 15 vyčerpá celý prostor. Pokud během rollout krátce běží devět Podů, připusť nejvýše ⌊120 / 9⌋ = 13 na Pod, případně omez počet současných kopií. Jde o konzervativní výpočet pro plně obsazené pooly. Další možností je společný pooler.

Omezená fronta a timeout zabrání nekonečnému hromadění práce. Při přetížení může odmítnutí části požadavků ochránit zbytek. Bezhlavé opakování timeoutů přidává zátěž právě ve chvíli, kdy chybí kapacita.

## Kdy se CPU přiděluje a kdy se zastaví · s. 23–25

| Nastavení | Mechanismus | Jak poznám problém |
|---|---|---|
| CPU request | Scheduler počítá s rezervací. Při soutěži určuje relativní váhu. | Příliš vysoký požadavek komplikuje umístění. Na volném uzlu může aplikace čerpat více. |
| CPU limit | Po vyčerpání časové kvóty čekají vlákna na další periodu. | Throttling a špičky latence. Více vláken může kvótu vyčerpat dřív. |
| Memory limit | Omezuje paměť kontejneru. | Při překročení hrozí OOM kill a restart. |
| HPA | Mění počet replik podle měřené hodnoty, cíle a nastaveného minima a maxima. | Pro procentní využití CPU potřebuje CPU request a údaje z metrics API. |

**Váha při soutěži.** Dva plně vytížené kontejnery s requesty 500m a 1000m soutěží bez dalších omezení o CPU. Váhy jsou v poměru 1 ku 2, tedy přibližně třetina a dvě třetiny. Pokud druhý práci nemá, první může využít volnou kapacitu až do svého případného limitu.

**Časová kvóta podle s. 24.** Při limitu 500m a periodě 100 ms je dostupných 50 ms CPU. Kvóta se sčítá přes všechna běžící vlákna. Zkus průběh od začátku periody.

| Reálný čas | Současně pracuje | Odebráno z kvóty | Zbývá |
|---|---:|---:|---:|
| 0–10 ms | 0 | 0 ms | 50 ms |
| 10–30 ms | 1 | 20 ms | 30 ms |
| 30–40 ms | 2 | 20 ms | 10 ms |
| 40–42,5 ms | 4 | 10 ms | 0 ms |
| 42,5–100 ms | čekání na obnovu | 0 ms | 0 ms |

Za předpokladu dostatku jader spotřebují čtyři plně aktivní vlákna další kvótu od t = 100 ms do t = 112,5 ms. Tím vznikají špičky odezvy i na stroji, který má jinak volné CPU.

**Paměť a QoS.** V modelu s. 25 je BestEffort bez requestů i limitů. Guaranteed má u všech kontejnerů CPU i paměť nastavené s rovností požadavku a limitu pro příslušný zdroj. Mezi tím je Burstable. Při nedostatku paměti na uzlu je zranitelný zejména BestEffort a spotřeba nad požadavky. Rozliš tlak na celý uzel od překročení vlastního limitu kontejneru.

## HPA jako zpětná vazba · s. 26–27

**HPA** ve zjednodušeném modelu přednášky počítá ⌈počet replik × aktuální metrika / cíl⌉. CPU využití se vztahuje k requestu. Při spotřebě 300m a requestu 500m je to 60 %. Snížení requestu na 250m změní ukazatel na 120 % při stejné práci.

HPA pravidelně čte metriky a upraví počet požadovaných replik vybraného workloadu. V příkladu přednášky probíhá vyhodnocení po 15 sekundách. Data CPU a paměti zprostředkuje metrics-server, jiné metriky může dodat adaptér. Pod bez odpovídajícího CPU requestu nemá pro procentní výpočet potřebný základ.

**Zadání.** Čtyři stejné Pody žádají každý 500m, spotřeby jsou 300m, 400m, 500m a 600m. Předpokládej dostatečné limity, všechny metriky dostupné a Pody připravené. Cíl 60 %, minimum 2 a maximum 5.

1. Využití je postupně 60, 80, 100 a 120 %. Nad 100 % lze jít, pokud to dovolí volná kapacita a limit.
2. Průměr je 90 %. Výpočet dává ⌈4 × 90 / 60⌉ = 6.
3. Maximum omezí cíl na 5. HPA změní požadovaný počet. Nový Pod musí ještě vzniknout, získat uzel a projít readiness.
4. Při stejném celkovém zatížení 1800m a rovnoměrném rozložení mezi pět vychází 360m na Pod, tedy 72 %. Cíl stále překračujeme, ale jsme na maximu. Před zvýšením maxima spočítej dopad na DB pooly.

Ve slidech má regulace toleranci ±10 % vůči cíli. Pro cíl 60 % je měření 63 % uvnitř pásma, takže samotné zaokrouhlení vzorce nemá vyvolat růst. Při poklesu se používá stabilizační okno pěti minut, aby se počet replik neustále neměnil. Když služba čeká na DB a CPU je nízké, CPU metrika může problém minout.

## Diagnostika zátěžového testu · s. 29–31

**Jak ověřit zlepšení** (29–31). Zvyšuj zátěž po krocích v prostředí s podobnými daty a limity jako produkce. Hledej bod prudkého růstu odezvy. Porovnej p50, p95, p99, chyby a využití CPU, paměti a poolů. Dlouhý soak test odhalí úniky, spike test prověří prudký skok. Sleduj metriky v čase a spoj je s chybami v logu.

| Příchozí/s | Dokončené/s | p99 | Co ověřit |
|---:|---:|---:|---|
| 100 | 100 | 95 ms | Výchozí stav po zahřátí |
| 200 | 200 | 110 ms | Výkon ještě roste s nabídkou práce |
| 300 | 295 | 490 ms | Začíná prudký růst čekání |
| 400 | 302 | 2400 ms | Hledej nasycený prostředek a chyby |

Tato cvičná čísla nestačí k určení viníka. Změř délku front, dobu čekání na DB spojení, pomalé dotazy, vytížení CPU, throttling a restarty. RED popisuje dopad na požadavky, USE sleduje využití, saturaci a chyby konkrétního prostředku. Metriky ukážou čas problému, trace rozdělí konkrétní požadavek na volání a logy doplní příčinu chyby.

Testovací klient, který po každém odeslání čeká na odpověď, při zpomalení služby sám sníží zátěž (coordinated omission). Pro scénář s nezávislými příchody zvol pevnou rychlost a prověř, že ji generátor zvládá. Odděl zahřívání cache, JIT a poolů od měřené části. Po každé úpravě zopakuj stejný test.

Propojení nástrojů ze s. 31 si vybav podle otázky. Jak se mění p99 v čase? Metriky v Prometheu a graf v Grafaně. Který požadavek čekal na DB? Trasování přes OpenTelemetry a Jaeger či Tempo. Co aplikace vypsala? Centralizované logy například v Loki. Alarm má upozornit na dopad jako zvýšené chyby či p99, samotné vytížení pomáhá s diagnózou.

**Tady končí hlavní výklad.** Po otázkách můžeš přejít přímo na zkoušku nanečisto.

## Ověř si porozumění

<details><summary>Čtyři repliky mají každá pool 20 spojení, DB dovolí 100. HPA chce šest. Proč může výkon klesnout?</summary>

Dosud mohly otevřít 80 spojení, nově až 120. DB další spojení nemusí přijmout. Pro šest stejných poolů vychází nejvýše 16 na repliku před rezervou pro další klienty. Změř čekání na pool a zatížení DB. Přidání Podů samo kapacitu DB nezmění.

</details>

<details><summary>Zátěž se zvýšila a p99 roste, CPU je 25 %. Má smysl zvýšit CPU limit?</summary>

Z těchto dvou čísel nelze rozhodnout. Ověř throttling, čekání ve frontě, vlákna a DB pool. Pokud je příčinou dlouhý DB dotaz, samotné zvýšení CPU limitu ho neodstraní.

</details>

<details><summary>Pool má 40 vláken, každé drží požadavek 250 ms. Kolik zvládne za sekundu?</summary>

V idealizovaném blokujícím modelu 40 / 0,25 = 160/s. Při příchodu 200/s čeká každou sekundu dalších 40 požadavků, pokud se neodmítají.

</details>

<details><summary>Je 99,9 % úspěšných požadavků totéž co 99,9 % času bez výpadku?</summary>

Jde o dva jiné ukazatele. Pokud výpadky spadají do špičky, podíl zasažených požadavků může výrazně překročit podíl zasaženého času.

</details>

---

[Rozcestník](README.md) · [← L8](08-site.md) · [Zkouška nanečisto →](zkouska.md)
