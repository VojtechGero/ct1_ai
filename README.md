# CT1 · Příprava ke zkoušce

**Hlavní výklad vede od [první přednášky](01-architektura-is.md) po [devátou](09-vykon.md).** Každá má svůj soubor, rozebrané příklady a čtyři otázky s rozbalovací odpovědí. Po devítce následuje procvičování. HTTP/2 je zvlášť jako volitelný doplněk.

Materiály vycházejí z prezentací Tomáše Vitvara *Cloud Technologies 1, zimní semestr 2026/27*. Čísla stran odpovídají souborům `lecture1-1p.pdf` až `lecture10-1p.pdf`. Příklady s obměněnými čísly a zkouškové otázky jsou vytvořené pro procvičení podle slidů. Oficiální okruhy nejsou k dispozici. Původní PDF zůstávají mimo repozitář.

## Výklad po přednáškách

| Přednáška | Co si po přečtení zkus bez poznámek |
|---|---|
| [01 · Architektura informačního systému](01-architektura-is.md) | Nakresli změnu tarifu jako proces a jako komunikaci aplikací. Vysvětli, kde se liší syntaxe a význam. |
| [02 · Služby a integrace](02-sluzby.md) | Obhaj stavový košík nad stateless API. Porovnej polling, frontu, odběr událostí a datovou pipeline. |
| [03 · Mikroslužby](03-mikrosluzby.md) | Rozděl monolit, nakresli obě varianty sagy, navrhni kompenzaci a najdi vzory v k8shell. |
| [04 · Cloudové architektury](04-cloud.md) | Podle odpovědnosti zvol službu. Odděl izolaci dat a běhu, vysvětli rozhodnutí mezi edge a cloudem. |
| [05 · Kontejnery](05-kontejnery.md) | Sleduj start procesu přes runtime. Vysvětli namespaces, cgroups, microVM, vrstvy a build cache. |
| [06 · Kubernetes a koordinace](06-koordinace.md) | Odliš konflikt při zápisu, převzetí Lease a volbu v Raftu. Spočítej, kdo má většinu. |
| [07 · Workloady a služby](07-workloady.md) | Navrhni orders s DB, proveď rollout a vysvětli cestu paketu přes ClusterIP i návrat přes Helm. |
| [08 · Spojení, proxy a load balancing](08-site.md) | Spočítej cenu navazování spojení. Najdi místo výběru backendu, změnu IP a ukončení TLS. |
| [09 · Výkon a vysoká dostupnost](09-vykon.md) | Odvoď kapacitu poolů, rozpočet chyb, CPU kvótu a HPA. Interpretuj výsledek zátěžového testu. |

## Zkouška nanečisto

- [I · Osm situací a šest výpočtů](zkouska.md) pokrývá jednotlivé mechanismy. Odpověz nahlas, ukaž postup a až potom rozbal řešení.
- [II · Dvě souvislé případové úlohy](zkouska-2.md) přidávají deset navazujících otázek. Nejdřív navrhneš objednávání konektivity pro více firem, potom vyřešíš incident při špičce.

## Rychlé opakování

Původní stručné přehledy jsou tu pro další průchod látkou. [L1–5 · Od objednávky ke kontejneru](01-05.md) a [L6–9 · Od nasazení k výkonu](06-09.md).

Před zkouškou si nakresli **dva obrázky stejného systému**. V prvním změň image a sleduj vznik nového Podu. Ve druhém pošli z prohlížeče požadavek na /api/orders až do DB. U každé šipky řekni, kdo rozhoduje, co se přenáší a co se stane při výpadku cíle. U manifestu vysvětli, kterou vlastnost nastavuješ, kdo ji použije a jak poznáš chybu.

---

### Vedlejší přednáška

[10 · HTTP/2 a rozdíl proti HTTP/3](10-bonus.md) je krátká samostatná sekce mimo obě cvičné zkoušky.
