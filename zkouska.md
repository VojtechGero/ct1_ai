# Zkouška nanečisto · L1–9

Zkus první část nahlas s papírem, druhou spočítej. Každé řešení rozbal až po odpovědi. Jde o obměny situací z přednášek. Způsob hodnocení je jen pro vlastní kontrolu.

## A · Navrhni a obhaj systém

### 1. Objednávka se účtuje stokrát dráž

CRM, objednávky a billing používají JSON. Zprávy projdou validací. Vysvětli chybu ze dvou architektonických pohledů a řekni, co musí obsahovat dohoda mezi službami.

<details><summary>Řešení · L1 s. 13–24, L2 s. 4–9</summary>

Datový pohled odhalí koruny proti haléřům. Procesní pohled ukáže, při kterém předání a přechodu k fakturaci došlo k chybě. Sjednoť jednotku a význam položky nebo použij mediátor. Do kontraktu patří i operace, vstupy, výstupy, povolené pořadí, protokol, endpoint, přístup a SLA. Samotné ověření datového typu jednotku nezkontroluje.

</details>

### 2. Z monolitu má odejít fakturace

Zbytek obchodu musí běžet. Účetní chce fakturaci vydávat samostatně, analytika potřebuje zprávu o každém nákupu a sklad také. Jak rozdělíš systém a co při výpadku platby?

<details><summary>Řešení · L2 s. 21–24, L3 s. 3–19 a 26</summary>

Rozdělení podle funkce je osa Y. Přes bránu postupně přesměruj fakturaci (Strangler), odděl vlastnictví dat a zachovej kompatibilní kontrakt. Pro sklad a analytiku použij dva odběry události. Jedna fronta s konkurujícími příjemci by práci rozdělila. Při zamítnuté platbě po rezervaci kompenzuj rezervaci a objednávku pomocí sagy. Při opakované nedostupnosti platební služby použij circuit breaker. Ten sám rezervaci nevrátí.

</details>

### 3. Zákazník chce obnovit jen svá data

Dodáváš aplikaci více firmám, tým umí dodávat image a nechce spravovat control plane. Zvol cloudový model, izolaci dat a vysvětli, zda by stačil kontejner na zákazníka.

<details><summary>Řešení · L4 s. 12–23, L5 s. 10–19</summary>

Spravovaný Kubernetes odpovídá CaaS. Pro izolovanou obnovu je výhodná DB na tenanta s vyššími náklady. Kontejner odděluje pohled procesu na systém, ale přístup ke společným řádkům závisí na aplikaci a DB. Pro silnější izolaci běhu lze zvážit microVM. Cgroups omezí spotřebu zdrojů.

</details>

### 4. Vydání nové verze

Nakresli cestu od sestavení image až k prvnímu obslouženému požadavku. Nová verze se spustí, ale nedokáže se připojit k DB. Co ji má zastavit?

<details><summary>Řešení · L5 s. 5–8 a 21–25, L6 s. 7–12, L7 s. 13–18 a 29–30</summary>

Build vytvoří image a publikuje ji do registry. Nová šablona Deploymentu přes API vyvolá nový ReplicaSet a vznik Podů. Scheduler přiřadí uzel, kubelet přes CRI požádá runtime o stažení image a start. Readiness má zachytit neschopnost obsloužit požadavky. Nepřipravená replika nemá dostávat běžný provoz Service. Rollout se zastaví a staré připravené repliky mohou dál obsluhovat. Ověř konfiguraci DB a způsob načtení Secretu.

</details>

### 5. Dvě změny ve stejný okamžik

Oba klienti přečetli tři repliky a image v1 ve verzi objektu 7. První zapíše pět replik. Druhý chce v2 a dostane 409. Jak zachová obě změny? Co by řešila Lease?

<details><summary>Řešení · L6 s. 12–20</summary>

Druhý načte aktuální verzi s pěti replikami, změní pouze image na v2 a zkusí zápis s aktuální verzí. Slepé přepsání starým objektem by vrátilo počet na tři. Lease vybírá aktivního držitele mezi replikami, třeba controller manageru. Raft zajišťuje shodu replik samotného etcd.

</details>

### 6. Co bys nastavil v manifestu?

E-shop má veřejný web, interní API ve třech kopiích, databázi, noční export a sběr logů z každého uzlu. Navrhni objekty a propojení bez YAML. Kde se nastavuje doména a kde cílový port?

<details><summary>Řešení · L7 s. 8–31, L8 s. 40–42</summary>

Web a API dostanou vlastní Deployment se šablonou, image, štítky, počtem kopií, konfigurací, prostředky a readiness. Service vybírá Pody podle štítků a mapuje svůj port na port aplikace. Ingress určí host, TLS a cesty k příslušným Services, controller je realizuje. Veřejný web může volat interní API ze serveru. Pro přímé volání z prohlížeče potřebuješ veřejnou cestu přes bránu. StatefulSet s PVC pro DB, CronJob pro export a DaemonSet pro sběr logů. Přihlašovací údaje do Secretu, běžné volby do ConfigMap.

</details>

### 7. Po pádu Podu mizí přihlášení

Klient dostával pořád stejný backend a po jeho výpadku se musí přihlásit znovu. Který mechanismus to vysvětluje? Pomůže změnit algoritmus na least connections?

<details><summary>Řešení · L2 s. 8–9, L8 s. 31–38, L9 s. 6</summary>

Sticky session maskovala stav uložený pouze v jedné replice. Nový výběr cíle ztracený stav neobnoví. Přesuň relace pod ID do dostupné sdílené DB nebo replikované cache. Repliky rozmísti na různé uzly, ověř jejich zdraví a přesměruj provoz. Prověř i dostupnost úložiště relací.

</details>

### 8. Pomalá služba s nízkým CPU

Po zvýšení zátěže p50 zůstalo nízké, p99 prudce stouplo a dokončených požadavků za sekundu už nepřibývá. Co změříš před přidáním Podů?

<details><summary>Řešení · L9 s. 8–21 a 29–31</summary>

Část požadavků čeká podstatně déle. Sleduj příchody, chyby, frontu, obsazení vláken a DB spojení, dobu odchozích volání a throttling. Pokud vlákna blokuje DB, další repliky mohou DB ještě zatížit. Neblokující I/O uvolní vlákno během čekání, kapacita DB zůstane stejná. Hypotézu ověř opakovaným stupňovaným testem.

</details>

## B · Počítej a vysvětli důsledek

### 9. Kvórum

Kolik uzlů musí potvrdit zápis u 3, 4, 5 a 7 členů etcd? Která nejmenší sestava z nich snese dvě poruchy?

<details><summary>Řešení · L6 s. 33</summary>

Většina je postupně 2, 3, 3 a 4. Odečtením od počtu uzlů dostaneš toleranci 1, 1, 2 a 3. Nejmenší vyhovující sestava má pět členů.

</details>

### 10. TCP a keep-alive

Tři malé objekty stahuješ postupně. RTT je 40 ms, obsluha objektů trvá 20, 10 a 30 ms. Bez TLS a bez dalšího času na přenos porovnej tři nová spojení s jedním trvalým. Počítej jedno RTT na dotaz a odpověď.

<details><summary>Řešení · L8 s. 5–6 a 12–13</summary>

Tři handshaky a tři výměny dají 6 × 40 + 60 = 300 ms. S keep-alive stačí jeden handshake a tři výměny, tedy 4 × 40 + 60 = 220 ms. Úspora dvou RTT činí 80 ms.

</details>

### 11. SLA

Časová dostupnost má být 99,95 % za 30 dnů. Výpadky mimo sebe trvaly 8, 6 a 9 minut. Vyšlo to?

<details><summary>Řešení · L9 s. 5</summary>

30 × 24 × 60 × 0,0005 = 21,6 minuty, tedy 21 minut a 36 sekund. Celkem 23 minut překračuje rozpočet o 84 sekund.

</details>

### 12. Littleův zákon

Přichází 320 požadavků/s, průměrně stráví ve službě 125 ms. Kolik jich je uvnitř? Co při prodloužení samotné blokující obsluhy na 0,5 s s 80 vlákny?

<details><summary>Řešení · L9 s. 13 a 19</summary>

320 × 0,125 = 40 souběžných požadavků v průměru. Při půlsekundové obsluze by bylo třeba 160 současně pracujících vláken. Osmdesát zvládne asi 160/s. Pokud nikdo neodpadne, za sekundu přibude asi 160 čekajících.

</details>

### 13. CPU a HPA

Tři Pody mají každý CPU request 400m, limit 1000m a spotřebu 300m. Cíl je 50 %, maximum čtyři repliky. Kolik HPA spočítá a kolik povolí? Co kdyby se změnil jen limit na 800m při stejné spotřebě?

<details><summary>Řešení · L9 s. 23–27</summary>

300 / 400 = 75 %. Zaokrouhli 3 × 75 / 50 = 4,5 nahoru na pět. Maximum omezí výsledek na čtyři. Při stejné spotřebě samotná změna limitu výpočet nezmění.

</details>

### 14. Throttling

Kontejner má limit 500m, perioda je 100 ms. Čtyři vlákna mohou běžet souběžně na čtyřech jádrech. Jak dlouho vydrží plná kvóta při nepřetržité práci?

<details><summary>Řešení · L9 s. 24–25</summary>

Půl jádra znamená 50 ms procesorového času v periodě. Čtyři současně běžící vlákna jej vyčerpají za 50 / 4 = 12,5 ms reálného času. Zbývajících 87,5 ms mohou být pozastavena. CPU request stejné velikosti by takový pevný strop sám nezpůsobil.

</details>

**Vlastní kontrola** — za každou úlohu si dej 2 body, pokud vysvětlíš postup i důsledek, 1 za částečnou odpověď a 0 za tip. Vrať se hlavně k otázkám, kde znáš název technologie, ale nedokážeš popsat její chování při poruše.

[Pokračovat na souvislé případy](zkouska-2.md) · [Zpět na rozcestník](README.md)
