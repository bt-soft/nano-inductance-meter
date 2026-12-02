# nano-inductance-meter

Induktivitásmérő **lecsengésméréssel**: Arduino Nano, MCP6004 jelerősítő, LM393 komparátor és Nokia 5110 LCD.


![A kütyü próbapanelon](/breadboard.jpg)


## A mérés elve

Az ismeretlen tekercs (Lx) egy ismert (pl.: arra alkalmas multiméterrel kimért) kondenzátorral (C) párhuzamos rezgőkört alkot. Ha a kört egy rövid impulzussal
„megrúgjuk”, csillapodó szinuszos rezgés (lecsengés) indul, melynek frekvenciája:

```
f = 1 / (2·π·√(L·C))      →      L = T² / (4·π²·C)
```

ahol `T = 1/f` a rezgés periódusideje. A C értéke ismert (kalibrálással pontosítva), így elég a periódusidőt megmérni.

## Hardver

A mérvadó kapcsolási rajz a [KiCad-forrás](./kicad/nano-inductance-meter.kicad_sch).
A régi [PNG](./schematics.png), [PDF](./shematics.pdf) és a fenti próbapanel-fotó nem feltétlenül
a jelenlegi kapcsolást mutatja.

### A mérőáramkör

- **Lx1 és Cref1:** a mérendő tekercs a 470 nF névleges értékű Cref1-gyel párhuzamosan
  kapcsolódik. A jelenlegi kondenzátor multiméterrel mért értéke kb. 465 nF; ezt használja
  a program `C_NOM` alapértékként.
- **R1 (390 Ω):** a D9 gerjesztőimpulzusát vezeti a rezgőkör jeloldalára.
- **R2 és R3 (100 kΩ), C1 (100 µF), U1C:** az 5 V-os tápból kb. 2,5 V-os referenciafeszültséget
  állítanak elő. Az osztót C1 szűri, az U1C követőként puffereli; Lx1 és Cref1 másik vége
  erre a pufferelt referenciára csatlakozik, **nem a GND-re**.
- **U1B és U1D (MCP6004):** két neminvertáló erősítőfokozat a lecsengő jel számára.
  Az U1B visszacsatolásában R4 (10 kΩ), R5 (22 kΩ) és C2 (100 nF) található;
  az U1D visszacsatolását R6 (10 kΩ) és R7 (22 kΩ) adja.
- **U2A (LM393):** az erősített jelet a referenciafeszültséggel hasonlítja össze.
  R8 (10 kΩ) kapcsolja az erősítő kimenetét a komparátor bemenetére, R15 (1 MΩ)
  pozitív visszacsatolást ad, R16 (4,7 kΩ) pedig felhúzza a nyitott kollektoros kimenetet
  +5 V-ra. A kimenet a Nano D8 bemenetére megy.
- **SW1:** kalibrálógomb a D2 és a GND között.

**Tápellátás:** a KiCad-rajzon jelenleg az U1 és U2 táplábai nem szerepelnek bekötött
egységként. A megépítésnél külön gondoskodni kell a tápjukról: az MCP6004 4. lába +5 V,
11. lába GND; az LM393 8. lába +5 V, 4. lába GND. Az IC-k közelében tápfeszültség-hidegítés
is szükséges. A megépített készülék bekötését a rajz alapján ellenőrizd.

### Nano és kijelző

| Láb | Funkció |
|-----|---------|
| D9 (PB1) | gerjesztőimpulzus R1-en át; mérés közben nagy impedanciás bemenet |
| D8 (ICP1) | U2A komparátor kimenete → Timer1 input capture |
| D2 | kalibráló gomb (belső felhúzással, a gomb GND-re húz) |
| D3, D4, D5, D6, D7 | Nokia 5110: SCLK, DIN, D/C, CS, RST |

J1 a kijelző csatlakozója. JP1 a kijelző tápját 3,3 V és 5 V között választja;
csak a kijelző modulja által támogatott feszültséget használd. A jelek R9–R13
(10 kΩ) ellenállásokon át érkeznek, amelyeket JP2–JP6 külön-külön áthidalhat.
Ezek a soros ellenállások **nem feszültségosztók**: 3,3 V-os logikát igénylő kijelzőnél
ellenőrizd az 5 V-os Nano-jelek megengedhetőségét, és szükség esetén használj szintillesztést.
R14 (390 Ω) a háttérvilágítás körében van.

Az Lx1 mérőpontokra csak önálló, feszültségmentes tekercset csatlakoztass; a készülék
nem külön üzemmódban méri ismeretlen, külső áramkörben lévő LC-kör rezonanciáját.

## A működés pontosan

### 1. Egy mérési ciklus (`measurePeriodTicks`)

1. **Töltés:** D9 magas szintre kerül, és 300 µs-ig (`PULSE_US`) kimenetként tölti az Lx-et a 390 Ω-os ellenálláson át.
2. **Elengedés:** D9 Hi-Z állapotba kapcsol, ekkor az Lx ∥ C kör szabadon lecseng.
3. **Élek rögzítése:** a Timer1 16 MHz-es órajellel (1 tick = 62,5 ns) fut, zajszűrővel (ICNC1), felfutó élre
   triggerelve. A komparátor kimenetének minden felfutó élénél megszakítás (`TIMER1_CAPT_vect`) fut le, ami:
   - az első él után elmenti az egymást követő élek közti időközt (tickben),
   - összegzi az időközöket (`sumTicks`), és követi a legkisebbet (`minD`) és a legnagyobbat (`maxD`).
4. **Gyűjtés vége:** legfeljebb 12 élt (`MAX_EDGES`) gyűjt, vagy 10 ms (`TIMEOUT_US`) után leáll.
5. **Várakozás:** 2 ms szünet, hogy a maradék lecsengés elhaljon a következő mérési ciklus előtt.
6. **Érvényesség:** a mérési ciklus érvényes, ha
   - legalább 4 él volt (`MIN_EDGES`), és
   - `maxD / minD ≤ 5/4` (`MAX_JITTER_NUM/DEN`). Ez kiszűri az erősen eltérő
     időközöket, de önmagában nem bizonyítja, hogy nem maradt ki él.

   Érvényes mérési ciklusnál az eredmény: `sumTicks / (élek száma − 1)`, azaz az átlagos periódusidő tickben.
   Érvénytelennél 0.

### 2. Egy mérés (`measurePeriod`)

- 5 mérési ciklust végez (`MEASUREMENT_CYCLES`), és az érvényesek átlagát veszi.
- Legalább 3 érvényes mérési ciklus kell (`MIN_VALID_CYCLES`), különben a mérés sikertelen (0).
- Az átlagot elosztja 16 MHz-cel, így másodpercben kapja a periódusidőt (`T`).

### 3. Simítás (`smoothPeriod`)

A mérések ingadozásának csökkentésére a periódusidőre exponenciális mozgóátlag van:

```
avgT += 0.04 · (T − avgT)          (AVG_ALPHA)
```

- Ha a mérés sikertelen (`T = 0`), az átlag nullázódik.
- Ha az új érték több mint 5%-kal tér el az átlagtól (`AVG_RESET_RATIO`), például másik tekercset csatlakoztattak,
  az átlag azonnal az új értékre ugrik.
- Kisebb `AVG_ALPHA` = simább, de lassabban követő kijelzés.

### 4. Kijelzés (`drawScreen`)

- Az induktivitást `L = T² / (4·π²·Cx)` adja, ahol `Cx` az effektív kapacitás (lásd Kalibráció).
- 1 mH-tól mH-ban (1 vagy 2 tizedesjeggyel), alatta µH-ban (`uH` felirat, 0–2 tizedesjeggyel) jelenik meg.
- Alatta a frekvencia (`f = 1/T`): 1 kHz-től kHz-ben, alatta Hz-ben.
- Ha nincs érvényes mérés: `---` és `Nincs lecsengo jel`, valamint hibakeresési adatok
  (`el:` az élek száma, `T:` a legkisebb–legnagyobb időköz tickben). Ezek az
  **utolsó mérési ciklus** adatai, nem az öt ciklus összesített hibája. Két él alatt
  még nincs időköz: a kezdeti értékek 65535 és 0. A hosszú szöveg a 84×48-as
  kijelzőn sort törhet vagy levágódhat.
- A mérés minden ciklusban fut, de az LCD-t a villogás elkerülésére csak `DISPLAY_INTERVAL_MS` (800 ms)
  időközönként rajzolja újra.

## Mérési tartomány

A számok a névleges `C = 465 nF` (multiméterrel kimért) párhuzamos kondenzátorra vonatkoznak. 
Az alábbi számok elméleti értékek és becslések, nem igazolt mérési tartományok: a valós
határokat a tekercs vesztesége, a jelerősítő, a komparátor, a firmware és a huzalozás is
befolyásolja. A megépített készülék a 47 µH-os tekercset méri, az 1 µH-os tekercsnél
jelenleg nem ad érvényes mérést. Az 1 µH–10 mH tartomány és az 5%-os pontosság
nem tekinthető igazoltnak.

### Az alsó határ (kis L, nagy frekvencia)

- **Megszakítás-késleltetés:** minden rögzített felfutó él megszakítást indít. Rövid
  periódusidőnél élek maradhatnak ki; az időközök ellenőrzése ezt nem minden esetben
  ismeri fel. A tényleges határt a fordított programmal és méréssel kell meghatározni.
- **Jelfeldolgozás:** az MCP6004 erősítőfokozatainak sávszélessége és az LM393 válaszideje,
  valamint a lecsengő jel amplitúdója és a komparátor hiszterézise is korlátozza az
  érzékelhető élek számát. Az 1 µH-os tekercsnél megfigyelt hiba pontos oka még nem tisztázott.
- **Időfelbontás:** 1 tick = 62,5 ns. 230 kHz-en a periódus kb. 69 tick, tehát egy tick
  kb. 1,5%-nyi periódusidőnek felel meg (az ebből számolt L-ben kb. 3%). Az időközök
  átlagolása csökkentheti a kvantálás hatását, de a pontosságot ez önmagában nem garantálja.
- **Parazita induktivitás és kapacitás:** néhány µH alatt a bekötés, a próbapanel és a vezetékek saját induktivitása
  már összemérhető a mérendővel.

### A felső határ (nagy L, kis frekvencia)

- **Időtúllépés:** a gyűjtés 10 ms-ig tart (`TIMEOUT_US`), és legalább 4 él kell
  (`MIN_EDGES`). Ezek között három teljes periódus van; hogy beleférnek-e, az első
  érzékelt él időpontjától és a lecsengés hosszától is függ. A 2,5 ms-os periódus
  (kb. 400 Hz, `C = 465 nF` mellett kb. 0,34 H) csak közelítő példa, nem éles határ.
- **Timer1 túlcsordulás:** a 16 bites számláló 16 MHz-en 4,096 ms alatt fordul körbe, az
  időközt `uint16_t`-ben számoljuk. Ennél hosszabb periódus esetén a számított időköz
  körbefordul és hibás lesz; az időtúllépés és a négyél-követelmény a lassú rezgést is korlátozza.
- **Gyenge gerjesztés:** a töltőimpulzus 300 µs hosszú, 390 Ω-on át. Nagy L-nél az áram lassan nő
  (közelítő időállandó `L/R`), ezért kevés energia kerülhet a körbe, és a jel
  a komparátor küszöbe alá kerülhet. A határ a megépített áramkörön ellenőrizendő.
- **Csillapítás:** a tekercs soros ellenállása és a veszteségei miatt a rezgés néhány periódus alatt elhalhat.
  Rossz Q-jú (például vasmagos, nagy ohmos) tekercsnél a 4 élt sem sikerül összegyűjteni.

### Induktivitás és mérési frekvencia (C = 465 nF)

| L | f | T | Megjegyzés |
|---|---|---|------------|
| 1 µH | 233 kHz | 4,3 µs | a megépített készüléken jelenleg nem ad érvényes mérést |
| 2,2 µH | 157 kHz | 6,4 µs | működése ellenőrzendő |
| 4,7 µH | 108 kHz | 9,3 µs | |
| 10 µH | 74 kHz | 13,6 µs | |
| 47 µH | 34 kHz | 29,4 µs | a kalibráló tekercs (`L_CAL`) |
| 100 µH | 23 kHz | 42,9 µs | |
| 470 µH | 10,8 kHz | 93 µs | |
| 1 mH | 7,4 kHz | 135 µs | |
| 4,7 mH | 3,4 kHz | 294 µs | |
| 10 mH | 2,3 kHz | 429 µs | |
| 47 mH | 1,08 kHz | 929 µs | |
| 100 mH | 738 Hz | 1,36 ms | a gerjesztés korlátozhat |
| 470 mH | 340 Hz | 2,9 ms | az időtúllépés miatt határeset |
| 1 H | 233 Hz | 4,3 ms | a periódusidő meghaladja a Timer1 körbefordulási idejét |

A frekvencia kiszámítása másik kondenzátorral: `f = 1 / (2·π·√(L·C))`. A mérési tartomány a frekvenciahatárok
(a ténylegesen működő frekvenciahatárokon belül) eltolható: kisebb C-nél a rezgés gyorsabb, így a nagy L-ek jobban mérhetők, a kis L-ek
viszont kikerülnek a tartományból. Nagyobb C-nél ennek az ellenkezője igaz. Ezért van egy másik lehetséges
`C_NOM = 82 nF` érték kikommentelve a kódban: ezzel a tartomány a nagyobb induktivitások felé tolódik.

## Kalibráció

A párhuzamos kondenzátor tényleges értéke (tűrés, parazita kapacitások, komparátor bemenet) eltér a névlegestől, ezért a
mérés pontossága az effektív `Cx` kalibrálásával javítható. Ehhez egy **ismert induktivitású** tekercs kell
(`L_CAL`, alapértelmezetten **47 µH**, ilyet sikerült vennem, elhiszem hogy ekkora az értéke...).

### Lépések

1. Csatlakoztasd az ismert (`L_CAL` értékű) tekercset a mérőpontokra.
2. Nyomd meg a kalibráló gombot (D2). A kijelzőn megjelenik: `Kalibralas / Kapcsold az / 47.0 uH-t`.
3. A kijelzés után 3 másodpercet vár, hogy elengedhesd a gombot és a tekercs a helyén legyen. 
   **A gombot csak röviden nyomd:** ha a mérési ciklus végén még lenyomva van, a kalibráció újraindul.
4. A készülék elvégzi a mérést (`measurePeriod`), majd kiszámolja az effektív kapacitást:

   ```
   Cx = T² / (4·π²·L_CAL)
   ```

5. Sikeres mérésnél kiírja `Kesz` és a `C=… nF` értéket, és **EEPROM-ba menti**. Sikertelen mérésnél (`Kal. hiba!`, `el:` az élek száma) a korábbi érték marad.
6. 2 másodperc után visszatér a normál mérésre.

### Tárolás az EEPROM-ban

| Cím | Méret | Tartalom |
|-----|-------|----------|
| 0 | 2 bájt | `EE_MAGIC` = `0xC1A6` (az adat érvényességét jelzi) |
| 2 | 4 bájt | `Cx` (float, farad) |

Indításkor (`loadCal`) az érték csak akkor kerül felhasználásra, ha a magic érték egyezik, és `Cx` a névleges `C_NOM` 0,5–2-szerese között van. Ha nincs érvényes kalibráció, a névleges `C_NOM` (465 nF) az alapértelmezett érték.

### Beállítandó konstansok

A [src/main.cpp](./src/main.cpp) elején:

| Konstans | Jelentés | Alapérték |
|----------|----------|-----------|
| `C_NOM` | a párhuzamos kondenzátor névleges értéke (F) | `465e-9` |
| `L_CAL` | a kalibráló tekercs induktivitása (H) | `47e-6` |

Másik kondenzátor vagy kalibráló tekercs használatakor ezeket állítsd át, majd töltsd fel újra a programot és
kalibrálj.

## Hangolható paraméterek

| Konstans | Hatás | Alapérték |
|----------|-------|-----------|
| `PULSE_US` | töltőimpulzus hossza (µs) | 300 |
| `MAX_EDGES` | ciklusonként gyűjtött élek száma | 12 |
| `MIN_EDGES` | érvényes mérési ciklushoz szükséges élek | 4 |
| `TIMEOUT_US` | ciklusonkénti maximális mérési idő (µs) | 10000 |
| `MEASUREMENT_CYCLES` | mérési ciklusok száma egy mérésben | 5 |
| `MIN_VALID_CYCLES` | érvényes méréshez szükséges ciklusok száma | 3 |
| `AVG_ALPHA` | mozgóátlag súlya (kisebb = simább) | 0,04 |
| `AVG_RESET_RATIO` | ekkora relatív ugrásnál újraindul az átlag | 0,05 |
| `DISPLAY_INTERVAL_MS` | LCD frissítési időköz (ms) | 800 |

## Build

PlatformIO (`nanoatmega328`, Arduino keretrendszer):

```
pio run
pio run -t upload
```

Függőségek: Adafruit PCD8544 Nokia 5110 LCD library, Adafruit GFX Library.
