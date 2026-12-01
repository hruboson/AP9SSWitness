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
