# 8. Spojení, proxy a load balancing

[Rozcestník](README.md) · [← L7](07-workloady.md) · [L9 →](09-vykon.md)

*Lecture 8 · lecture8-1p.pdf · čísla stran podle prezentace*

## Co se děje od URL po první odpověď · s. 3–10 a 15–16

Uživatel zadá https://shop.example.com/api/orders. Postupně se rozhoduje podle různých údajů. Na začátku známe jméno a požadovanou cestu. Ještě nevíme, která instance nakonec požadavek vyřídí.

| Fáze | Podle čeho se rozhoduje | Výsledek |
|---|---|---|
| DNS | jméno shop.example.com | IP adresa vstupu |
| TCP | zdrojová IP a port, cílová IP a port | spojení k naslouchajícímu serveru |
| TLS | mimo jiné jméno serveru předané jako SNI | server může zvolit certifikát pro správné jméno |
| HTTP | metoda, Host, cesta, případně další hlavičky | výběr virtuálního hostitele a obsluhy |
| Aplikace | význam operace, vstup, identita a stav | výsledek se stavovým kódem, hlavičkami a případným tělem |

### Proč může na jediném portu 443 běžet více spojení

Naslouchající server zná svou místní adresu a port. Po přijetí spojení se u TCP rozlišují obě dvojice adresa–port. Dva klienti mohou mířit na stejnou adresu serveru. I tentýž klient může použít různé zdrojové porty. To je jiná otázka než rozlišení několika webů na stejném serveru. Tam se uplatní jméno hostitele.

```text
klient                                          server
SYN, seq 100                 ─────────────────→
                             ←───────────────── SYN + ACK, seq 500, ack 101
ACK, seq 101, ack 501        ─────────────────→
```

Každá strana zvolila vlastní počáteční číslo. Potvrzuje druhé straně, které číslo od ní očekává příště. V modelu prostého HTTP může poslední ACK nést data požadavku. Při HTTPS následuje vyjednání TLS před odesláním běžného HTTP obsahu. Čas na navázání TCP je z pohledu klienta přibližně jedno RTT.

**TCP Fast Open.** Při prvním spojení může klient získat cookie a při některém dalším ji přiložit s daty už k SYN. Po ověření lze předat data aplikaci dříve. Šetří se cesta u nového spojení, ale síťové prvky nemusí SYN s daty propustit. Keep-alive řeší režii jinak, další spojení vůbec nevytváří.

## Rozpočet času podle příkladu ze s. 6 a 12–13

Vzdálenost 5500 km při rychlosti 200 000 km/s dává 0,0275 s jedním směrem. Po zaokrouhlení na 28 ms vychází RTT 56 ms. Zrychlení přenosové linky zkrátí odeslání velkého souboru, ale na tuto cestu signálu má vzdálenost dál vliv.

Uvažuj malé HTML a následné CSS. Na serveru se zpracovávají 40 a 20 ms. Jde o postupný model z přednášky, bez TLS a bez samostatně započítaného DNS. Klient objeví druhý požadavek až po první odpovědi.

| Část | Dvě nová spojení | Jedno trvalé |
|---|---:|---:|
| TCP pro HTML | 56 ms | 56 ms |
| HTTP výměna HTML včetně práce | 56 + 40 ms | 56 + 40 ms |
| TCP pro CSS | 56 ms | 0 ms |
| HTTP výměna CSS včetně práce | 56 + 20 ms | 56 + 20 ms |
| Celkem | 284 ms | 228 ms |

Při N postupných malých požadavcích tímto způsobem ušetříš (N − 1) × RTT na TCP. Výměna požadavek–odpověď zůstává u každého objektu. Pokud zadání přidá jedno RTT na TLS při každém novém spojení, přičti v levém sloupci 112 ms a v pravém 56 ms. Celkem pak 396 a 284 ms. Při souběžném načítání nesčítej překrývající se úseky dvakrát.

HTTP/1.1 běžně spojení znovu využívá. V sekvenčním příkladu na něm klient čeká na odpověď před dalším dotazem. Pipelining dovoluje odeslat další požadavky dříve, ale pořadí odpovědí může stále zdržet krátkou práci za dlouhou.

## Kde se vybírá backend · s. 18–32

| Kde padne rozhodnutí | Co vidí a co z toho plyne (18–32) |
|---|---|
| DNS round robin | Vrací různé IP. Cache zpomalí změny a prosté střídání nezná zdraví backendu. |
| L4 | Podle adres, portů a protokolu vybere backend pro spojení. Může přepsat cíl a nechat TLS obsah beze změny. |
| L7 reverse proxy | Ukončí klientské spojení, pro HTTPS zde může ukončit TLS. Vidí host, cestu a cookies, může směrovat jednotlivé požadavky. |

**DNS.** Dvě IP adresy v odpovědích mohou přivést klienty na dva servery. Klient s uloženou odpovědí se po pádu jednoho může dál obracet na vadnou adresu. Odpověď DNS nevybírá cíl pro každý HTTP požadavek.

**L4.** Virtuální IP sdružuje několik cílů. Výběr může použít hash zdrojové a cílové adresy, portů a protokolu. V příkladu DNAT mění adresu příjemce, zatímco obsah TLS zůstává pro backend. Stejné spojení nelze směrovat jednou na frontend a vzápětí na objednávky podle URL.

**L7.** Reverse proxy je vůči klientovi server a vůči backendu klient. Může udržovat vlastní sadu otevřených spojení na backendy. Při jednom dlouhém spojení z prohlížeče může poslat různé požadavky na různé cíle. Záleží však, co proxy zná. Pokud má pouze jednu adresu ClusterIP a používá k ní jedno TCP spojení, překlad na úrovni Service může všechny tyto požadavky udržet u téhož Podu.

**Forward proxy** typicky nasazuje organizace za své klienty. Klient ví, který vzdálený web žádá. Proxy může filtrovat cíle a sdílet cache. **Reverse proxy** stojí před servery. Klient nemusí znát jejich počet ani vnitřní adresy. Proxy může kromě směrování řešit autentizaci, transformaci nebo kombinaci odpovědí.

## Proč backend v logu vidí jinou IP · s. 22–24

Klient 203.0.113.7 se připojí přes externí L4 LB. Ingress Pod běží na B, ale paket přijde na uzel A. Ptej se zvlášť, kdo mění cíl, kdo mění zdroj a kde se navazuje nové spojení.

1. Při politice **Cluster** smí A přeposlat na B. DNAT změní cíl na Ingress Pod. V cestě ze slidu A navíc použije SNAT, aby se odpověď vrátila přes něj. Ingress pak vidí jako zdroj A.
2. Při politice **Local** se použijí pouze místní cíle. A bez místního Podu neprojde kontrolou balanceru. Provoz dostane přímo B a tato mezilehlá změna zdroje odpadne. Rozdělení mezi uzly nemusí odpovídat počtu Podů na nich.
3. Jestli původní IP skryl už externí balancer vytvořením vlastního spojení, samotná volba Local ji neobnoví. Podporují-li obě strany PROXY protocol, balancer vloží původní adresy a porty před vlastní data spojení. Ingress je přečte a může IP předat dál v HTTP hlavičce X-Forwarded-For.

PROXY protocol se předává na začátku spojení. HTTP hlavička patří jednomu požadavku. Z toho vyplývá, který mezilehlý prvek musí umět číst HTTP.

## Volba serveru pod zátěží · s. 31–38

**Jak vybrat backend?** (33–38) Round robin střídá servery, váhy zohlední různé kapacity. Least connections pomáhá u různě dlouhých spojení, least time zohlední také odezvu. Hash drží stejný klíč u stejného cíle při stabilní sadě serverů. Health check odstaví vadný cíl a slow start vrací uzdravenému provoz postupně. Limit spojení a fronty chrání kapacitu backendu.

**Session** uložená v paměti jedné instance vyžaduje návrat ke stejné instanci (sticky, například cookie). Její pád stav ohrozí. Při uložení do sdílené DB nebo replikované cache stačí ID relace a požadavek může převzít jiná replika. Za to přibude závislost na úložišti.

### Procvičení algoritmu se session

Začni se zdravými A, B, C a ukazatelem na A. Při známé relaci vrať uložený server, ukazatel se v této větvi podle s. 33 neposouvá. U nové relace vyber aktuální server, ulož vazbu z odpovědi a posuň ukazatel.

| Příchod | Přidělený server | Další na řadě | Důvod |
|---|---|---|---|
| nová relace x | A | B | první výběr |
| nová y | B | C | druhý výběr |
| známá x | A | C | uložená vazba |
| nová z | C | A | pokračování cyklu |
| známá y | B | A | uložená vazba |
| nová w | A | B | nový průchod |

Aktivní cookie vytváří balancer sám. Při pasivním přístupu se naučí vazbu z cookie backendu. Po vyřazení B musí být rozhodnutí o cíli omezeno na zdravé servery. Přidělit nový cíl dokážeme. Bez sdíleného nebo replikovaného stavu na něm ale nemusí existovat relace y.

Při vahách 5 a 1 očekávej u 60 nových rovnoměrně náročných požadavků zhruba 50 a 10 přidělení. To neříká, kolik bude na serveru aktivních spojení za minutu. Jestli někdo drží spojení deset sekund a jiný jen desetinu, může být lepší sledovat aktuálně otevřená spojení. U zdraví backendu rozliš výběr, opakované neúspěchy kontrol, vyřazení a pozvolný návrat.

## Ingress jako poslední vrstva návrhu · s. 40–42

```text
DNS → veřejná IP
klient → cloudový L4 LB → Ingress controller (TLS, host a cesta)
                           ├─ /api → gateway → orders
                           └─ /    → frontend
```

Ingress je objekt s pravidly a odkazem na TLS certifikát. Controller pravidla čte a jeho proxy obsluhuje provoz. Pravidlo odkazuje na Service a port. Proxy může použít přímo její endpointy. Při shodě prefixů vyhraje nejdelší odpovídající cesta.

Podle obrázku na s. 41 jsou pravidla v namespace shop vedle služeb gateway a frontend. Proxy může běžet v samostatném namespace ingress-nginx. Jedna veřejná adresa tak obslouží více služeb. Pro doménu nastavíš jméno, TLS s odkazem na Secret a dvojice prefix → jméno Service a její port. Pro /api se použije gateway na portu 3001, pro / frontend na 80.

Když nakreslíš Service mezi proxy a Pod, uveď, jestli kreslíš logickou vazbu, nebo skutečnou trasu paketu. Na s. 41 controller zjišťuje adresy ze Service a EndpointSlices a obvykle posílá provoz přímo na Pod. Vnitřní klient volající ClusterIP z přednášky 7 může mít odlišnou cestu.

## Ověř si porozumění

<details><summary>Na stejný host přijde /api/orders a /index.html. Stačí L4? Co když chybí controller?</summary>

První požadavek patří na gateway, druhý na frontend. L4 z adresy a portu nerozliší HTTP cesty. Bez implementujícího controlleru zůstanou pravidla Ingressu jen uloženou konfigurací.

</details>

<details><summary>Jak se liší situace, kdy DNS vrátí správnou IP, od situace, kdy funguje směrování /api?</summary>

Správné DNS vyřešilo jméno vstupu. Ještě potřebujeme dosažitelné spojení, správné TLS, odpovídající host a prefix, funkční controller, Service s připravenými endpointy a správný cílový port.

</details>

<details><summary>Proč po přidání backendu nemusí klesnout tlak na nejvytíženější server?</summary>

Většina práce může přicházet po již vytvořených spojeních nebo z uložených sticky relací. Ověř nové výběry a délky spojení, nikoli pouze součet požadavků.

</details>

<details><summary>Dva hosty používají tutéž IP a oba obsluhují cestu /. Jak je rozlišíš?</summary>

Při TLS se může podle SNI vybrat certifikát. Při zpracování HTTP se jméno hostitele použije k výběru virtuálního serveru a následně se vyhodnotí cesta.

</details>

---

[Rozcestník](README.md) · [← L7](07-workloady.md) · [L9 →](09-vykon.md)
