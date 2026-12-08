# Specifikace simulačního modelu vertikální farmy

## 1. Pěstované druhy rostlin

Model pracuje s rychle rostoucími druhy (např. **salát**, **bazalka**, **čínské zelí**; rozšiřitelné na libovolný počet druhů). Každý druh má vlastní parametry:

* **Doba růstu v sadbovacím plátu:** přibližně **10–15 dní** s ohraničeným normálním rozložením.
* **Doba růstu v květináči:** přibližně **20–30 dní** s ohraničeným normálním rozložením.
* **Šance na uhnití:** závisí na druhu (např. **0,5 %**); kontroluje se na konci růstu těsně před zahájením balení.
* **Velikost balení (`M_druh`):** počet rostlin stejného druhu v jedné přepravce (např. `M_salat`, `M_bazalka`, `M_zeli`).
* **Podíl v osevním plánu:** poměr, v jakém se jednotlivé druhy sadí.

## 2. Části modelu, zásoby a kapacity

### Zdroje a stanice

* **Pracovníci (`0–n`):** sdílená pracovní síla pro obsluhu pracovních stanic, balicí stanice a ovládacího panelu.
* **Pracovní stanice:** provádějí zasazení semínek do plátů a přesazení sazenic do květináčů.
* **Balicí stanice:** kompletuje přepravky po `M_druh` kusech stejného druhu a odesílá je do `SHIP`.
* **Ovládací panel:** vyžaduje pravidelnou obsluhu pracovníkem.

### Sklady a nosiče

* **Semínka:** na skladě v neomezeném množství (pro zjednodušení modelu).
* **Sadbovací pláty:**
* omezený počet **`S`**, uloženy na skladě,
* jeden plát pojme **`C`** semínek (např. `40`),
* po přesazení sazenic do květináčů se plát vrací zpět na sklad.


* **Květináče:**
* omezený počet **`K`**, uloženy na skladě,
* jeden květináč pojme **`D`** sazenic (např. `10`),
* po zabalení všech rostlin z květináče se květináč vrací zpět na sklad.


* **Přepravky:**
* počáteční zásoba **`P`** na skladě,
* doplňovány periodicky **1× za den** po **`PS`** kusech (nákup, vrácení od přepravců apod.).

### Zóny vertikální farmy

* **Zóna pro sazenice:** pojme maximálně **`ZS`** sadbovacích plátů.
* **Zóna pro rostliny:** pojme maximálně **`KS`** rostlin v květináčích.
* **Expedice (`SHIP`):** výstup naplněných přepravek s vyrostlými rostlinami.

## 3. Procesy a časy

### Sázení a růst sazenic

1. Pracovník na **pracovní stanici** zasadí **`C`** semínek do sadbovacího plátu.
* **Doba trvání:** `Uniform((C/3) - 3, (C/3) + 3)`.

2. Plát se přesune do **zóny pro sazenice** (kapacita `ZS` plátů).
3. Semínka rostou zhruba **10–15 dní** (ohraničené normální rozložení).

### Přesazování a růst rostlin

1. Po vyrostení sazenic proběhne na **pracovní stanici** přesazení do květináčů (po **`D`** sazenicích do květináče).
* **Doba trvání:** `Uniform((D/2) - 2, (D/2) + 2)`.

2. Prázdný sadbovací plát se vrací **zpět na sklad**.
3. Květináče se přesunou do **zóny pro rostliny** (kapacita `KS` rostlin — jiné místo ve farmě určené pro dorůstání).
4. Rostliny v květináčích rostou dalších zhruba **20–30 dní** (ohraničené normální rozložení).

### Kontrola hniloby, balení a expedice

1. Těsně před začátkem balení (na konci růstu) se u každé rostliny vyhodnotí **možnost uhnití** (dle druhu, např. `0,5 %`). Uhnilé kusy se nebalí do expedice.
2. Na **balicí stanici** pracovník zabalí **`M_druh`** zdravých rostlin **stejného druhu** do jedné přepravky.
3. Naplněná přepravka odchází do **`SHIP`**.
4. Vyprázdněný květináč se vrací **zpět na sklad**.

### Obsluha ovládacího panelu

* Pracovníci obsluhují ovládací panel **každou 8hodinovou směnu alespoň 2× po dobu 15 minut**.

## 4. Priority pracovníků

Pokud pracovník dokončí aktuální práci, volí další činnost podle tohoto pořadí:

1. **Ovládací panel (nejvyšší priorita):** pokud právě potřebuje obsluhu, pracovník dokončí rozdělaný úkon a jde obsloužit panel.
2. **Balicí stanice (druhá priorita):** pokud je volná a je co balit.
3. **Pracovní stanice (nejnižší priorita):** sázení do plátů a přesazování do květináčů.

## 5. Experimentální scénáře

V simulační studii se bude experimentovat s těmito parametry:

1. **Počet stanic** (pracovní a balicí stanice).
2. **Počet pracovníků** (`0–n`).
3. **Priority pracovníků** (změna prioritních pravidel).
4. **Počet sadbovacích plátů (`S`) a květináčů (`K`)** (včetně vazby na kapacity `ZS`, `KS` a doplňování přepravek `PS`).
5. **Počet různých druhů rostlin**.
6. **Poměr sazení různých druhů rostlin** a jeho vliv na celkovou produkci.
7. **Délka směny a délka simulace**.

# Flowcharts

![Plant UML diagram](./flow.png) [Source](./flow.puml)


| # | Parametr (česky / anglicky) | Hodnota / Rozložení | Minuty | Hodiny | Dny | Poznámky |
|---|---|---|---|---|---|---|
| 1 | Doba růstu v sadbovacím plátu / Growth time in seedling tray | ~10–15 dní, ohraničené normální rozložení | 14 400–21 600 min | 240–360 h | 10–15 dní | Pro každý druh; krajní hodnoty rozsahu |
| 2 | Doba růstu v květináči / Growth time in pot | ~20–30 dní, ohraničené normální rozložení | 28 800–43 200 min | 480–720 h | 20–30 dní | Pro každý druh; krajní hodnoty rozsahu |
| 3 | Šance na uhnití / Rot probability | např. 0,5 % (závisí na druhu) | — | — | — | Kontrola na konci růstu, těsně před balením |
| 4 | Velikost balení / Pack size `M_druh` | např. `M_salat`, `M_bazalka`, `M_zeli` (počet dle druhu) | — | — | — | Počet rostlin stejného druhu v jedné přepravce |
| 5 | Podíl v osevním plánu / Seeding plan share | Poměr pro každý druh (součet = 1 přes všechny druhy) | — | — | — | Určuje složení sazení |
| 6 | Počet pracovníků / Number of workers | 0–n (sdílená pracovní síla) | — | — | — | Obsluhuje pracovní stanice, balicí stanice a ovládací panel |
| 7 | Počet semen v plátu / Seeds per tray `C` | např. 40 semen | — | — | — | Jeden plát pojme `C` semen |
| 8 | Počet sazenic v květináči / Seedlings per pot `D` | např. 10 sazenic | — | — | — | Jeden květináč pojme `D` sazenic |
| 9 | Počet sadbovacích plátů / Number of trays `S` | Omezený (parametr) | — | — | — | Uloženy na skladě; vrací se po přesazení |
| 10 | Počet květináčů / Number of pots `K` | Omezený (parametr) | — | — | — | Uloženy na skladě; vrací se po zabalení |
| 11 | Počáteční zásoba přepravek / Initial crate stock `P` | `P` přepravek | — | — | — | Na skladě na začátku |
| 12 | Doplňování přepravek / Crate replenishment `PS` | `PS` přepravek, 1× za den | — | — | 1×/den | Periodické doplňování |
| 13 | Kapacita zóny pro sazenice / Seedling zone capacity `ZS` | Max `ZS` plátů | — | — | — | |
| 14 | Kapacita zóny pro rostliny / Plant zone capacity `KS` | Max `KS` rostlin v květináčích | — | — | — | |
| 15 | Doba sázení / Planting duration | `Uniform((C/3) − 3, (C/3) + 3)` | `(C/3) − 3` až `(C/3) + 3` min | `((C/3) − 3)/60` až `((C/3) + 3)/60` h | `((C/3) − 3)/1440` až `((C/3) + 3)/1440` dní | Při `C = 40`: 10,33–16,33 min (0,172–0,272 h; 0,0072–0,0113 dní) |
| 16 | Doba přesazování / Transplanting duration | `Uniform((D/2) − 2, (D/2) + 2)` | `(D/2) − 2` až `(D/2) + 2` min | `((D/2) − 2)/60` až `((D/2) + 2)/60` h | `((D/2) − 2)/1440` až `((D/2) + 2)/1440` dní | Při `D = 10`: 3–7 min (0,05–0,117 h; 0,0021–0,0049 dní) |
| 17 | Frekvence obsluhy ovládacího panelu / Control panel service frequency | Alespoň 2× za 8hodinovou směnu | 2× za 480 min | 2× za 8 h | 2× za 1/3 dne | Každá obsluha trvá 15 min |
| 18 | Doba obsluhy panelu / Control panel service duration | 15 min na jednu obsluhu | 15 min | 0,25 h | 0,0104 dne | |
| 19 | Délka směny / Shift length | 8 hodin (referenční) | 480 min | 8 h | 1/3 dne | Experimentální parametr |
| 20 | Délka simulace / Simulation length | Experimentální parametr | — | — | — | Parametr scénáře |
| 21 | Počet stanic / Number of stations | Experimentální parametr (pracovní + balicí stanice) | — | — | — | Parametr scénáře |
| 22 | Počet druhů rostlin / Number of plant species | Experimentální parametr (např. 3: salát, bazalka, čínské zelí) | — | — | — | Parametr scénáře |
| 23 | Prioritní pořadí pracovníků / Worker priority order | 1. Ovládací panel, 2. Balicí stanice, 3. Pracovní stanice | — | — | — | Dokončit aktuální úkol před přepnutím |
| 24 | Frekvence doplňování přepravek / Crate replenishment frequency | 1× za den | 1 440 min | 24 h | 1 den | Periodické |
| 25 | Semínka / Seeds | Neomezená zásoba | — | — | — | Zjednodušení modelu |

## Rychlý přehled pro výchozí příkladové hodnoty (`C = 40`, `D = 10`)

| Veličina | Minuty | Hodiny | Dny |
|---|---|---|---|
| Doba sázení (min) | 10,33 | 0,172 | 0,0072 |
| Doba sázení (max) | 16,33 | 0,272 | 0,0113 |
| Doba přesazování (min) | 3 | 0,05 | 0,0021 |
| Doba přesazování (max) | 7 | 0,117 | 0,0049 |
| Obsluha ovládacího panelu | 15 | 0,25 | 0,0104 |
| Délka směny | 480 | 8 | 0,333 |
| Růst sazenic (min) | 14 400 | 240 | 10 |
| Růst sazenic (max) | 21 600 | 360 | 15 |
| Růst v květináči (min) | 28 800 | 480 | 20 |
| Růst v květináči (max) | 43 200 | 720 | 30 |
| Interval doplňování přepravek | 1 440 | 24 | 1 |

*Poznámka: Převody času používají 1 den = 24 h = 1 440 min. Doby růstu a trvání označené jako „rozsah" jsou krajní hodnoty ohraničeného normálního / uniformního rozložení; skutečné hodnoty jsou generovány stochasticky v rámci těchto mezí.*
