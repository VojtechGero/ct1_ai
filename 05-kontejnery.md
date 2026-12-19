# 5. Kontejnery

[Rozcestník](README.md) · [← L4](04-cloud.md) · [L6 →](06-koordinace.md)

*Lecture 5 · lecture5-1p.pdf · čísla stran podle prezentace*

## Co je po spuštění skutečně na hostiteli · s. 3–8

**Co se spouští?** Image je přenositelná předloha, registry ji skladuje a kontejner je konkrétní instance. Běžné linuxové kontejnery sdílejí jádro hostitele. VM má vlastní hostované jádro. Proto lze kontejnery spouštět s menší režií, ale chyba společného jádra může zasáhnout více kontejnerů. Kata přidává hranici microVM s vlastním jádrem pro Pod. (3–8, 16–19)

Rozliš tři okamžiky. Při **build** vznikne artefakt z popisu sestavení. Při **pull** se obsah vrstev přenese z registry na konkrétní uzel. Teprve při **run** vznikne instance s vlastním zapisovatelným stavem a procesy. Jeden artefakt tedy může být uložen ve více uzlech a každý z nich může spustit několik instancí.

### Cestu požadavku vysvětli po odpovědnostech

```text
Docker CLI → Docker Engine ─────┐
kubelet → CRI ──────────────────┴→ containerd → shim → runc → jádro Linuxu
```

CRI je rozhraní kubeletu k runtime. OCI standardizuje formát image, distribuci a spuštění. Containerd spravuje image, snapshoty a životní cyklus. Shim zůstává u kontejneru i při restartu démona. Runc nastaví izolaci a spustí proces. (5–7)

1. Docker klient je jeden možný vstup. Předá požadavek přes API enginu. V Kubernetes roli klienta runtime plní kubelet na příslušném uzlu.
2. Containerd řeší dlouhodobější správu. Zná image, přichystá pohled na soubory a sleduje životní cyklus kontejneru. Alternativou pro CRI je CRI-O.
3. Shim poskytuje spojení s konkrétní instancí. Díky oddělení od hlavního démona nemusí restart containerd znamenat ukončení běžících aplikací.
4. Nízká úroveň (například runc) nastaví prostředí pomocí mechanismů jádra a vytvoří proces. Aplikace dál provádí systémová volání do jádra.

**Proč lze použít image vytvořenou Dockerem na uzlu bez Docker Engine?** Formát vrstev, konfigurace a manifestu určuje OCI image specification. Přenos s registry popisuje distribution specification a spuštění z připraveného souborového systému runtime specification. Kubelet komunikuje přes CRI s kompatibilním runtime. Na obrázku proto nesahej po Docker CLI jako po nutném mezičlánku Kubernetes.

## Linux namespaces a cgroups · s. 10–14

**Co proces vidí a kolik smí spotřebovat?** (10–14) Namespaces oddělují pohled na procesy (PID), síť, přípojné body souborových systémů, jméno hostitele (UTS), IPC a identitu uživatele. UID 0 uvnitř může být venku běžný uživatel. Cgroups měří a omezují CPU, paměť a I/O. Cgroup namespace oddělí pohled na jejich hierarchii.

| Mechanismus | Co konkrétně odděluje | Jak to poznáš |
|---|---|---|
| mnt | Sadu přípojných bodů | Stejná cesta může vést do jiného stromu souborů |
| UTS | Mimo jiné hostname | Proces uvnitř čte jiné jméno než hostitel |
| IPC | Fronty zpráv, semafory a sdílenou paměť | Lokální IPC objekt nemusí být dostupný dalšímu kontejneru |
| PID | Číslování a viditelnost procesů | Tentýž proces je uvnitř PID 1, venku má jiné číslo |
| time | Posuny monotónních hodin a času od startu | Při obnově jinde lze zachovat pohled na uplynulý čas |
| net | Rozhraní, trasy a sockety | Procesy v různých síťových prostorech mohou poslouchat na stejném portu |
| user | Mapování UID a GID | Vnitřní root může odpovídat neprivilegovanému účtu hostitele |
| cgroup namespace | Viditelnou část hierarchie cgroups | Proces nemusí vidět nadřazené skupiny hostitele |

**Příklad s identitou.** Mapování ze s. 13 začíná uvnitř od 0, venku od 100000 a zahrnuje 65536 čísel. Vnitřní UID 1000 tedy znamená vnější UID 101000. Poslední vnitřní 65535 odpovídá 165535. Skutečný root hostitele s UID 0 do tohoto mapování vůbec nespadá.

**Příklad se sítí.** V samostatných net namespaces mají kontejnery A a B každý vlastní síťový zásobník. V obou může poslouchat služba na portu 8080. Jedna strana virtuálního páru veth je uvnitř, druhá může být připojená k bridge hostitele. Přístup zvenku na publikovaný port se v příkladu Dockeru řeší přes NAT nebo proxy. Pokud ale dva procesy sdílejí síť jednoho Podu, stejná adresa a port už patří do stejného prostoru. Sidecar proto může volat aplikaci přes localhost a současně si musí dát pozor na obsazení portu.

**Příklad se spotřebou.** Dvě aplikace na sebe přes PID namespace nevidí, přesto soutěží o stejná jádra. Pro měření a omezení spotřeby potřebuješ cgroups. Změna viditelnosti hierarchie sama nezmění CPU kvótu.

## Kde leží hranice izolace · s. 16–19

| Pod s runc | Pod s Kata Containers |
|---|---|
| Aplikace a sidecar běží jako izolované procesy vůči hostitelskému jádru | Aplikace a sidecar běží uvnitř microVM se svým jádrem |
| Jádro sdílejí i další Pody hostitele | Každý takto spuštěný Pod má vlastní guest kernel |
| Runtime používá namespaces a cgroups přímo na hostiteli | Uvnitř VM vytváří kontejnery kata-agent, izolace procesů se používá dál |

Rootless běh, omezení oprávnění a filtrování systémových volání zmenšují možnosti procesu. Stále však pracuje se sdíleným jádrem. MicroVM přidává hardwarovou virtualizaci přes KVM, malé VMM a jen potřebná zařízení, zejména síť a disk. Získáváš další hranici oddělení za cenu vlastního jádra a práce navíc při startu. V příkladu s Kata se přitom nemění OCI image ani způsob, jak kubelet mluví s runtime.

Pro dva pomocné kontejnery důvěryhodné aplikace je společná síť praktická. Když je cílem izolovat výpočty dvou nezávislých zákazníků pomocí dvou microVM, nedávej je do téhož Kata Podu. Právě Pod určuje hranici této VM.

## OverlayFS a cena změny · s. 21–23

**Co se zapisuje?** (21–26) OverlayFS spojí spodní vrstvy image jen ke čtení a vlastní zapisovatelnou vrstvu kontejneru. Při změně spodního souboru se vytvoří kopie nahoře. Stejné spodní vrstvy mohou používat další instance. Dockerfile určuje postup sestavení. Multi-stage build dovolí v první fázi použít celý překladač a do výsledné image zkopírovat jen potřebný výstup.

Představ si image obsahující soubor /app/config s hodnotou A.

| Událost | Spodní vrstva | Horní vrstva první instance | Co při čtení vidí první / druhá instance |
|---|---|---|---|
| Start dvou instancí | A | prázdná | A / A |
| První zapíše B | A | kopie s B | B / A |
| První se zastaví a znovu spustí jako tentýž Docker kontejner | A | B | B / A |
| První odstraním a vytvořím z původní image znovu | A | nová prázdná | A / A |

Containerd uchovává rozbalené vrstvy jako snapshoty se vztahem k předchůdcům. Aplikace čte sjednocený pohled (merged). Pokud má změna přežít výměnu instance, připoj svazek nebo bind mount. V Kubernetes při restartu kontejneru počítej s novou zapisovatelnou vrstvou. Rozliš ho od opětovného startu téhož zastaveného Docker kontejneru.

## Jak číst Dockerfile a stavový diagram · s. 24–26

**Problém.** Každá změna jednoho zdrojového souboru znovu spouští drahou instalaci závislostí. Jak může pomoci pořadí instrukcí?

```text
Původní postup                       Upravený postup
základní image                        základní image
kopie všech souborů                   kopie popisu závislostí
instalace závislostí                  instalace závislostí
sestavení aplikace                    kopie zbývajících zdrojů
                                      sestavení aplikace
```

Změněný vstup zneplatní daný krok a v této posloupnosti i následující kroky. Vpravo lze při změně samotného kódu použít dřívější instalaci. Pokud se změní seznam závislostí, je její opakování naopak žádoucí. RUN, COPY a ADD vytvářejí změny souborových vrstev. Další instrukce mohou jen nastavovat metadata.

Multi-stage build řeší jinou otázku. V první fázi použiješ zdrojové kódy, překladač a nástroje. Ve druhé začneš z nové menší základní image a převezmeš z první pouze připravený program a potřebné soubory. Překladač tak není součástí produkčního prostředí.

Na s. 26 si rozliš stažení image, vytvoření nové instance, spuštění příkazu v již běžící instanci (exec), zastavení a opětovný start. Commit může zachytit změny do nové image. Push předá image do registry. Odstranění kontejneru a odstranění uložené image jsou dvě různé operace.

## Ověř si porozumění

<details><summary>Dva kontejnery ze stejné image upraví stejnou cestu. Co uvidí třetí nová instance?</summary>

Bez sdíleného svazku původní obsah image. Každý zápis skončil v samostatné horní vrstvě. Zastavení procesu a odstranění kontejneru jsou různé kroky. Pro data, která mají přežít náhradu instance, připoj trvalé úložiště.

</details>

<details><summary>Jeden proces se hlásí jako PID 1 a na hostiteli jako PID 8271. Kde se vzala druhá kopie?</summary>

Druhá kopie nevznikla. Dva PID namespaces poskytují odlišné číslování téhož procesu.

</details>

<details><summary>Proč malá finální image ještě nedokazuje rychlé sestavení?</summary>

Multi-stage může vynechat nástroje ve výsledku, ale nákladná kompilace může běžet při každém buildu znovu. Sleduj zvlášť obsah finální fáze a zneplatnění cache.

</details>

<details><summary>Která změna lépe oddělí jádra zákazníků, snížení limitu CPU nebo Kata pro oddělené Pody?</summary>

Kata s vlastní microVM pro každý Pod. CPU limit mění spotřebu času procesoru a nepřidá vlastní jádro.

</details>

---

[Rozcestník](README.md) · [← L4](04-cloud.md) · [L6 →](06-koordinace.md)
