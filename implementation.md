## Princip převodu zadání do prvků WITNESS

Aby byl model přehledný a snadno experimentovatelný (sekce 5 zadání), rozdělte entity a nosiče takto:

* **Parts (entity v pohybu):**
* `Seminka` (nekonečný zdroj), `Plat_sazenice` (sadbovací plát se semínky/sazenice), `Plat_prazdny` (vracející se plát), `Kvetinac_rostliny` (květináč s rostlinami), `Kvetinac_prazdny` (vracející se květináč), `Prepravka_hotova` (naplněná přepravka do `SHIP`), `Uhnila_rostlina` / odpad (vyřazené kusy).


* **Buffers (sklady, zóny a zásobníky):**
* `Sklad_Semena` (velká/neomezená kapacita), `Sklad_Platy` (kapacita `S`), `Sklad_Kvetinace` (kapacita `K`), `Sklad_Prepravky` (počátek `P`, doplňování `PS` 1× denně), `Zona_Sazenice` (kapacita `ZS`), `Zona_Rostliny` (kapacita `KS`), `SHIP` (výstupní buffer/expedice).


* **Machines (procesní stanice a růstové zóny):**
* `Prac_Stanice` (1 nebo více stanic – sázení i přesazování), `Rust_Sazenice` (zpoždění růstu 10–15 dní), `Rust_Rostliny` (zpoždění růstu 20–30 dní), `Balici_Stanice` (1 nebo více stanic), `Ovladaci_Panel` (pravidelná obsluha 2× za 8h směnu po 15 min).


* **Labor (pracovníci):**
* `Pracovnici` (`0–n` operátorů) – sdílený zdroj řízený prioritami (`1. Panel`, `2. Balení`, `3. Pracovní stanice`).


* **Mc_bench / Vehicles (dopravníky a vozíky):**
* `Mc_bench` (dopravníkové pásy/linky) použijte pro pevné přesuny mezi navazujícími stanicemi a zónami (např. ze stanice do zóny růstu nebo ze skladu), `Vehicles` (vozíky/AGV) pro vratné obaly (`Plat_prazdny`, `Kvetinac_prazdny`) nebo rozvoz po farmě, případně přímé `Push/Pull` přesuny ve startup scénáři.



---

## Postup implementace krok za krokem

1. **Nastavte časové jednotky a globální parametry:**
Ve vlastnostech modelu nastavte jednotku času (např. **minuty** nebo **hodiny** – v zadání se objevují dny, 8hodinové směny i minuty; doporučuje se jednotná základna, např. **minuty**, kde 1 den = `1440` min a 8h směna = `480` min). Vytvořte **Variables** pro všechny experimentální parametry: `S`, `K`, `ZS`, `KS`, `P`, `PS`, `M_salat`, `M_bazalka`, `M_zeli`, podíly druhů a pravděpodobnosti hniloby.


2. **Vytvořte rozdělení (Distributions) pro růst a časy:**
Vytvořte ohraničená normální rozložení (v WITNESS lze použít ohraničené normální/odvozené rozložení tak, aby hodnoty nevypadly mimo zadaný rozsah) pro **růst sazenic (~10–15 dní)** a **růst rostlin (~20–30 dní)** zvlášť pro každý druh (salát, bazalka, čínské zelí). Pro časy obsluhy na `Prac_Stanice` použijte rovnoměrné rozložení (`Uniform((C/3)-3, (C/3)+3)` při sázení a `Uniform((D/2)-2, (D/2)+2)` při přesazování).


3. **Sestavte sklady (Buffers) a zóny farmy:**
Vytvořte `Buffers`: `Sklad_Semena`, `Sklad_Platy` (kapacita `S`), `Sklad_Kvetinace` (kapacita `K`), `Sklad_Prepravky` (počáteční stav `P`), `Zona_Sazenice` (kapacita `ZS`), `Zona_Rostliny` (kapacita `KS`) a `SHIP`. Pro denní doplňování `PS` přepravek nastavte periodickou událost/akci (1× za den) nebo řídicí logiku, která navýší zásobu v `Sklad_Prepravky` o `PS`.


4. **Implementujte sázení a růst sazenic:**
Na `Prac_Stanice` si pracovník (`Labor`) vezme prázdný plát ze `Sklad_Platy` a semínka ze `Sklad_Semena` (dle osevního plánu určíte druh rostliny, např. pomocí atributu entity `Druh`). Po dokončení času sázení přesuňte plát (přes `Mc_bench` nebo přímý přesun) do `Zona_Sazenice` (pokud má volnou kapacitu `ZS`) a dále do růstového procesu `Rust_Sazenice` na dobu 10–15 dní.


5. **Implementujte přesazování a růst rostlin:**
Po vyrostění sazenic si `Prac_Stanice` vyžádá obsluhu `Labor` a květináče ze `Sklad_Kvetinace` (po `D` sazenicích do květináče). Po uplynutí doby přesazování vraťte prázdný sadbovací plát do `Sklad_Platy` a naplněné květináče přesuňte (pomocí `Mc_bench` nebo `Vehicles`) do `Zona_Rostliny` (s ohledem na kapacitu `KS`) a do růstového procesu `Rust_Rostliny` na 20–30 dní.


6. **Přidejte kontrolu hniloby, balení a expedici:**
Na konci `Rust_Rostliny` vyhodnoťte u každé rostliny šanci na uhnití (např. `0,5 %` dle druhu). Zdravé kusy směřují na `Balici_Stanice`, kde pracovník (`Labor`) zkompletuje přepravku po `M_druh` kusech **stejného druhu** (využijte atribut `Druh` a až při dosažení `M_druh` kusů odešlete naplněnou přepravku ze `Sklad_Prepravky` do `SHIP`). Vyprázdněný květináč vraťte zpět do `Sklad_Kvetinace`.


7. **Nastavte ovládací panel a priority pracovníků:**
Pro `Ovladaci_Panel` naplánujte požadavek na obsluhu **alespoň 2× za každou 8hodinovou směnu po dobu 15 minut**. V pravidlech výběru práce pro `Labor` nastavte priority: **1. `Ovladaci_Panel**` (operátor dokončí rozdělaný úkon a přejde na panel), **2. `Balici_Stanice**` (pokud je co balit a stanice je volná), **3. `Prac_Stanice**`.


8. **Připravte model pro experimentální scénáře:**
Propojte počty stanic (`Prac_Stanice`, `Balici_Stanice`), počet `Labor` (`0–n`), délku směny a celkový čas simulace s proměnnými. Díky tomu budete moci v experimentech snadno měnit kapacity `S`, `K`, `ZS`, `KS`, doplňování `PS`, skladbu osevního plánu i priority pracovníků bez přepisování celé sítě.


---

## Praktické tipy pro začátečníky ve WITNESS

* **Atributy entit (`Attributes`) jsou klíčové:** Uložte si do atributu každé rostliny/plátu/květináče **druh** (`1 = salát`, `2 = bazalka`, `3 = čínské zelí`) a **počet kusů**. Bez toho by balicí stanice mohla omylem míchat různé druhy do jedné přepravky.
* **Kdy použít `Mc_bench` a kdy `Vehicles`:** `Mc_bench` se hodí pro fixní trasu mezi dvěma pevnými uzly (např. pás z `Prac_Stanice` do `Zona_Sazenice`). `Vehicles` využijte tam, kde dává smysl sdílený vozík vracející prázdné obaly (`Plat_prazdny`, `Kvetinac_prazdny`) nebo rozvážející dávky po zónách.
* **Ladění po malých krocích:** Nejdříve spusťte simulaci jen s jedním druhem rostlin (např. salátem), bez hniloby a s dostatečnými sklady. Jakmile správně proudí pláty, květináče i přepravky do `SHIP`, přidejte další druhy, hnilobu, denní doplňování `PS` a obsluhu ovládacího panelu.
