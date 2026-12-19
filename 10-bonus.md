# 10. HTTP/2 · volitelný bonus

*Lecture 10 · lecture10-1p.pdf*

Na hlavní přípravu stačí skončit u devítky. Pokud máš pár minut navíc, zapamatuj si tento rozdíl.

**Keep-alive** dovolí znovu použít spojení. **Multiplexing** HTTP/2 dovolí po témže TCP spojení současně přenášet více výměn. Zprávy se rozdělí do binárních rámců, například HEADERS a DATA. Číslo streamu umožní příjemci přiřadit proložené rámce správné výměně. Protokol lze dohodnout při TLS přes ALPN. (4–14)

### Jeden příklad na prokládání rámců · s. 6–14

Prohlížeč čeká na velký obrázek (stream 1) a krátký stylopis (stream 3). V jednom spojení mohou rámce odpovědí dorazit třeba takto.

```text
HEADERS 1 → DATA 1 → HEADERS 3 → DATA 3 (konec) → DATA 1 (konec)
```

Odpověď na stylopis skončila dřív, i když začala později. Klient přiřadí části zpráv podle ID streamu. Z pohledu aplikace jde pořád o dva samostatné HTTP požadavky a jejich odpovědi.

### Další pojmy, které stačí poznat

- Priorita vyjadřuje preferenci při rozdělování prostředků. Flow control omezuje objem dat podle dostupného okna spojení i streamu. WINDOW_UPDATE přidá prostor. (16–21)
- Server push umožňuje předem nabídnout další zdroj. Když ho klient už má, může jít o zbytečný přenos. HPACK šetří opakované hlavičky pomocí statické a dynamické tabulky. (23–29)

**Proč může ztráta jednoho segmentu zdržet více streamů?** TCP musí předávat bajty v pořadí. Chybějící část proto může zablokovat i data jiných streamů. HTTP/3 využívá QUIC nad UDP s nezávislým doručováním streamů. Identifikátor spojení pomáhá při změně sítě. (34–38)

[Zpět na rozcestník](README.md)
