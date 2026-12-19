# 2. Služby a integrace

[Rozcestník](README.md) · [← L1](01-architektura-is.md) · [L3 →](03-mikrosluzby.md)

*Lecture 2 · lecture2-1p.pdf · čísla stran podle prezentace*

## Co vlastně nabízím klientovi · s. 3–5

**Služba** poskytne spotřebiteli efekt, třeba zaplacení nákupu. Implementace říká, jak se to uvnitř provede. Rozhraní popisuje data, operace, veřejný proces a technické podmínky přístupu. Kontrakt zahrnuje popis rozhraní a podmínky užití včetně zabezpečení a SLA. Volná vazba dovoluje změnit vnitřek při zachování kontraktu. REST popisuje styl rozhraní, mikroslužba má vlastní nasazení. (3–8)

Vezmi zaplacení a doručení knihy. Z obchodního pohledu zákazník získá zaplacenou a doručenou knihu. Z konceptuálního pohledu řešíš, jestli službu najdou a použijí různí spotřebitelé bez znalosti jejího vnitřku. Logický pohled oddělí rozhraní od implementace. Softwarový pohled rozliší obchodní službu nákupu od podpůrné služby přenosu zpráv. Technologický pohled řeší konkrétní provedení.

U RPC uvažuješ v operacích, třeba „zavolej zaplacení objednávky 42“. U zdrojově orientovaného návrhu identifikuješ zdroj a pracuješ s jeho reprezentací, třeba „vytvoř platbu náležící objednávce 42“. Stejný obchodní efekt může mít jiné rozhraní. OpenAPI, WSDL nebo .proto pomohou popsat technickou dohodu. Z popisu datového typu se klient sám nedozví garantovanou dostupnost ani důsledky opakování požadavku.

**Test volné vazby.** Poskytovatel nahradí relační databázi jiným úložištěm. Pokud spotřebitel používá pouze zachované rozhraní, jeho kód změnu nemusí pocítit. Jestli čte tabulky poskytovatele, bude znát jejich strukturu i po zavedení API. Skutečná vazba se pozná podle toho, co všechno musíš při změně upravit.

## Veřejný proces jako stavový automat · s. 6–9

```text
otevřít → prázdný → přidat → s položkami → checkout → čeká na platbu → zaplatit → zaplaceno → odeslat
                                 ↑    |
                                 └────┘ přidat další
```

Veřejný proces určuje povolené přechody. Odeslání před zaplacením poruší stavové pravidlo i se správně vyplněnými daty (409 Conflict). HATEOAS dovoluje klientovi objevit dostupné další kroky z odkazů v odpovědi. **Stateless** znamená, že další požadavek vyřídí libovolná instance. Klient předá potřebný kontext, stav košíku může ležet ve sdílené DB. (6–9)

Příklad dvou replik. První přijme přidání knihy a uloží obsah košíku pod jeho ID. Druhá obdrží požadavek na checkout s potřebným kontextem, načte stejný košík a může přechod povolit. Kdyby jediná kopie ležela v paměti první repliky, druhá nedokáže rozhodnout. Samotné ID v požadavku problém nevyřeší, pokud se podle něj nedá stav dohledat.

| Výchozí stav | Požadavek | Správná reakce |
|---|---|---|
| Prázdný | checkout | Odmítnout, chybí položky |
| Obsahuje knihu | přidat druhou | Změní se obsah, stav automatu zůstane stejný |
| Po checkoutu | zaplatit | Po úspěchu přejít do zaplaceno |
| Zaplaceno | odeslat | Přechod do odesláno |

HATEOAS dovoluje v odpovědi nabídnout jen právě použitelné odkazy. Dříve získaný odkaz může zastarat, například po změně z jiného okna. Proto server znovu zkontroluje stav při provedení operace. Skrytí tlačítka v klientovi nestačí.

## Tři způsoby integrace · s. 11–19

Point-to-point propojí dvojici přímo. S množstvím dvojic přibývají samostatné převody a vazby. ESB soustředí mediaci, messaging a řízení procesů, takže různé protokoly lze propojit na společném místě. Interoperabilitu ověř i na významu dat a očekávaném pořadí volání.

**Přes služby.** Aplikace požádá vlastníka dat o operaci. Může tak zachovat jeho kontroly. Na obou koncích musí být shoda na zprávě, účinku i pořadí operací. Přímé propojení šesti aplikací každé s každou představuje 6 × 5 / 2 = 15 dvojic. Sedmá přidá šest dalších. Je to horní mez pro plné obousměrné propojení. Pro dvě aplikace s jediným převodem se centrální sběrnice nemusí vyplatit.

**Přes data.** Zápis do cizí tabulky může obejít pravidlo, že odeslání vyžaduje zaplacení. I pouhé čtení váže spotřebitele na schéma. Hromadné analytické zpracování proto navrhni jako samostatný tok. Pipeline tvoří orientovaný graf bez cyklů. Po extrakci objednávek a zákazníků může následovat jejich spojení, až když jsou připravené oba vstupy.

- ETL čistí a transformuje před nahráním. Cíli předáváš už upravená data.
- ELT nejdřív uloží surová data a výpočty provede v cílovém prostředí. Novou transformaci lze spustit nad uloženým vstupem.
- CDC čte změny z databázového logu a předává je dál. Změna řádku nemusí sama vysvětlovat obchodní důvod změny. To se liší od události „objednávka zaplacena“, kterou vědomě publikuje aplikace.

**Přes zprávy.** Broker časově oddělí odesílatele od příjemce. Krátká špička se projeví růstem fronty a pracovníci ji mohou později vyprázdnit. Pokud dlouhodobě přichází víc práce, než umějí odebrat, zpoždění roste dál. Stav u odběratele může dočasně zaostávat (eventual consistency).

## Směr spojení a čekání na výsledek · s. 19–24

| Potřeba | Volba a důsledek (11–24) |
|---|---|
| Hned ověřit cenu | Synchronní API. Volající čeká a pocítí zpomalení závislosti. |
| Přenést v noci celý katalog | ETL data vytěží, transformuje a nahraje do cíle. U ELT se transformace provádí až v cíli. |
| Průběžně zpracovávat změny | Proud událostí zpracovávají odběratelé. |
| Dlouhá operace, klient se umí doptat | Polling. Po potvrzení přijetí se klient ptá na stav. Kratší interval znamená více dotazů. |
| Jednu úlohu má převzít jeden z pracovníků | Fronta oddělí odeslání od zpracování. Příjemci si rozdělují práci. |
| O nákupu musí vědět sklad i analytika | Publish/subscribe. Každý odběr dostane událost. |

### Tři průběhy stejného exportu

1. **Synchronně.** Klient pošle požadavek a na stejnou interakci dostane soubor. Jednoduché pro rychlou práci. Při dlouhém výpočtu klient stále čeká.
2. **Polling.** Server odpoví přijetím (HTTP 202) a adresou výsledku (Location). Klient se vrací pro stav až do dokončení. Všechna spojení může iniciovat klient za firewallem. Jednotlivé dotazy jsou synchronní, celý export asynchronní.
3. **Zprávy.** Klient vloží požadavek s identifikátorem do fronty. Jeden pracovník jej vyzvedne a výsledek odešle do odpovědní fronty se stejným korelačním ID. Dvě úlohy mohou skončit v opačném pořadí. Při přímém callbacku by naopak musel být dostupný příchozí endpoint klienta.

### Co přesně se potvrdilo?

Při doručení alespoň jednou může pracovník uložit fakturu a spadnout před potvrzením zprávy brokeru. Broker ji předá znovu. **Idempotentní zpracování** znamená, že opakování téže práce nepřidá druhou fakturu. Příjemce může podle jednoznačného ID operace rozpoznat již provedený účinek. Korelační ID řeší přiřazení odpovědi. Samo opakování nezastaví.

U publish/subscribe producent nemusí vědět, kdo poslouchá. Nového odběratele přidáš bez změny producenta. Trvalý odběr dovolí uchovat události pro dočasně odpojeného odběratele. Pokud potřebuješ jistotu, že sklad rezervoval knihu, vyžádej si výsledek rezervace. Samotné publikování nedává tuto informaci.

## Ověř si porozumění

<details><summary>Proč po přijetí zprávy do fronty ještě nesmím ukázat „zaplaceno“?</summary>

Potvrzení přijetí vypovídá o předání práce. Platba může později selhat. Zobraz průběžný stav a konečný výsledek zjisti dotazem na stav nebo zprávou o dokončení.

</details>

<details><summary>Jak udělat, aby sklad i účtárna dostaly každou událost, ale dva pracovníci skladu si úlohy rozdělili?</summary>

Odděl odběr skladu od odběru účtárny. V rámci skladu nech pracovníky vybírat ze společné fronty. Stále počítej s opakovaným doručením při chybě.

</details>

<details><summary>Proč může polling dávat smysl, i když vyrobí víc požadavků?</summary>

Klient nepotřebuje veřejně dosažitelný endpoint. Úlohu lze dokončit po uzavření původního spojení. Interval dotazování volím podle kompromisu mezi zátěží a zpožděním zjištění výsledku.

</details>

<details><summary>V analytice chybějí včerejší objednávky. Musí zákazník nákup opakovat?</summary>

Nejdřív ověř stav v objednávkové službě. Pokud je správný a selhal přenos, zopakuj chybějící část pipeline nebo proveď dávkové dorovnání. Opakování obchodní operace by mohlo vytvořit další nákup.

</details>

---

[Rozcestník](README.md) · [← L1](01-architektura-is.md) · [L3 →](03-mikrosluzby.md)
