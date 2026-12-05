<script type="text/javascript" id="MathJax-script" async 
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"> 
</script> 


# Elektroenergetika a elektrizační soustava

**Elektroenergetika** je obor, který se zabývá **výrobou, přenosem, rozvodem a spotřebou elektrické energie**.

**Elektrizační soustava (ES)** je soubor všech zařízení, která elektrickou energii vyrábějí, přenášejí, rozvádějí a spotřebovávají: elektrárny, transformátory, vedení, rozvodny a spotřebiče. Všechna tato zařízení jsou navzájem propojena a pracují současně jako jeden celek.

## Části elektrizační soustavy

<img width="900" alt="Schéma elektrizační soustavy" src="../files/es_schema.svg" />

1. **Výroba** – elektrárny. Alternátory vyrábějí napětí 10 až 25 kV, které **blokový transformátor** zvýší na napětí přenosové soustavy.
2. **Přenos** – **přenosová soustava** (400 kV a 220 kV, část 110 kV) přenáší velké výkony na velké vzdálenosti od elektráren do míst spotřeby a propojuje ČR se sousedními státy.
3. **Distribuce (rozvod)** – **distribuční soustava** (110 kV, 22 kV, 35 kV, 0,4 kV) rozvádí energii k jednotlivým odběratelům. Napětí se postupně snižuje v **transformovnách**, **rozvodnách** a **distribučních trafostanicích**.
4. **Spotřeba** – domácnosti, průmysl, doprava, služby.

### Proč se energie přenáší vysokým napětím

Ztráty ve vedení vznikají na odporu vodičů a rostou s **druhou mocninou proudu**:

$$
\large \Delta P = R \cdot I^2
$$

Pro přenos stejného výkonu $$P = \sqrt{3} \cdot U \cdot I \cdot \cos\varphi$$ potřebujeme při vyšším napětí **menší proud**. Zvýšíme-li napětí 10×, klesne proud 10× a ztráty **100×**. Proto se elektrická energie přenáší co nejvyšším napětím a teprve u spotřebitelů se snižuje.

Vysoké napětí má i nevýhody: vedení potřebuje větší izolační vzdálenosti, delší izolátory a vyšší stožáry. Přenosová soustava je proto dražší a používá se jen pro velké výkony a vzdálenosti.

## Napěťové hladiny a normalizovaná napětí

Napětí v ES jsou **normalizovaná**, tedy zvolená z řady pevně stanovených hodnot. Zařízení pak lze vyrábět sériově a vzájemně propojovat.

| Hladina | Zkratka | Rozsah (střídavé napětí) | Normalizovaná napětí v ČR | Použití |
|---|---|---|---|---|
| malé napětí | MN | do 50 V | 12, 24, 48 V | ovládání, bezpečné napětí |
| nízké napětí | NN | 50 V až 1 kV | **400/230 V**, 500 V, 690 V | domácnosti, dílny, průmysl |
| vysoké napětí | VN | 1 kV až 52 kV | 6, 10, **22**, 35 kV | rozvod ve městech a obcích, velké podniky |
| velmi vysoké napětí | VVN | 52 kV až 300 kV | **110**, 220 kV | rozvod v regionech, přenos |
| zvlášť vysoké napětí | ZVN | 300 kV až 800 kV | **400** kV | přenosová soustava |

Údaj **400/230 V** znamená sdružené napětí 400 V a fázové napětí 230 V. Vysoká napětí se udávají vždy jako **sdružená**.

## Kdo elektrizační soustavu provozuje

| Účastník trhu | Úkol | Příklady v ČR |
|---|---|---|
| **výrobci** | vyrábějí elektřinu v elektrárnách | ČEZ, Sokolovská uhelná, EP Group, teplárny, majitelé fotovoltaických elektráren |
| **provozovatel přenosové soustavy** | provozuje vedení 400 a 220 kV, **řídí celou soustavu z dispečinku**, udržuje rovnováhu výroby a spotřeby | **ČEPS, a. s.** (vlastní ji stát) |
| **provozovatelé distribučních soustav** | provozují vedení 110 kV, VN a NN ve svém regionu, připojují odběratele | **ČEZ Distribuce**, **EG.D**, **PREdistribuce** |
| **obchodníci s elektřinou** | prodávají elektřinu odběratelům | desítky dodavatelů |
| **OTE, a. s.** | operátor trhu, organizuje trh s elektřinou, vyhodnocuje odchylky | |
| **ERÚ** | Energetický regulační úřad, stanovuje regulované ceny (distribuce, přenos), uděluje licence | |
| **zákazníci** | spotřebovávají elektřinu | domácnosti, firmy |

Česká přenosová soustava je propojena se soustavami všech sousedních států a je součástí propojené evropské soustavy, kterou koordinuje sdružení **ENTSO-E**. Celá kontinentální Evropa pracuje synchronně, tedy se stejnou frekvencí 50 Hz.

## Dynamičnost elektrizační soustavy

Elektrickou energii nelze ve velkém množství jednoduše skladovat. Proto musí v každém okamžiku platit:

$$
\large \text{výroba} = \text{spotřeba} + \text{ztráty}
$$

Spotřeba se ale neustále mění: ráno se zapínají spotřebiče, v poledne vyrábějí fotovoltaické elektrárny, večer se rozsvěcí. Soustava je proto **dynamická**: výroba se musí spotřebě přizpůsobovat nepřetržitě, ve vteřinách i v hodinách.

### Frekvence jako ukazatel rovnováhy

Ukazatelem rovnováhy je **frekvence**:

- když je **spotřeba větší než výroba**, chybějící energii dodají rotující alternátory ze své **setrvačnosti**. Zpomalí se a **frekvence klesá**,
- když je **výroba větší než spotřeba**, alternátory se zrychlí a **frekvence roste**.

Jmenovitá frekvence je **50 Hz** a za normálního provozu se odchyluje jen o desetiny procenta. Rotující hmoty velkých turbosoustrojí (setrvačnost soustavy) působí jako „setrvačník“, který tlumí rychlé změny. Fotovoltaické a větrné elektrárny připojené přes měniče setrvačnost nemají, a proto se v soustavách s velkým podílem obnovitelných zdrojů setrvačnost a stabilita frekvence musí řešit jinak (např. bateriovými úložišti).

### Regulace výkonu

Rovnováhu udržuje **dispečink ČEPS** pomocí **podpůrných služeb**, které nakupuje od výrobců:

1. **Primární regulace** – během **sekund** automaticky reagují regulátory turbín v elektrárnách na změnu frekvence. Zabrání dalšímu poklesu nebo růstu frekvence.
2. **Sekundární regulace** – během **minut** centrální regulátor dispečinku upravuje výkon vybraných elektráren tak, aby se frekvence vrátila na 50 Hz a dodržely se plánované toky do zahraničí.
3. **Terciární regulace** – během **desítek minut** dispečink najíždí nebo odstavuje další zdroje a uvolňuje sekundární regulaci pro další změny.

Ke krátkodobému vyrovnávání slouží hlavně rychle regulovatelné zdroje: **přečerpávací vodní elektrárny**, plynové elektrárny a stále častěji **bateriová úložiště**.

### Blackout

Pokud se rovnováhu nepodaří udržet (např. při výpadku velké elektrárny nebo důležitého vedení), frekvence nebo napětí se dostanou mimo povolené meze a ochrany začnou odpojovat zdroje a odběry. Hrozí rozpad soustavy a **blackout** – rozsáhlý výpadek dodávky elektřiny. Příkladem je výpadek ze 4. července 2025, kdy v ČR zůstalo bez elektřiny přibližně milion odběrných míst.

Po blackoutu se soustava obnovuje postupně, od zdrojů, které se dokážou rozběhnout bez napětí ze sítě (**start ze tmy**), typicky vodních elektráren. Ty pak napájejí vlastní spotřebu dalších elektráren.

## Výroba elektřiny v ČR

V roce 2025 se v ČR vyrobilo přibližně 71 TWh elektřiny (netto). Největší podíl měly **jaderné elektrárny** (přes 40 %), následovaly **uhelné elektrárny**, dále plynové, fotovoltaické, vodní, větrné a elektrárny na biomasu a bioplyn. Obnovitelné zdroje vyrobily přibližně 17 % elektřiny. Podíl uhlí rychle klesá a roste podíl fotovoltaiky.

[Zdroj: oEnergetice.cz, Energostat – roční report 2025](https://oenergetice.cz/energostat/report/rocni/2025)

## Otázky k opakování

**Co je elektroenergetika a co elektrizační soustava?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Elektroenergetika je obor zabývající se výrobou, přenosem, rozvodem a spotřebou elektrické energie. Elektrizační soustava je soubor vzájemně propojených zařízení pro výrobu, přenos, rozvod a spotřebu elektřiny, které pracují současně jako jeden celek.</p>
</details>

---

**Z jakých částí se elektrizační soustava skládá?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Výroba (elektrárny), přenos (přenosová soustava 400 a 220 kV), distribuce (distribuční soustavy 110 kV, VN a NN) a spotřeba.</p>
</details>

---

**Proč se elektřina přenáší vysokým napětím? Jak se změní ztráty, když napětí zvýšíme 10×?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Při stejném výkonu je při vyšším napětí menší proud, a ztráty ve vedení jsou úměrné druhé mocnině proudu (ΔP = R · I²). Při desetinásobném napětí klesne proud 10× a ztráty <b>100×</b>.</p>
</details>

---

**Vyjmenuj napěťové hladiny a uveď typická napětí v ČR.**

<details>
<summary>Zobrazit odpověď</summary>
<p>MN do 50 V; NN 400/230 V; VN 22 kV (35 kV, 10 kV); VVN 110 kV a 220 kV; ZVN 400 kV.</p>
</details>

---

**Kdo provozuje přenosovou soustavu a jaký má úkol?**

<details>
<summary>Zobrazit odpověď</summary>
<p>ČEPS, a. s. Provozuje vedení 400 a 220 kV, řídí celou elektrizační soustavu z dispečinku a udržuje rovnováhu mezi výrobou a spotřebou pomocí podpůrných služeb.</p>
</details>

---

**Co znamená dynamičnost elektrizační soustavy?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Výroba se musí v každém okamžiku rovnat spotřebě (včetně ztrát), protože elektřinu nelze ve velkém jednoduše skladovat. Spotřeba se neustále mění, proto se výroba musí nepřetržitě přizpůsobovat.</p>
</details>

---

**Jak se projeví, když spotřeba převýší výrobu?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Chybějící energii dodají rotující alternátory ze své setrvačnosti, zpomalí se a frekvence klesne pod 50 Hz. Regulátory elektráren pak zvýší výkon.</p>
</details>

---

**Popiš primární, sekundární a terciární regulaci.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Primární: během sekund automaticky reagují regulátory turbín na změnu frekvence. Sekundární: během minut centrální regulátor dispečinku vrací frekvenci na 50 Hz a dodržuje plánované toky. Terciární: během desítek minut dispečink najíždí nebo odstavuje další zdroje.</p>
</details>

---

**Co je blackout a jak se soustava po blackoutu obnovuje?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Rozsáhlý výpadek dodávky elektřiny při rozpadu soustavy. Obnova začíná od zdrojů schopných startu ze tmy (hlavně vodních elektráren), které postupně napájejí další elektrárny a části sítě.</p>
</details>

### [Zpět na obsah](../README.md)
