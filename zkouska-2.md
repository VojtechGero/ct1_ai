# Zkouška nanečisto II · Obhajoba návrhu a rozbor poruchy

Dvě zadání kombinují látku z přednášek 1–9. Čísla a názvy v příkladech jsou cvičné. Zkus nejdřív nakreslit obě řešení bez nápovědy. U odpovědi vysvětli také **proč** je vhodná a co by ji změnilo. Rozbalovací části ukazují jedno možné řešení.

[Zpět na rozcestník](README.md) · [První sada kratších otázek](zkouska.md)

## A. Objednávání konektivity pro více firem

Operátor eviduje zákazníky v CRM. Starý systém přijímá objednávky, aktivuje službu a posílá podklady k účtování. Nově má být možné přes web sledovat průběh. Aktivace může trvat hodiny. Stávající zákazníci musí během migrace dál fungovat. Firma A a firma B mohou obě mít objednávku číslo 42.

### A1 · Hranice služeb a pořadí změn

Na papír odděl procesní pohled od aplikačního. Navrhni první část, kterou bys vyčlenil. Jak zabráníš současnému přepisování stejných dat dvěma systémy?

<details><summary>Rozbor · L1 s. 13–24, L3 s. 3–13</summary>

Proces vede od přijetí přes zpracování a aktivaci po účtování a aktualizaci stavu. V aplikačním pohledu zobraz CRM, správu objednávek, síť a účtování. Označ vlastníky údajů. Jedna šipka v procesu může potřebovat několik integračních zpráv.

Prvním krokem může být vyčlenění čtení stavu za společnou fasádou. Zápisy zatím dál vlastní původní systém. Nová služba získává stav přes jeho rozhraní nebo čte vlastní pohled aktualizovaný událostmi. Při pozdějším převodu zápisů nastav jediného vlastníka každého údaje a přesměruj volání. Zákazníkům zůstane vstupní adresa. Rozdělení podle schopnosti patří k ose Y, možnost postupného přepínání je Strangler.

**Slabá odpověď** by pouze rozdělila monolit do více kontejnerů a ponechala všechny zapisovat do týchž tabulek bez dohody o vlastnictví.

</details>

### A2 · Časově dlouhá operace

Nakresli komunikaci prohlížeče, objednávek a aktivace. Uživatel může zavřít prohlížeč. Jak odlišíš přijetí od úspěchu? Jak zpřístupníš výsledek analytice i účtování?

<details><summary>Rozbor · L2 s. 6–9 a 18–24</summary>

```text
prohlížeč → služba objednávek    založit objednávku
prohlížeč ← služba objednávek    přijato, adresa stavu
objednávky → fronta → pracovník  požadavek na aktivaci
pracovník → objednávky           výsledek svázaný s požadavkem
objednávky → téma                událost o aktivaci
               ├→ odběr účtování
               └→ odběr analytiky
prohlížeč → služba objednávek    dotaz na stav i po novém přihlášení
```

Stav ulož mimo paměť jediné instance. Odpověď 202 znamená přijetí. Zpracování může skončit i chybou. Odpovědi pracovníků přiřaď ke správné objednávce pomocí identifikátoru. Při opakovaném doručení musí účtování rozpoznat již provedenou práci. Pokud je nutné sledovat i vystavení faktury, požaduj událost o jejím vzniku.

</details>

### A3 · Dvě firmy se stejnou objednávkou

Ve výpisu firmy A se objeví objednávka B. Které části řešení prošetříš? Proč nestačí provozovat dvě instance webu? Co změní požadavek na samostatnou obnovu dat firmy B?

<details><summary>Rozbor · L4 s. 19–23, L5 s. 10–19</summary>

Ověř odvození tenant ID z identity a jeho použití ve všech dotazech. Samotné číslo 42 neidentifikuje v celé sdílené tabulce právě jednu objednávku. Sleduj také, zda se tenant neztratí při tvorbě čtecího pohledu nebo ve zprávě mezi systémy.

Oddělené procesy mohou mít přístup ke stejné DB. Pomoci může vynucení přístupu k řádkům v DB. Vlastní schéma oddělí struktury, samostatná DB lépe vyhoví izolované záloze a obnově. Zvaž provozní cenu. Pokud se mění pouze požadavek na izolaci CPU, jde naopak o prostředky a cgroups.

</details>

### A4 · Neúspěšná aktivace

Po přijetí objednávky se rezervují peníze. Síť aktivaci jednoznačně odmítne. Popiš choreografii i orchestraci. Potom nahraď odmítnutí timeoutem.

<details><summary>Rozbor · L3 s. 14–19</summary>

Při choreografii událost o neúspěšné aktivaci vyvolá zrušení rezervace. Událost o vrácení prostředků umožní označit objednávku jako zrušenou. Při orchestraci zná koordinátor výsledek každého kroku a sám vydá příkazy k nápravě. V obou případech se již potvrzené kroky kompenzují dalšími operacemi.

Timeout dokazuje pouze chybějící odpověď do dané chvíle. Aktivace mohla proběhnout. Ověř její skutečný stav, jinak hrozí aktivní služba bez účtování nebo dvojí provedení. Circuit breaker omezí další čekání při opakovaných chybách, stav konkrétní aktivace sám nezjistí.

</details>

### A5 · Jak to nasadíš?

Tým má hotové image a chce spravovaný control plane. Vyber cloudový model a objekty pro veřejný vstup, tři kopie API, DB, noční dorovnání a sběr logů. Vyjmenuj informace, které musí obsahovat konfigurace.

<details><summary>Rozbor · L4 s. 12–17, L7 s. 7–31, L8 s. 40–42</summary>

Spravovaný Kubernetes je příklad CaaS. Pro HTTP vstup urči controller, doménu, certifikát a mapování cest na Service a port. Service najde API podle štítků. Deployment obsahuje počet replik a šablonu s image, portem, konfigurací, prostředky a kontrolou připravenosti. Hesla odděl do Secretu.

Databázi uvnitř clusteru lze dát do StatefulSetu s vlastní identitou, headless Service a trvalým nárokem na disk. Databázovou replikaci řeš zvlášť. Noční CronJob zakládá jednotlivé Jobs. Pro sběr logů z uzlů použij DaemonSet. Vlastní správu DB lze místo toho předat poskytovateli spravované databáze.

</details>

## B. Objednávky během špičky

Aplikace má tři Pody, každý žádá 500m CPU a má limit 1000m. Průměrná spotřeba každého je 450m. HPA má cíl 60 % a rozsah 2–8 Podů. Každý Pod má pool 18 DB spojení. DB zvládne celkem 100 spojení a dalších 10 držíme pro jiné klienty. Při vydání může dočasně běžet jedna kopie navíc.

### B1 · Kudy jde požadavek?

Veřejná IP je jedna pro celý obchod. Pod jednou doménou je na / frontend a na /api brána. Gateway pak volá orders přes ClusterIP. Nakresli výběr cíle vždy tam, kde skutečně nastává.

<details><summary>Rozbor · L7 s. 26–31, L8 s. 20–24 a 40–42</summary>

DNS vyřeší jméno na veřejnou IP. Vnější L4 balancer vybere při novém spojení vstup do clusteru. Ingress proxy ukončí TLS, přečte host a nejdelší odpovídající prefix. Pro /api/orders vybere bránu. K ní může jít přímo podle endpointů. Pravidlo Ingress samo pakety neposílá.

Gateway uvnitř získá od CoreDNS adresu Service orders. Pravidla na jejím uzlu přeloží cíl na konkrétní připravený Pod. Toto mapování se váže ke spojení, takže několik požadavků může běžet na stejnou repliku. API server ani etcd neobsluhují jednotlivé požadavky na nákup.

</details>

### B2 · Jak HPA změní kapacitu?

Spočítej požadovaný počet Podů. Zvládne DB jejich maximální počet spojení za běžného stavu a během vydání? Jaký největší pool je bezpečný z hlediska zadaného rozpočtu i při horní mezi HPA a souběžném vydání?

<details><summary>Rozbor · L7 s. 15, L9 s. 19 a 26–27</summary>

- Využití je 450 / 500 = 90 %. HPA navrhne ⌈3 × 90 / 60⌉ = 5, což je v daném rozsahu.
- Pět Podů může otevřít 5 × 18 = 90 spojení. Přesně vyčerpají rozpočet 100 − 10.
- Šest při vydání může chtít 108 spojení. Překročení rozpočtu je 18.
- Pro osm plus jeden Pod je mez ⌊90 / 9⌋ = 10 spojení na repliku. Pokud chceš ponechat pool 18 i místo pro jednu kopii navíc, maximální běžný počet je ⌊90 / 18⌋ − 1 = 4.

Výpočet určuje mez počtu spojení. Nezaručuje dostatečnou propustnost databáze ani optimální velikost poolu. Ověř čekání na spojení při zátěži.

</details>

### B3 · Musí při nízkém CPU pomoci další Pody?

Ve stabilním období službou prochází 240 požadavků/s. V průměru trvají 250 ms, z toho jeden dotaz drží DB spojení 50 ms. Po zpomalení drží dotaz spojení 500 ms. Stačí i při ideálním sdílení datový rozpočet 90 spojení na dosavadní tok?

<details><summary>Rozbor · L9 s. 12–19</summary>

V celé službě bylo současně průměrně 240 × 0,25 = 60 požadavků. Na DB připadalo 240 × 0,05 = 12 obsazených spojení. Po zpomalení by stejný tok vyžadoval průměrně 240 × 0,5 = 120 spojení. Devadesát jich v ideálním modelu zvládne 90 / 0,5 = 180 požadavků/s.

Chybí tedy nejméně 60 dokončení každou sekundu. Fronta poroste nebo bude docházet k odmítání. Další API Pody nevyřeší kapacitu společné DB. Prověř změnu doby dotazu a případné čekání na zámky. Nepoužívej Littleův zákon s předpokladem stabilního toku pro frontu rostoucí bez omezení.

</details>

### B4 · V průběhu incidentu se rozdělí etcd

Z pěti členů zůstanou v jedné skupině dva včetně původního leadera, ve druhé tři. Co čekáš u nových zápisů? Co mohou pozorovat uživatelé, pokud API Pody, DB a síť objednávek dál fungují?

<details><summary>Rozbor · L6 s. 17–33</summary>

Většina je tři. Dvojice nemůže nově potvrzovat zápisy, trojice může po úspěšné volbě pokračovat. Původní leader po zjištění vyššího období ustoupí. Kdyby se všech pět rozpadlo na 2 + 2 + 1, žádná skupina by nedosáhla většiny.

Běžící aplikace mohou dál přijímat provoz po existujících cestách. Z pohledu části bez přístupu k funkčnímu control plane ale nespoléhej na nová přiřazení Podů, změnu počtu ani úspěšný rollout. Vysvětli rozdíl mezi uložením objektů clusteru a uložením obchodní objednávky.

</details>

### B5 · Dokaž, že oprava pomohla

Po úpravě dotazu máš výsledek „CPU kleslo z 80 % na 45 %“. Považuješ tím incident za vyřešený? Sestav krátký test.

<details><summary>Rozbor · L9 s. 8–12 a 29–31</summary>

Zopakuj stejnou nabízenou zátěž a datový objem po zahřátí prostředí. Zvyšuj příchody po krocích, včetně původních 240/s. Ověř počet dokončení, chyby a p50, p95, p99 z pohledu klienta. Vedle toho měř čas DB dotazu, počet obsazených spojení a čekání ve frontě. Generátor musí zvládat zadaný tok nezávisle na zpomalení odpovědí.

Nižší CPU samo může znamenat také více čekání nebo méně obsloužených požadavků. Na závěr vyzkoušej náhlou špičku kvůli reakci škálování a delší běh kvůli možnému úniku spojení.

</details>

## Vyhodnocení

Pro každou část si ověř, zda umíš pojmenovat mechanismus, nakreslit či spočítat průběh a uvést hranici platnosti odpovědi. Pokud se zasekneš u vazby mezi dvěma komponentami, nakresli oba konce šipky a dopiš, co přes ni skutečně putuje.

[Zpět na rozcestník](README.md)
