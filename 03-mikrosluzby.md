# 3. Mikroslužby

[Rozcestník](README.md) · [← L2](02-sluzby.md) · [L4 →](04-cloud.md)

*Lecture 3 · lecture3-1p.pdf · čísla stran podle prezentace*

## Co je skutečnou hranicí služby · s. 3–8

**Scale Cube** (3–8) rozlišuje tři nezávislá rozhodnutí. X přidá stejné kopie za LB. Y oddělí funkce, třeba objednávky a platby. Z rozdělí data či klienty, třeba podle zákazníka. Strangler umožní postupnou migraci. Nejprve přesměruješ jen objednávky na novou službu, zbytek stále obsluhuje původní systém.

Rozděl systém podle schopnosti, kterou musí tým změnit a vydat jako celek. Fakturace zná pravidla účtování a vlastní data faktur. Pokud při každé změně fakturace musejí ve stejný večer nasadit nový kód i objednávky, hranice sice existuje v síťovém diagramu, ale provozně jsou služby těsně svázané. Conwayův zákon upozorňuje, že návrh odráží komunikaci týmů. Malý tým s odpovědností za službu od kódu po provoz může rozhodovat samostatně.

| Zásah do objednávek | Osa | Jak se vybírá cíl | Co zůstává problémem |
|---|---|---|---|
| Z jedné instance na čtyři stejné | X | Balancer vybere dostupnou kopii | Sdílená DB může zůstat úzkým místem |
| Platby oddělíme od objednávek | Y | Brána pozná požadovanou funkci | Jeden nákup potřebuje více služeb |
| Každá skupina zákazníků má vlastní část systému | Z | Rozhoduje klíč zákazníka | Nerovnoměrná zátěž a dotazy přes více skupin |

Osy lze skládat. Nejdřív vyčleň platby, pak jejich zákazníky rozděl mezi skupiny a uvnitř každé skupiny přidej zaměnitelné kopie. Technologie uvnitř mohou být různé, pokud spolu služby komunikují dohodnutým protokolem.

**Migrace přes fasádu.** Před původní aplikaci vlož jediný směrovací bod. Nejdříve všechno propouští do monolitu. Novou schopnost implementuj odděleně a přepni jen odpovídající požadavky. Opakuj pro další funkce. Před vyřazením staré části zkontroluj, zda někdo stále nepřistupuje přímo k jejím tabulkám. Samotné přesměrování HTTP tento druh vazby nepřesune.

## Brána, agregace a dotazy nad více vlastníky · s. 10–13 a 17

Klient chce detail objednávky, cenu dopravy a doporučené zboží. API Gateway poskytuje vstup, vybírá cíl a může ověřovat přístup. Aggregator zná způsob, jak složit tři dílčí výsledky. Může být součástí brány nebo samostatnou službou. Backends for Frontends přizpůsobí vstup konkrétnímu typu klienta.

**Řešený příklad.** Dílčí odpovědi trvají 40, 90 a 130 ms. Při postupném volání vychází 260 ms. Při nezávislém paralelním volání a zanedbání režie 130 ms. Pokud doprava (90 ms) potřebuje výsledek objednávky (40 ms), tyto dvě doby se sčítají. Doporučení mohou stále běžet vedle nich. Výsledek je max(40 + 90, 130) = 130 ms. Při selhání doporučení lze zobrazit objednávku bez nich. Při selhání samotných objednávek chybí základ odpovědi.

**Database per Service** znamená výhradní kontrolu nad svými daty. Na jednom DB serveru mohou mít dvě služby vlastní schémata. Ostatní čtou přes rozhraní vlastníka. Přímý JOIN přes cizí tabulky by opět spojil životní cyklus jejich schémat.

**CQRS** řeší odlišné požadavky zápisu a čtení. Příkaz CreateOrder ověří pravidla a změní zápisový model. Událost OrderCreated aktualizuje předpřipravený přehled pro GetOrderStatus. Čtecí model může držet údaje, které jsou při zápisu rozdělené do více struktur. Mezi potvrzením příkazu a zpracováním události může klient vidět starý pohled. U živé agregace platíš čekáním při každém čtení, u předpočítaného pohledu řešíš jeho obnovu a čerstvost.

## Saga od úspěchu až po kompenzaci · s. 14–16

Objednávka, platba a sklad mají vlastní transakce. Po potvrzení lokální transakce platby ji sklad nemůže zrušit svým databázovým rollbackem. Saga proto zavádí další obchodní kroky. Na rozdíl od společného dvoufázového potvrzení nedrží během celé sekvence zámky napříč službami. Dočasně může být vidět rozpracovaný stav.

| Krok v pořadí ze slidů | Kdo mění svá data | Co vidí ostatní v choreografii |
|---|---|---|
| 1 | Orders založí PENDING | OrderCreated |
| 2 | Payment rezervuje prostředky | PaymentCompleted |
| 3a | Inventory úspěšně rezervuje zboží | InventoryUpdated → Orders nastaví COMPLETED |
| 3b | Inventory zjistí nedostatek | OutOfStock → reaguje Payment |
| 4b | Payment provede vrácení | PaymentRefunded → Orders nastaví CANCELLED |

**Choreografie.** Každý účastník reaguje na známou událost a zveřejní výsledek. Snadno přidáš dalšího pozorovatele. Pro rekonstrukci celé cesty při problému musíš sledovat několik služeb.

**Orchestrace.** Koordinátor si pamatuje postup konkrétního nákupu. Po potvrzení platby teprve přikáže rezervaci skladu. Pokud dostane StockUnavailable, zadá vrácení platby a zrušení objednávky. Průběh je čitelný na jednom místě. Přibývá komponenta odpovědná za stav a rozhodování procesu.

Zkus obrátit pořadí. Při předem rezervovaném zboží a následně zamítnuté platbě uvolníš sklad. Vždy si napiš seznam skutečně dokončených kroků. Operaci, která se vůbec neuskutečnila, nemáš proč kompenzovat.

## Jak zabránit šíření poruchy · s. 18–21

Pomalá platba drží prostředky volajících objednávek. Při dalších příchozích požadavcích může přestat odpovídat i objednávková služba. Circuit breaker sleduje neúspěchy u volajícího.

- **Closed.** Volání procházejí, chyby se vyhodnocují.
- **Open.** Po splnění podmínky se další volání rychle odmítnou. Náhradní odpověď nesmí předstírat úspěšnou platbu.
- **Half-open.** Po pauze projde omezený počet zkoušek. Při úspěchu se obnoví normální provoz, při neúspěchu se obvod znovu otevře.

Timeout omezuje délku jednoho čekání. Circuit breaker řeší, jestli vůbec poslat další pokus. Saga řeší, co udělat s rozpracovaným nákupem. Tyto mechanismy mohou působit současně.

Sidecar běží a škáluje se s hlavní aplikací. V příkladu service mesh jde provoz z aplikace A přes její proxy a proxy u B do aplikace B. Společně lze řídit směrování, vzájemné ověřování přes mTLS, opakování, časové limity a metriky. Každá proxy spotřebuje prostředky, přidá krok komunikace a vyžaduje správu. Sdílená síťová pravidla stále nemohou rozhodnout, kdy zákazníkovi vrátit peníze.

## Od změny k vydání · s. 23–27

**Vydání změny** (23–27). Monorepo usnadní společnou změnu více částí, oddělená repa vymezí vlastnictví týmů. Trunk-based development integruje malé změny často. CI sestaví a otestuje změnu, CD připraví nebo provede nasazení. Tag označí vydání. SemVer rozlišuje nekompatibilní změnu, kompatibilní funkci a opravu (major.minor.patch). Služba 2.4.1 může dál vystavovat API v1. Při rozbití kontraktu dočasně provozuj obě verze a otestuj očekávání klientů.

Při trunk-based vývoji pomáhají krátké větve a skrytí nedokončené funkce přepínačem. Git Flow pracuje s déle žijící vývojovou a release větví, což může vyhovovat souběžně podporovaným vydáním. Opravu konkrétní verze lze založit od jejího tagu a přenést i do hlavní větve.

1. Změnu ověří build, jednotkové a kontraktové testy. Dočasná image umožní vyzkoušet návrh před sloučením.
2. Po sloučení lze dohledat sestavení podle commitu. Release tag označí konkrétní vydání, jeho image už nepřepisuj.
3. Mezi testem a produkcí přenášej stejný artefakt změnou odkazované verze. Nový build by mohl do produkce dostat jiné bajty, než které prošly testy.
4. V GitOps sleduje nástroj požadovaný stav v repozitáři a promítá ho do clusteru. Svou cestu nasazení může mít každá služba i při společném repozitáři.

## Čtení architektury k8shell · s. 29–33

Na obrázku sleduj hranici protokolu. SSH končí na SSH proxy, Console a CLI používají API server. Oba vstupy převádějí komunikaci do gRPC. Uvnitř hledej Identity, Authz, Session a Provisioner. Každá služba má své schéma. Relace uložené v NATS KV přežívají výměnu obsluhující instance. Ve workspace může Podman doprovázet agenta k8shelld jako sidecar. Když agent potřebuje přihlašovací údaje, použije zpětné volání na API server.

## Ověř si porozumění

<details><summary>Najdi vzory v k8shell. Proč má dva vstupy a kdo povolí přístup? (29–33)</summary>

SSH proxy a API server jsou brány přizpůsobené různým klientům (Backends for Frontends). Identita může být delegována poskytovateli identity. Authz rozhoduje o oprávnění, vstupy rozhodnutí vynucují. SSH shield filtruje přístup pomocí pluginů. Provisioner vytvoří workspace až při připojení. Odděl autentizaci, rozhodnutí o přístupu a vytvoření prostředí.

</details>

<details><summary>Jak se liší výpadek skladu od zprávy OutOfStock?</summary>

OutOfStock je známý obchodní výsledek. Při nedoručené odpovědi nemusím vědět, zda sklad rezervaci provedl. Nejdřív zjistím stav operace, abych nenahradil nejistotu chybnou kompenzací.

</details>

<details><summary>Po vydání služby 2.5.0 přibylo volitelné pole. Musí vzniknout /v2?</summary>

Pokud starý klient neznámé pole ignoruje a dosavadní kontrakt funguje, API může zůstat v1. Přejmenování povinného pole by stávající klienty rozbilo.

</details>

<details><summary>Všechny služby používají stejný Git repozitář a DB server. Lze je stále nasazovat nezávisle?</summary>

Ano, pokud si každá spravuje svá data, má samostatnou cestu sestavení a vydání a změny nevyžadují souběžné přepnutí ostatních služeb. Fyzické sdílení infrastruktury samo o tom nerozhoduje.

</details>

---

[Rozcestník](README.md) · [← L2](02-sluzby.md) · [L4 →](04-cloud.md)
