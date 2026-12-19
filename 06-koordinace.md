# 6. Kubernetes a koordinace clusteru

[Rozcestník](README.md) · [← L5](05-kontejnery.md) · [L7 →](07-workloady.md)

*Lecture 6 · lecture6-1p.pdf · čísla stran podle prezentace*

## Proč Kubernetes a co za nás nevyřeší · s. 3–7

Při **lift and shift** přestěhuješ aplikaci do cloudu v původní podobě. Změní se způsob získání infrastruktury. Pokud aplikace spoléhá na jediný lokální soubor a konkrétní server, další kopie samy od sebe nezačnou sdílet stav. Cloud native návrh počítá s výměnou instancí, pozorovatelností, volnou vazbou a automatizovatelnými změnami. Často vyžaduje úpravu aplikace.

Kubernetes oddělí tři otázky. U výpočtu popíšu, co poběží, a scheduler řeší kde. U storage žádám o prostředky a konkrétní backend se vyřeší zvlášť. U sítě se obracím na stabilní službu, zatímco adresy Podů se mění. Rozhraní těchto objektů je použitelné v lokálním i spravovaném clusteru. Dostupná infrastruktura přitom nemusí být stejná.

## Od požadavku ke třem běžícím replikám · s. 7–12

**Nakresli, co se stane po požadavku na tři repliky.** (3–12 a L7 s. 3–5)

```text
klient → API server ↔ etcd
             ↕
       controllers, scheduler, kubelet
                                  ↓ CRI
                              runtime → kontejnery
```

1. Klient předá Deployment s požadovaným stavem. API server uloží objekt do etcd. Ostatní komponenty pracují přes API. Watch je informuje o změnách.
2. Deployment controller zajistí ReplicaSet. Jeho controller při rozdílu mezi třemi požadovanými a dvěma existujícími Pody vytvoří chybějící objekt Pod.
3. Scheduler vybere vhodný uzel pro dosud nepřiřazený Pod a zapíše přiřazení přes API.
4. Kubelet na vybraném uzlu požádá runtime o spuštění kontejnerů a hlásí stav. Teprve připravená replika má přijímat běžný provoz.
5. Řídicí smyčky stále dorovnávají rozdíl mezi požadovaným a pozorovaným stavem (reconciliation). Při pádu kontejneru může zasáhnout místní kubelet. Při ztrátě uzlu reaguje node controller na jeho nedostupnost. Když celý Pod zanikne, ReplicaSet zajistí náhradu.

### Jak bys vysvětlil manifest ústně?

„Chci tři kopie webu. K tomuto workloadu patří Pody s příslušným štítkem. Šablona určuje, jakou image použít, jak Pody označit a který port aplikace používá.“ To stačí k popisu záměru na s. 10. Uvedení portu v popisu kontejneru samo nezajistí stabilní veřejnou adresu.

**Observe → Diff → Act.** Smyčka pozoruje stav, určí rozdíl a udělá krok k cíli. Controller běžně mění další objekty přes API. Nečeká, že jeden příkaz naráz vyřeší celý systém.

| Okamžik | Co vidí jednotlivé části | Kdo má práci |
|---|---|---|
| Původní stav | Požadovány i evidovány 3 Pody | Není co doplňovat |
| Uživatel nastaví 5 | Šablona stejná, cílový počet vyšší | Deployment promítne počet do ReplicaSetu |
| Vzniknou 2 nové objekty Pod | Existuje 5 objektů, nové nemají uzel | Scheduler hledá vhodné uzly |
| Jedna image nejde stáhnout | Pod má uzel, kontejner nenaběhl | Kubelet a runtime hlásí problém |
| Chybná image je opravena v šabloně | Jde o novou verzi | Deployment zahájí výměnu přes nový ReplicaSet |

Rozliš počet objektů, počet spuštěných kontejnerů a počet připravených backendů. Existující, ale nepřipravený Pod nemusí vyvolat vznik stále dalších kopií. Ověř fázi, ve které se pokrok zastavil.

## Proč nestačí jen sdílet databázi · s. 12–19

**Tři různé problémy koordinace** (12–20)

| Problém | Mechanismus | Co se stane při konfliktu |
|---|---|---|
| Dva klienti upraví stejný objekt | Optimistická kontrola verze. Čtu hodnotu i verzi a podmiňuji jí zápis. | Zastaralá aktualizace dostane 409. Načtu aktuální objekt a znovu do něj promítnu svou změnu. |
| Více kopií controlleru, jednat má jedna | Lease je časově omezený a obnovovaný záznam o držiteli. | Po expiraci zájemci zkusí zápis se stejnou verzí. Uspěje jeden. Ostatní sledují nového držitele. |
| Repliky etcd musí souhlasit na pořadí zápisů | Raft replikuje log a volí jeho vedoucí uzel. | Bez většiny nelze potvrdit nové zápisy. |

Pesimistický zámek by blokoval ostatní už při úpravě. Optimistický postup nechá oba pracovat a konflikt zjistí při zápisu. Watch může navázat od známé revize.

### 1. Objekt má verzi, klient má starou kopii

Etcd uchovává stav clusteru jako klíče a hodnoty. V modelu přednášky má každý zápis revizi. Verze objektu odpovídá jeho poslední změně. Mezi dvěma zápisy objektu mohou proběhnout zápisy jiných objektů. Na verzi proto nahlížej jako na údaj pro kontrolu shody. Watch se přihlásí ke změnám od známého bodu a controller může místo pravidelného dotazování reagovat na události.

| Čas | Správce | CI | Uložený objekt |
|---|---|---|---|
| t0 | načte v7 | načte v7 | 3 repliky, image A |
| t1 | zapíše počet 5 s podmínkou v7 | zatím sestavuje změnu | v8, 5 replik, A |
| t2 | hotovo | odešle svůj starý objekt s image B a v7 | konflikt, dál 5 a A |
| t3 | | načte v8, promítne změnu image a zapíše | v9, 5 a B |

Pouhé přepsání čísla verze v původním těle by nesprávně vrátilo tři repliky. Oprava spočívá v opětovné aplikaci **vlastního záměru** na aktuální obsah. Při pesimistickém zamykání z porovnání na s. 15 by druhý klient čekal už při čtení zamčeného řádku, ale získal by rovnou novější obsah.

### 2. Kdo z více kopií má řídit práci?

Máme tři instance řídicí komponenty pro případ výpadku. Pokud by dvě současně zpozorovaly chybějící Pod, mohly by každá zvlášť začít nápravu. Lease určuje, kdo má právě jednat. Držitel A záznam obnovuje, B a C sledují změny. Jakmile A přestane obnovovat a platnost skončí, B i C mohou zkusit převzetí. Oba čtou revizi 10. Když C zapíše první, B už s verzí 10 neuspěje.

Expirace umožní pokračovat i po pádu držitele bez explicitního uvolnění. Podmínka verze řeší závod při převzetí. Samotný tento postup už předpokládá, že sdílené úložiště umí rozhodnout pořadí zápisů. Jak to dělá samotné etcd?

### 3. Proč repliky etcd potřebují stejné pořadí?

Dvěma klientům se podaří téměř současně navrhnout x = 5 a x = 7. Kdyby různé uzly nezávisle potvrdily oba jako revizi 8, po přečtení stejné revize by záleželo na konkrétním uzlu. Leader seřadí změny v logu a ostatní repliky je použijí ve stejném pořadí. Vysvětli rozdíl mezi řazením zápisů v úložišti a kontrolou zastaralého obsahu u klienta. Ani jedno samo nenahrazuje druhé.

## Raft na příkladu pěti uzlů · s. 19–33

**Raft na papíře** (19–33). Follower dostává heartbeat. Po náhodném timeoutu se stane kandidátem, zvýší volební období (term), hlasuje pro sebe a požádá ostatní o hlas. Uzel dá v období nejvýše jeden hlas a kontroluje aktuálnost logu kandidáta podle období posledního záznamu, při shodě podle indexu. Většina zvolí leadera. Při rozdělení hlasů následuje další pokus s novým termem. Starý leader po zjištění vyššího termu ustoupí. Leader řadí zápisy a replikuje je na followery.

### Přehraj si obrázky ze s. 21–32

| Fáze | Co se stane | Rozhodující pravidlo |
|---|---|---|
| První volba | B získá většinu v termu 1, začne rozesílat heartbeat | Zprávy leadera obnovují časovače followerů |
| B spadne | C získá ve druhém období vlastní hlas a hlasy A, D, E | Čtyři hlasy převyšují potřebné tři |
| Rozdělení hlasů | Ve třetím období kandidují C a E. A hlasuje pro C, D pro E, B je mimo | Dva proti dvěma bez většiny, žádný vítěz |
| Nový pokus | V termu 4 získá C většinu | Náhodné timeouty snižují pravděpodobnost stejného střetu |
| Návrat B | B má starý term 1, A už zná term 4 | B po zjištění vyššího období ustoupí a doplní log |

**Proč nemohou vyhrát dva kandidáti ve stejném termu?** Jakékoli dvě trojice z pěti členů musejí sdílet alespoň jeden uzel. Společný uzel by musel hlasovat dvakrát, což pravidlo zakazuje. Při rozdělení sítě se počet členů pro výpočet většiny svévolně nezmenší.

**Jak zvolit mezi dvěma logy?** Volební období kandidáta a období posledního záznamu v jeho logu jsou odlišná čísla. Při porovnání logů má přednost vyšší term posledního záznamu. Až při shodě rozhoduje index. Má-li volič poslední záznam (term 4, index 12), kandidát s (3, 17) je pozadu přes větší index. Kandidát se (4, 12) projde kontrolou aktuálnosti. Hlas ještě závisí na termu volby a na tom, zda ho volič už nedal jinému.

**Co znamená ztráta kvóra pro obchod?** Již běžící Pody mohou dál obsluhovat provoz, pokud fungují jejich závislosti a stávající síťová pravidla. Nelze spoléhat na potvrzování změn stavu clusteru ani na nové plánování. Databáze objednávek a etcd mají jiné účely. Výpadek jednoho systému sám neříká, že se v druhém ztratila data.

## Ověř si porozumění

<details><summary>Pět uzlů se rozdělí 2 + 3. Původní leader je ve dvojici. Co může potvrdit? Pomohl by šestý uzel?</summary>

Kvórum je ⌊N/2⌋ + 1. Dvojice nepotvrdí nové zápisy. Trojice může zvolit leadera a pokračovat. Po spojení se starý leader podřídí vyššímu termu. Pět uzlů potřebuje tři, šest potřebuje čtyři. Obě sestavy snesou dva výpadky. Ztráta kvóra etcd sama o sobě neznamená okamžité ukončení již běžících kontejnerů.

</details>

<details><summary>Jak se liší leader controller manageru od leadera etcd?</summary>

První získává přes Lease právo aktivně vykonávat řídicí práci. Druhý je zvolen Raftem uvnitř úložiště a určuje pořadí změn replikovaného logu. Lease je jedním z objektů uložených pomocí této infrastruktury.

</details>

<details><summary>Sedmičlenný cluster se rozdělí na skupiny 3, 2 a 2. Kdo pokračuje v zápisech?</summary>

Nikdo. Největší skupina není většina, potřebujeme čtyři hlasy. Samotná přítomnost původního leadera tento požadavek nemění.

</details>

<details><summary>Pod už má přidělený uzel, ale chybí image. Co zkontroluješ před změnou scheduleru?</summary>

Umístění už proběhlo. Ověř odkaz na image, dostupnost registry a hlášení runtime a kubeletu na vybraném uzlu.

</details>

---

[Rozcestník](README.md) · [← L5](05-kontejnery.md) · [L7 →](07-workloady.md)
