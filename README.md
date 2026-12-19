# CT1 · Příprava ke zkoušce

**Hlavní látka končí přednáškou 9.** Cílem je umět nakreslit systém, vysvětlit rozhodnutí a předvídat, co se stane při změně nebo poruše. Otázky jsou vlastní procvičování podle slidů Tomáše Vitvara, Cloud Technologies 1, zimní semestr 2026/27. Oficiální okruhy nejsou k dispozici.

## Jak se učit

1. [Přednášky 1–5 · Od objednávky ke kontejneru](01-05.md) — navrhni služby, jejich komunikaci, hranice dat a prostředí pro běh.
2. [Přednášky 6–9 · Od nasazení k výkonu](06-09.md) — vysvětli cestu od manifestu k běžící aplikaci, cestu požadavku a chování při zátěži.
3. [Zkouška nanečisto · 8 situací a 6 výpočtů](zkouska.md) — odpovídej bez poznámek. Rozbalovací řešení obsahují čísla stran pro návrat ke zdroji.

Čísla stran odkazují na původní soubory `lecture1-1p.pdf` až `lecture10-1p.pdf`. Prezentace nejsou součástí repozitáře.

## Poslední opakování bez poznámek

| Přednáška | Dokážu vysvětlit… |
|---|---|
| 1 · Architektury IS | proč stejný formát zpráv nestačí a kam přesunout logiku z tlustého klienta? |
| 2 · Služby | jak může být košík stavový a služba stateless? Kdy zvolit frontu a kdy pub/sub? |
| 3 · Mikroslužby | jak vyčlenit platby, napravit částečný neúspěch a omezit šíření výpadku? |
| 4 · Cloud | co spravuji u jednotlivých modelů a jak oddělím data firem? |
| 5 · Kontejnery | kdo spouští proces, co izoluje jádro a kam jdou zápisy? |
| 6 · Koordinace | kdo vytváří Pod, kdo ho umístí a proč se při ztrátě většiny zastaví zápisy? |
| 7 · Workloady | co nasadit pro API, DB, export a logy a jak Service objeví nové cíle? |
| 8 · Síť | kde se rozhoduje podle IP, kde podle URL a co zůstane po pádu backendu? |
| 9 · Výkon | proč roste p99 při nízkém CPU a kdy může další replika uškodit? |

**Zkus si nakreslit dvě schémata na jeden papír.** V prvním změň image a sleduj vznik nového Podu. Ve druhém pošli z prohlížeče požadavek na /api/orders až do DB. U každé šipky řekni, kdo rozhoduje, co musí znát a co se stane při výpadku cíle. U manifestu stačí popsat, co nastavuješ a jak se to projeví.

---

[Volitelná 10 · HTTP/2 na pár minut](10-bonus.md) je samostatný doplněk mimo test.
