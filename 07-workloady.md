# 7. Workloady, konfigurace a služby

[Rozcestník](README.md) · [← L6](06-koordinace.md) · [L8 →](08-site.md)

*Lecture 7 · lecture7-1p.pdf · čísla stran podle prezentace*

## Mapa aplikace z přednášky · s. 3–11

Navrhujeme orders, HTTP API na portu 8080 se třemi kopiemi, a databázi postgres. Na první pohled potřebujeme čtyři běžící instance. Pro návrh ale rozhoduje, co musí zůstat stejné po poruše. U API chceme zachovat počet a dostupné jméno služby. U DB potřebujeme zachovat také konkrétní identitu a data.

```text
Namespace shop
  Deployment orders ─→ ReplicaSet verze A ─→ Pod 1, Pod 2, Pod 3
  Service orders ── podle štítků vybírá připravené cíle mezi Pody
  ConfigMap a Secret ── používá šablona Podů aplikace

  StatefulSet postgres ─→ Pod postgres-0 ─→ PVC data-postgres-0
  Headless Service postgres ── jméno pro konkrétní repliku

  CronJob orders-cleanup ─→ Job pro konkrétní běh ─→ Pod
  DaemonSet log-collector ─→ Pod na každém vyhovujícím uzlu

Celý cluster
  StorageClass určuje způsob poskytnutí úložiště
  PV představuje úložiště, ke kterému se váže PVC
```

Šipky vlastnictví a výběr štítkem mají odlišný význam. Smazaný Pod Deploymentu nahradí ReplicaSet. Service pouze změní sadu cílů. Může vybírat současně starou a novou verzi. Samotné vytvoření Service nezaloží žádnou aplikaci.

**Pod** je jednotka plánování. Jeho kontejnery běží na stejném uzlu, sdílejí IP, komunikují přes localhost a mohou sdílet svazky. Aplikace se sidecarem sem patří, dvě nezávisle škálované služby rozděl. Kubernetes namespace logicky seskupuje objekty clusteru. Linux namespace z pětky mění pohled procesu na systém. (3–11)

V namespace shop a test mohou existovat dva stejnojmenné objekty Service orders. Stejná jména v různých prostorech umožní znovu použít návrh. Přístupová práva a kvóty lze nastavit podle namespace. Objekty jako PV a StorageClass mají rozsah celého clusteru.

**Kdo vybírá uzel?** Scheduler zohledňuje požadované prostředky, omezení, přitažlivost nebo oddělení Podů (affinity a anti-affinity). Když má jeden uzel volných 300m CPU a druhý 400m, součet 700m ještě neznamená místo pro jeden Pod žádající 500m. Jeden Pod nelze rozložit přes oba uzly. Kubelet na vybraném stroji hlídá běh, runtime spouští kontejnery a kube-proxy zajišťuje síťová pravidla.

## Vyber objekt podle životního cyklu · s. 10–24

| Co potřebuji zajistit | Objekt a co v něm nastavím (13–24) |
|---|---|
| Zaměnitelné kopie API | Deployment určuje počet, výběr Podů, jejich šablonu a průběh aktualizace. ReplicaSet drží počet kopií konkrétní verze. |
| Stálou identitu každé repliky | StatefulSet přiděluje stabilní jména, pořadí a může zajistit každé replice vlastní úložiště. Replikaci dat musí řešit aplikace. |
| Sběr logů na každém vhodném uzlu | DaemonSet zajistí instanci i na nově přidaném uzlu. |
| Dokončit migraci | Job spouští práci do úspěšného dokončení, lze řídit opakování a paralelismus. |
| Noční export | CronJob zakládá Jobs podle časového plánu. |

Představ si, že cluster získá čtvrtý uzel. Deployment se třemi replikami automaticky nezmění cíl na čtyři. DaemonSet přidá sběrač, pokud nový uzel splňuje jeho podmínky. CronJob dál čeká na stanovený čas. Job po dokončení práce nepokračuje v udržování stále běžícího procesu.

Pro databázovou migraci můžeš použít stejnou image jako u API a změnit spouštěný příkaz. Stanovíš počet úspěšných dokončení a mez opakování při selhání. Úspěšný konec migrace je žádoucí. U dlouhodobého API by ukončení procesu naopak znamenalo, že přestává obsluhovat.

## Jak číst Deployment bez memorování YAML · s. 13–15

**Rolling update** (13–15). Změna image v šabloně vyvolá nový ReplicaSet. Deployment postupně přidává nové a ubírá staré Pody. Readiness ověřuje schopnost obsloužit provoz. Pokud nová verze nenaběhne, postup se může zastavit a připravené staré repliky dál slouží. Změna samotného počtu replik šablonu nemění.

### Modelový průběh vydání A → B

Předpokládej tři požadované připravené kopie a možnost během výměny krátce spustit čtvrtou. Jde o jeden možný průběh.

| Fáze | Pody A | Pody B | Kam smí běžný provoz |
|---|---|---|---|
| Před změnou | 3 připravené | 0 | A |
| Nová šablona | 3 připravené | 1 startuje | A |
| První B prošlo kontrolou | 3 připravené | 1 připravený | A i B |
| Uvolnění místa a další náhrada | 2 připravené | 1 připravený, 1 startuje | Pouze připravené A a B |
| Po dokončení | 0 | 3 připravené | B |

Obě verze po část aktualizace slouží současně. Proto je důležitá kompatibilita API a dat. Původní ReplicaSet může zůstat s nulou Podů pro návrat. Pokud B projde startem procesu, ale neumí obsloužit požadavek, příliš povrchní kontrola připravenosti umožní pustit k němu uživatele.

**Tři odlišné změny.** Změna počtu replik mění cílový počet. Změna image v šabloně vytváří novou verzi. Změna samostatné ConfigMap sama o sobě novou šablonu nevytvoří.

## Konfigurace a data při výměně Podu · s. 17–22

- ConfigMap drží běžné nastavení, Secret citlivé hodnoty. Base64 je kódování. Pro ochranu uložené hodnoty je třeba řešit šifrování či externí úložiště tajemství.
- Změna konfigurace v proměnné prostředí vyžaduje nový start kontejneru. Soubor v připojeném konfiguračním svazku se může aktualizovat se zpožděním a aplikace ho musí znovu načíst.
- Dočasný emptyDir přežije restart kontejneru v témže Podu, zanikne s Podem. PVC vyjadřuje požadavek na úložiště, PV představuje skutečný zdroj. Připojením trvalého svazku oddělíš život dat od Podu.

Představ si změnu adresy DB. Pokud ji proces načetl z prostředí při startu, objekt ConfigMap už může obsahovat nový údaj, ale proces dál používá starý. Po výměně Podů ho načte znovu. Při konfiguraci ze souboru kontroluj dvě události zvlášť. Nejdřív se musí změnit obsah připojeného souboru, pak jej musí aplikace znovu přečíst.

### Jak vznikne disk pro postgres-0

1. StatefulSet definuje, jaký nárok má vzniknout pro každou repliku. PVC v namespace například žádá 1 GiB s přístupem pro zápis z jednoho uzlu. Jediný uzel a jediný proces jsou různé podmínky.
2. StorageClass určuje způsob dynamického poskytnutí. Odpovídající PV představuje konkrétní zdroj. PVC se s ním sváže.
3. Pod má úložiště připojené na cestě, kam DB zapisuje. Při náhradě postgres-0 dostane obnovená replika přístup ke svému původnímu nároku.
4. Zvýšení počtu na dvě může vytvořit postgres-1 s jeho vlastním PVC. Získat druhý disk ještě neznamená mít na něm kopii první DB. Přenos dat a volbu zapisující repliky musí řešit databázové řešení.

Headless Service dovolí oslovit konkrétní identitu jako postgres-0.postgres. U tří zaměnitelných orders naopak nechceš předem rozhodovat, která instance dostane další spojení.

## Jak probíhá spojení s orders · s. 26–31

```text
řízení     Service se selektorem app=orders → EndpointSlice s adresami a připraveností
                                                  ↓ kube-proxy nastaví pravidla
provoz     gateway → virtuální IP:port → DNAT v jádře → IP vybraného Podu:cílový port
```

CoreDNS přeloží jméno orders na stabilní ClusterIP. Na virtuální adrese v tomto modelu neposlouchá žádný server. Pravidla vyberou pro nové spojení připravený endpoint a přepíšou cíl. Při náhradě Podu se změní seznam adres. Volající dál používá stejné jméno.

- ClusterIP slouží uvnitř clusteru. NodePort otevře určený port na uzlech. LoadBalancer požádá prostředí o externí balancer.
- ExternalName vrací DNS alias na externí jméno. Headless Service vrací přes DNS přímo adresy endpointů (L8 s. 20).

### Sleduj adresy ze s. 30

1. Gateway na 10.244.1.5 se ve stejném namespace ptá na orders. Úplné jméno je orders.shop.svc.cluster.local. V odpovědi dostane 10.96.45.12.
2. Klient zahájí spojení na 10.96.45.12:8080. Mezi cíli jsou například 10.244.1.8, 10.244.2.7 a 10.244.2.9.
3. Na uzlu volajícího je zvolen druhý cíl. DNAT přepíše cílovou adresu na 10.244.2.7:8080. Síť Podů doručí paket na druhý uzel.
4. Conntrack si pamatuje mapování spojení. Na zpáteční cestě se přeloží zdroj odpovědi, takže klient vidí protějšek, ke kterému se připojoval.
5. Dalších sto HTTP požadavků přes stejné TCP spojení může skončit u téhož Podu. Rozložení se v tomto modelu provádí při vzniku spojení. Přidání replik nezmění cíl již navázaného spojení.

**Co mapuje který port?** Aplikace může poslouchat na 8080, Service nabízet 80 a NodePort zpřístupnit například 30080. Zvenčí použiji adresu uzlu a 30080, uvnitř jméno Service a 80. V obou případech má provoz skončit na 8080 u aplikace. Špatný cílový port nezmizí opravou DNS.

## Helm jako správa celé instalace · s. 33–37

**Helm** (33–37). Chart balí šablony a výchozí hodnoty. Pro test a produkci dosadíš jiné hodnoty, výsledkem jsou manifesty. Konkrétní instalace je release. Upgrade porovnává předchozí revizi, nový návrh i živé objekty. Rollback znovu aplikuje starší konfiguraci a vytvoří další revizi.

Chart obsahuje metadata, výchozí hodnoty, šablony a případné závislosti. Verze chartu značí změny balíčku. Verze aplikace označuje vydání kódu. Revize release sleduje historii konkrétní instalace. Při aktualizaci samotné image tedy může zůstat verze chartu stejná.

**Příklad s prioritou konfigurace.** Výchozí hodnoty říkají dvě repliky a image 1.1. Produkční soubor mění počet na pět a image na 1.2. Při spuštění explicitně nastavím image 1.3. Výsledek je pět replik s 1.3. Lokálním vykreslením šablon ověřím výsledné manifesty před instalací.

Pokud release ve druhé revizi změnil současně Deployment i ConfigMap, návrat samotného Deploymentu může nechat starou aplikaci s novou konfigurací. Návrat Helm release k první revizi znovu použije tehdejší manifesty a vytvoří třetí revizi historie. Z toho neplyne obnova obsahu databázového disku. Ruční škálování se při další aktualizaci může přepsat, jestliže počet výslovně předepisuje chart.

## Procvičení návrhu bez názvů polí

Zakryj pravý sloupec a řekni, kde bys každou volbu hledal.

| Potřeba | Kam patří a proč |
|---|---|
| Změnit obraz nově vytvářených kopií | Do šablony Podu v Deploymentu, tím spustím rollout |
| Změnit výběr cílů bez změny programu | Do selektoru Service a odpovídajících štítků |
| Vyřadit proces, který ještě nemůže sloužit | Kontrola připravenosti u kontejneru v šabloně |
| Připojit adresu DB a heslo | Odkazy v šabloně na ConfigMap a Secret |
| Přežít náhradu databázového Podu | Trvalý nárok na úložiště a jeho připojení k datové cestě |
| Vyčistit objednávky každou noc | Rozvrh CronJobu a šablona prováděného Jobu |

## Ověř si porozumění

<details><summary>DNS přeloží orders, Pody běží, ale Service nemá připravené cíle. Co ověříš?</summary>

Porovnej selektor Service se štítky přímo na Podech, správný namespace a readiness. V EndpointSlice hledej očekávané adresy a stav. Pokud jsou cíle připravené a spojení pořád selhává, porovnej cílový port s portem aplikace. Samotné DNS potvrzuje jen překlad jména.

</details>

<details><summary>Na uzlu přibylo pět procesů, ale požadavky dál chodí první replice. Co ověříš?</summary>

Nejdřív zkontroluji adresy připravených cílů. Jsou-li v pořádku, zjistím počet skutečných TCP spojení. Jediné dlouho žijící spojení může vysvětlit velmi nerovnoměrné rozdělení.

</details>

<details><summary>DB heslo v Secretu je nové, API se dál připojuje starým. Kde se změna zastavila?</summary>

Zkontroluji způsob předání. V proměnných prostředí má běžící proces původní hodnotu. U připojeného souboru ověřím jeho obsah a zda ho aplikace znovu načetla.

</details>

<details><summary>Co se stane s pomocným souborem v emptyDir, když spadne jen sidecar?</summary>

Pokud Pod dál existuje, emptyDir přežije restart kontejneru. Při nahrazení celého Podu vznikne nový dočasný prostor.

</details>

---

[Rozcestník](README.md) · [← L6](06-koordinace.md) · [L8 →](08-site.md)
