<script type="text/javascript" id="MathJax-script" async 
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"> 
</script> 


# Tepelné a jaderné elektrárny

Tepelné i jaderné elektrárny pracují na stejném principu: **teplem se vyrábí pára, pára roztáčí turbínu a turbína pohání alternátor**. Liší se jen zdrojem tepla – v tepelné elektrárně je to **spalování paliva**, v jaderné **štěpná reakce**.

Přeměna energie:

$$
\large \text{chemická (jaderná) energie} \rightarrow \text{teplo} \rightarrow \text{energie páry} \rightarrow \text{mechanická energie turbíny} \rightarrow \text{elektrická energie}
$$

## Tepelná (uhelná) elektrárna

<img width="1000" alt="Technologické schéma uhelné elektrárny" src="../files/elektrarna_tepelna.svg" />

**Technologické schéma:**

1. **Uhlí** se ze zásobníku dopravuje do **mlýnů**, kde se rozemele na jemný prášek.
2. Uhelný prášek se se vzduchem fouká do **spalovací komory kotle** a hoří.
3. Stěny kotle tvoří **trubky** (výparník), ve kterých se ohřívá a odpařuje voda. Pára se v **přehříváku** ohřeje na asi 540 °C při tlaku kolem 17 MPa.
4. **Přehřátá pára** proudí do **parní turbíny**, roztáčí ji a předává jí svou energii. Turbína pohání **alternátor** (turboalternátor, 3000 min⁻¹).
5. **Blokový transformátor** zvýší napětí alternátoru na napětí přenosové soustavy.
6. Pára za turbínou zkondenzuje v **kondenzátoru** zpět na vodu a **napájecí čerpadlo** ji vrací do kotle. Okruh voda–pára je uzavřený.
7. Kondenzátor se chladí **chladicí vodou**, která odevzdá teplo v **chladicí věži** (nebo do řeky).
8. **Spaliny** se před vypuštěním komínem čistí v **odlučovači popílku** a **odsiřovací jednotce**.

### Účinnost

Účinnost uhelných elektráren je jen asi **35 až 40 %** (nové bloky s nadkritickými parametry páry až kolem 43 %). Většina tepla odchází v kondenzátoru do chladicí vody a do ovzduší. Důvodem je fyzikální omezení přeměny tepla na práci: čím vyšší je teplota páry a čím nižší teplota v kondenzátoru, tím vyšší je účinnost.

Účinnost se zvyšuje:

- **vyššími parametry páry** (teplota a tlak),
- **přihříváním** páry mezi díly turbíny,
- **kombinovanou výrobou elektřiny a tepla** (**teplárny**, kogenerace) – teplo z kondenzace páry se využije pro dálkové vytápění. Celková účinnost využití paliva dosahuje 70 až 85 %.

### Kotle

| Druh kotle | Princip | Použití |
|---|---|---|
| **roštový** | kusové palivo hoří na pohyblivém roštu | malé kotle, teplárny, spalování biomasy a odpadu |
| **práškový** | jemně semleté uhlí se vfukuje do spalovací komory a hoří v letu | velké elektrárny |
| **fluidní** | palivo s pískem a vápencem se vznáší v proudu vzduchu („vře“), hoří při nižší teplotě asi 850 °C | teplárny; vápenec váže síru přímo v kotli, vzniká méně oxidů dusíku, lze spalovat horší paliva |

### Paroplynové elektrárny

Paroplynová elektrárna spojuje dva cykly:

1. **Plynová turbína** spaluje zemní plyn a pohání první alternátor.
2. Horké spaliny z plynové turbíny (asi 600 °C) vyrábějí v **kotli na odpadní teplo** páru pro **parní turbínu**, která pohání další alternátor.

Účinnost dosahuje **55 až 60 %**. Elektrárna rychle najíždí (desítky minut) a dobře reguluje výkon, proto pracuje v **pološpičkovém a špičkovém pásmu**. Samotné **plynové turbíny** (bez parního cyklu) mají menší účinnost, ale najedou nejrychleji a slouží jako **špičkové a záložní zdroje**.

## Ekologie spalování a čištění spalin

Při spalování uhlí vznikají škodliviny:

- **popílek** (prach) – nespalitelné látky v uhlí,
- **oxid siřičitý SO₂** – ze síry obsažené v uhlí (hnědé uhlí jí má hodně), způsobuje kyselé deště,
- **oxidy dusíku NOₓ** – vznikají při vysokých teplotách z dusíku ve vzduchu,
- **oxid uhličitý CO₂** – skleníkový plyn, při spalování uhlí ho vzniká nejvíce ze všech paliv.

### Odlučování popílku

- **Cyklony (mechanické odlučovače)** – spaliny se roztočí, těžší částice odstředivou silou narážejí na stěny a padají dolů. Zachytí hlavně hrubé částice.
- **Elektrostatické odlučovače** – zachytí přes **99 %** popílku.

<img width="720" alt="Elektrostatický odlučovač popílku" src="../files/odlucovac.svg" />

Princip elektrostatického odlučovače: mezi uzemněnými deskami (**usazovací elektrody**) visí dráty (**nabíjecí elektrody**) připojené na vysoké záporné stejnosměrné napětí, desítky kilovoltů. Kolem drátů vzniká koróna, ionty nabijí částice popílku a ty jsou přitahovány k deskám, kde se usazují. Desky se pravidelně **oklepávají** a popílek padá do výsypek. Popílek se dál využívá ve stavebnictví (beton, cihly) nebo se ukládá.

Elektrostatický odlučovač je zajímavým spotřebičem pro elektrotechnika: potřebuje **vysokonapěťový zdroj** s transformátorem a usměrňovačem.

### Odsíření

Nejpoužívanější je **mokrá vápencová vypírka**: do spalin se v absorbéru rozstřikuje **vápencová suspenze** (rozemletý vápenec ve vodě), která váže oxid siřičitý. Vzniká **sádrovec** (CaSO₄ · 2H₂O), který se prodává pro výrobu sádrokartonových desek. Zachytí se přes 95 % SO₂.

Zjednodušeně: $$CaCO_3 + SO_2 \rightarrow CaSO_3 + CO_2$$, oxidací vzduchem pak vzniká síran vápenatý (sádrovec).

### Snižování oxidů dusíku (denitrifikace)

- **primární opatření** – úprava spalování (nízkoemisní hořáky, postupný přívod vzduchu, nižší teplota plamene),
- **sekundární opatření** – vstřikování **čpavku nebo močoviny** do spalin, které rozkládají NOₓ na dusík a vodu (metody SNCR a SCR s katalyzátorem).

### CO₂

Oxid uhličitý z uhlí zachytit levně nelze. Za vypuštěné CO₂ musí provozovatel platit **emisní povolenky** (systém EU ETS). Proto výroba z uhlí zdražuje a uhelné elektrárny se postupně zavírají. Podle evropského hodnocení přiměřenosti zdrojů ERAA 2025 má výkon uhelných elektráren v ČR klesnout ze zhruba 7 GW na necelý 1 GW v roce 2030.

## Jaderná elektrárna

### Štěpná reakce

Palivem jaderných elektráren je **uran** obohacený izotopem **U-235** na 3 až 5 %. Když jádro U-235 pohltí **pomalý neutron**, rozštěpí se na dvě lehčí jádra a uvolní **velké množství energie** (hlavně jako teplo) a **2 až 3 nové neutrony**. Ty mohou štěpit další jádra – vzniká **řetězová reakce**.

V reaktoru musí být řetězová reakce **řízená**: v průměru právě jeden neutron z každého štěpení vyvolá další štěpení. K tomu slouží:

- **moderátor** – zpomaluje neutrony, aby je jádra U-235 snáze pohltila (v našich reaktorech **voda**),
- **regulační tyče** – pohlcují neutrony (bor, kadmium); zasunutím se reakce zpomalí, úplným zasunutím zastaví (rychlé odstavení),
- **kyselina boritá** rozpuštěná v chladivu – pomalá regulace výkonu.

### Technologické schéma (reaktor VVER)

V obou našich elektrárnách jsou **tlakovodní reaktory VVER** (voda je chladivo i moderátor).

<img width="1000" alt="Technologické schéma jaderné elektrárny s reaktorem VVER" src="../files/elektrarna_jaderna.svg" />

1. **Primární okruh** – voda pod tlakem asi 15,7 MPa protéká **aktivní zónou reaktoru**, ohřeje se asi na 320 °C, ale díky vysokému tlaku se **nevaří**. Odvádí teplo do **parogenerátoru**. Voda primárního okruhu je **radioaktivní**, proto okruh celý leží v **ochranné obálce (kontejnmentu)**.
2. **Sekundární okruh** – v parogenerátoru předá voda primárního okruhu teplo přes stěny trubek vodě sekundárního okruhu, která se **odpaří**. Pára roztáčí **turbínu s alternátorem**, v kondenzátoru zkondenzuje a čerpadla ji vracejí do parogenerátoru. Voda sekundárního okruhu **není radioaktivní**.
3. **Terciární okruh** – chladicí voda odvádí teplo z kondenzátoru do **chladicích věží**.

Oddělení okruhů zajišťuje, že radioaktivní látky se nedostanou do turbíny ani do okolí. Účinnost jaderné elektrárny je asi **33 až 37 %** (pára má nižší teplotu než v uhelné elektrárně).

### Naše jaderné elektrárny

| Elektrárna | Reaktory | Elektrický výkon | Uvedení do provozu |
|---|---|---|---|
| **Dukovany** (Třebíčsko) | 4 × VVER-440 | 4 × 512 MW = 2048 MW | 1985 až 1987 |
| **Temelín** (Českobudějovicko) | 2 × VVER-1000 | celkem 2172 MW | 2000 a 2002 |

Výkon obou elektráren se modernizací postupně zvyšoval, dnes mají všech šest bloků celkem **4220 MW**. Jaderné elektrárny vyrobily v roce 2025 rekordních 32 TWh elektřiny a kryly **přes 40 % výroby** v ČR.

**Nové bloky:** v Dukovanech mají vzniknout **dva nové bloky** s výkonem přibližně 1060 MW. Stavět je bude jihokorejská firma **KHNP** (smlouva podepsána v červnu 2025), stavba má začít kolem roku 2029 a první blok by mohl být v provozu kolem roku 2036. Zvažují se i další bloky v Temelíně a **malé modulární reaktory (SMR)**.

### Bezpečnost a palivo

- **Ochrana do hloubky** – několik nezávislých bariér proti úniku radioaktivity: palivová tableta, pokrytí palivového proutku, tlaková nádoba reaktoru a primární okruh, kontejnment.
- **Záporná zpětná vazba** – při zvýšení teploty se reakce v reaktoru VVER sama zpomaluje.
- **Vyhořelé palivo** se po vyjmutí z reaktoru několik let chladí v **bazénu skladování** a pak se ukládá do **skladů vyhořelého paliva** v kontejnerech přímo v areálu elektráren. Pro trvalé uložení se připravuje **hlubinné úložiště**.
- Jaderné elektrárny během provozu **neprodukují CO₂ ani spaliny**. Nevýhodami jsou radioaktivní odpad, vysoká cena a dlouhá doba výstavby.

## Otázky k opakování

**Popiš technologické schéma uhelné elektrárny.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Uhlí se semele v mlýnech a spaluje v kotli. V trubkách kotle se voda odpaří a v přehříváku se pára přehřeje. Pára roztáčí turbínu, která pohání alternátor; blokový transformátor zvýší napětí pro přenosovou soustavu. Pára za turbínou zkondenzuje v kondenzátoru a napájecí čerpadlo ji vrací do kotle. Kondenzátor se chladí vodou z chladicí věže. Spaliny se čistí v odlučovači popílku a odsiřovací jednotce.</p>
</details>

---

**Proč má uhelná elektrárna účinnost jen 35 až 40 %? Jak ji lze zvýšit?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Většina tepla odchází při kondenzaci páry do chladicí vody a do ovzduší; přeměna tepla na práci je fyzikálně omezená. Účinnost zvyšují vyšší parametry páry, přihřívání páry a hlavně kombinovaná výroba elektřiny a tepla (teplárny).</p>
</details>

---

**Jaký je rozdíl mezi práškovým a fluidním kotlem?**

<details>
<summary>Zobrazit odpověď</summary>
<p>V práškovém kotli hoří jemně semleté uhlí v letu ve spalovací komoře (velké elektrárny). Ve fluidním kotli se palivo s pískem a vápencem vznáší v proudu vzduchu a hoří při nižší teplotě; vápenec váže síru přímo v kotli a vzniká méně NOₓ.</p>
</details>

---

**Jak pracuje paroplynová elektrárna a proč má vyšší účinnost?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Plynová turbína spaluje zemní plyn a pohání alternátor. Horké spaliny z ní vyrábějí v kotli na odpadní teplo páru pro parní turbínu s dalším alternátorem. Teplo spalin se tak využije dvakrát a účinnost dosahuje 55 až 60 %.</p>
</details>

---

**Jaké škodliviny vznikají při spalování uhlí a jak se zachycují?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Popílek – cyklony a elektrostatické odlučovače; SO₂ – odsíření mokrou vápencovou vypírkou (vzniká sádrovec); NOₓ – úpravou spalování a vstřikováním čpavku nebo močoviny; CO₂ se nezachycuje, platí se za něj emisní povolenky.</p>
</details>

---

**Vysvětli princip elektrostatického odlučovače.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Mezi uzemněnými deskami visí dráty se záporným vysokým napětím (desítky kV). Koróna kolem drátů nabije částice popílku a elektrické pole je přitáhne k deskám, kde se usadí. Oklepáváním desek popílek padá do výsypek. Zachytí přes 99 % popílku.</p>
</details>

---

**Co je řízená řetězová reakce a čím se řídí?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Štěpná reakce, při které v průměru právě jeden neutron z každého štěpení vyvolá další štěpení, takže výkon je stálý. Řídí se regulačními tyčemi pohlcujícími neutrony, koncentrací kyseliny borité v chladivu; moderátor (voda) zpomaluje neutrony.</p>
</details>

---

**Popiš tři okruhy jaderné elektrárny s reaktorem VVER. Proč jsou okruhy oddělené?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Primární: voda pod vysokým tlakem odvádí teplo z reaktoru do parogenerátoru (radioaktivní, uvnitř kontejnmentu). Sekundární: v parogenerátoru vzniká pára, která pohání turbínu s alternátorem a v kondenzátoru kondenzuje. Terciární: chladicí voda odvádí teplo z kondenzátoru do chladicích věží. Oddělení brání tomu, aby se radioaktivní látky dostaly do turbíny a okolí.</p>
</details>

---

**Uveď naše jaderné elektrárny, typ reaktorů a jejich výkon.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Dukovany: 4 bloky VVER-440, celkem 2048 MW. Temelín: 2 bloky VVER-1000, celkem 2172 MW. V Dukovanech se připravuje stavba dvou nových bloků (KHNP).</p>
</details>

### [Zpět na obsah](../README.md)
