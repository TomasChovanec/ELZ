<script type="text/javascript" id="MathJax-script" async 
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"> 
</script> 


# Vodiče a kabely

Vodiče a kabely přenášejí elektrickou energii od zdroje ke spotřebičům. Správná volba typu a průřezu rozhoduje o **bezpečnosti** (přehřátí, požár), **funkci** (úbytek napětí) a **životnosti** instalace.

## Materiály vodičů

| Vlastnost | Měď (Cu) | Hliník (Al) |
|---|---|---|
| rezistivita ρ | 0,0178 Ω·mm²/m | 0,0286 Ω·mm²/m (asi 1,6× větší) |
| hustota | 8,9 kg/dm³ | 2,7 kg/dm³ (asi 3× lehčí) |
| mechanické vlastnosti | pevná, dobře se ohýbá a spojuje | méně pevný, „teče“ pod tlakem ve svorkách, na vzduchu se pokrývá nevodivým oxidem |
| cena | dražší | levnější |
| použití | domovní a průmyslové instalace, vinutí, ohebné šňůry | venkovní vedení (lana AlFe), kabely velkých průřezů v distribuci |

Hliník potřebuje pro stejný proud asi 1,6× větší průřez, ale i tak je lehčí a levnější. V domovních instalacích se hliníkové vodiče malých průřezů už nepoužívají – spoje se uvolňovaly a zahřívaly.

## Druhy vodičů

**Podle konstrukce:**

- **holé vodiče** – bez izolace: venkovní vedení (lana AlFe), přípojnice, uzemnění,
- **izolované vodiče** – jedno jádro s izolací (např. pro rozvaděče, do trubek),
- **kabely** – jedno nebo více izolovaných jader (žil) ve společném **plášti**, který je chrání před mechanickým poškozením a vlhkostí. Lze je uložit přímo do země, do zdi nebo na povrch,
- **šňůry** – ohebné kabely pro připojení pohyblivých spotřebičů.

**Podle provedení jádra:**

- **plné (jednodrátové)** – pro pevné uložení (domovní rozvody),
- **lanované** – z několika drátů, větší průřezy,
- **jemně lanované (ohebné)** – z mnoha tenkých drátků, pro pohyblivé přívody a šňůry; konce se opatřují **dutinkami**.

**Podle napětí:** vodiče a kabely pro **NN** (do 1 kV) a **VN a VVN**.

## Konstrukce kabelů

<img width="980" alt="Řez kabelem NN a kabelem VN" src="../files/kabely_rez.svg" />

**Kabel NN** se skládá z jader s barevnou izolací, výplně (drží tvar kabelu) a pláště. Izolace a plášť jsou nejčastěji z **PVC**, pro náročnější prostředí z polyetylenu nebo pryže. V budovách s požadavky na požární bezpečnost (nemocnice, tunely, obchodní centra) se používají **bezhalogenové kabely**, které při hoření neuvolňují jedovaté a korozivní plyny a málo kouří.

**Kabel VN** (22 kV) má navíc:

- **polovodivé vrstvy** na jádru a na izolaci, které vyrovnávají elektrické pole, aby v izolaci nevznikaly místa se silným polem a výboje,
- silnější izolaci ze **zesíťovaného polyetylenu (XLPE)**,
- **kovové stínění** z měděných drátů, které je uzemněné – drží elektrické pole uvnitř kabelu a odvádí poruchové proudy.

## Značení vodičů a kabelů

### Barvy žil

| Vodič | Barva |
|---|---|
| fázový vodič L1 (L) | **hnědá** |
| fázový vodič L2 | **černá** |
| fázový vodič L3 | **šedá** |
| střední (nulový) vodič N | **modrá** (světle modrá) |
| ochranný vodič PE | **zelenožlutá** |
| vodič PEN | zelenožlutá s **modrými konci** (nebo modrá se zelenožlutými konci) |

**Zelenožlutá barva** je vyhrazena **jen pro ochranný vodič** a nesmí se použít pro jiný účel. Modrá se smí použít pro jiný účel jen tehdy, když v obvodu není střední vodič.

### Harmonizované značení (evropské)

Používá se pro vodiče a šňůry, např. **H07V-U 2,5** nebo **H05VV-F 3G1,5**:

| Pozice | Význam | Příklady |
|---|---|---|
| 1 | typ normy | **H** – harmonizovaný typ |
| 2 | jmenovité napětí U₀/U | **03** – 300/300 V, **05** – 300/500 V, **07** – 450/750 V |
| 3 | izolace | **V** – PVC, **R** – pryž |
| 4 | plášť (pokud je) | **V** – PVC, **N** – chloroprenová pryž |
| 5 | konstrukce jádra | **U** – plné jednodrátové, **R** – lanované, **K** – jemně lanované pro pevné uložení, **F** – jemně lanované ohebné |
| 6 | počet a průřez žil | **3G1,5** – 3 žíly 1,5 mm², z toho jedna zelenožlutá; **3X1,5** – bez zelenožluté |

Např. **H07V-K 6** je jednožilový vodič 450/750 V s PVC izolací, jemně lanovaný, průřez 6 mm² – typický vodič pro zapojování rozvaděčů.

### České značení kabelů

Pro kabely se běžně používá české značení, např. **CYKY-J 3×2,5**:

| Písmeno | Význam |
|---|---|
| **C** | jádro z **mědi** (**A** – hliník) |
| **Y** | izolace žil z **PVC** (**X** – zesíťovaný polyetylen, **E** – polyetylen) |
| **K** | **kabel** (**S** – šňůra) |
| **Y** | plášť z **PVC** (**H** – bezhalogenový) |
| **Lo** | **plochý (oválný)** tvar – kabel bez tohoto písmene je kulatý |
| **-J** | kabel **se zelenožlutou žílou** (**-O** – bez zelenožluté žíly) |
| **3×2,5** | počet žil × průřez v mm² |

Příklady:

- **CYKY-J 3×2,5** – měděný kabel s PVC izolací a pláštěm, 3 žíly 2,5 mm² včetně zelenožluté; zásuvkové okruhy v domovních rozvodech,
- **CYKYLo-J 3×1,5** – plochý kabel pro světelné okruhy, vhodný pod omítku,
- **CYKY-J 5×10** – trojfázový přívod (L1, L2, L3, N, PE),
- **AYKY-J 4×120** – hliníkový kabel velkého průřezu pro přípojky a rozvody v zemi,
- **CYSY 3×1,5** – ohebná šňůra pro připojení spotřebiče,
- **CXKH-R** – bezhalogenový kabel se zvýšenou požární odolností.

Kabely pro pevné uložení v budovách se navíc označují **třídou reakce na oheň** (např. **Dca**, **B2ca**) podle evropského nařízení o stavebních výrobcích (CPR). Pro únikové cesty a veřejné budovy předepisuje projekt vyšší třídy.

## Dimenzování vodičů

**Dimenzování** znamená zvolit **průřez** vodiče tak, aby vyhověl všem požadavkům. Kontroluje se:

### 1. Dovolené oteplení

Proud zahřívá vodič (ztráty $$R \cdot I^2$$). Teplota izolace nesmí překročit dovolenou hodnotu: **70 °C pro PVC**, **90 °C pro XLPE**. Při vyšší teplotě izolace rychle stárne, křehne a hrozí zkrat a požár.

Kolik tepla vodič odvede, závisí na **způsobu uložení**:

- vodič volně na vzduchu nebo na kabelovém žlabu se chladí dobře,
- vodič v trubce, v tepelně izolované stěně nebo ve svazku s dalšími kabely se chladí hůř, a proto pro něj platí **menší dovolený proud**,
- vyšší teplota okolí dovolený proud dále snižuje.

Dovolené proudy pro různé způsoby uložení uvádějí **normové tabulky** (ČSN 33 2000-5-52) a katalogy výrobců. Pro orientaci v domovních rozvodech (Cu, PVC):

| Průřez Cu | Typické použití | Typické jištění |
|---|---|---|
| 1,5 mm² | světelné okruhy | 10 A |
| 2,5 mm² | zásuvkové okruhy | 16 A |
| 4 a 6 mm² | sporák, průtokový ohřívač, přívody podružných rozvaděčů | 20 až 32 A |
| 10 a 16 mm² | hlavní přívody domu | 32 až 63 A |

Průřez a jištění spolu souvisejí: jistič musí chránit vodič před přetížením. Musí platit, že **proud obvodu ≤ jmenovitý proud jističe ≤ dovolený proud vodiče**:

$$
\large I_B \leq I_n \leq I_Z
$$

### 2. Úbytek napětí

Na odporu a reaktanci dlouhého vedení vzniká **úbytek napětí** a spotřebič dostane nižší napětí. V instalacích NN se doporučuje úbytek **do 3 % pro světelné a 5 % pro ostatní okruhy**.

Vodič délky $$l$$ má odpor $$R = \rho \cdot l / S$$ a reaktanci $$X = x \cdot l$$, kde $$x$$ je reaktance na jednotku délky (kabely NN asi 0,08 Ω/km, venkovní vedení asi 0,35 Ω/km).

Úbytek napětí **jednofázového** vedení (proud teče fázovým vodičem tam a středním vodičem zpět, proto 2):

$$
\large \Delta U = 2 \cdot I \cdot (R \cos\varphi + X \sin\varphi)
$$

Úbytek **sdruženého** napětí **trojfázového** vedení při symetrickém zatížení (středním vodičem proud neteče, √3 je přepočet z fázového na sdružené napětí):

$$
\large \Delta U = \sqrt{3} \cdot I \cdot (R \cos\varphi + X \sin\varphi)
$$

Úbytek fázového napětí je $$I \cdot (R \cos\varphi + X \sin\varphi)$$. Výsledek porovnáváme se sdruženým napětím 400 V, resp. fázovým 230 V.

Vztahy jsou přibližné: počítají rozdíl **velikostí** napětí na začátku a na konci vedení. Činná složka proudu vytváří úbytek hlavně na odporu R, jalová složka na reaktanci X.

U kabelů NN malých průřezů (do asi 25 mm²) je X mnohem menší než R a člen $$X \sin\varphi$$ lze zanedbat. Pro odporovou zátěž ($$\cos\varphi = 1$$) pak platí jednoduché vztahy:

$$
\large \Delta U_{1f} = \frac{2 \cdot \rho \cdot l \cdot I}{S} \qquad \Delta U_{3f} = \frac{\sqrt{3} \cdot \rho \cdot l \cdot I}{S}
$$

Výpočet s $$\cos\varphi = 1$$ dává u malých průřezů bezpečný (horní) odhad úbytku.

**Příklad:** přívod do dílny délky 40 m, proud 16 A, Cu 2,5 mm²:

$$
\Delta U = \frac{2 \cdot 0{,}0178 \cdot 40 \cdot 16}{2{,}5} \approx 9{,}1\ \text{V} \;\rightarrow\; \frac{9{,}1}{230} \cdot 100\ \% \approx 4\ \%
$$

Úbytek je na hranici. Pro delší vedení je nutné zvolit větší průřez, např. 4 mm² (úbytek asi 2,5 %).

### 3. Mechanická pevnost

Vodič musí vydržet mechanické namáhání při montáži a provozu. Proto jsou stanoveny **nejmenší průřezy**, např. pro pevně uložené silové obvody **1,5 mm² Cu**, pro ohebné šňůry 0,75 mm², pro venkovní vedení podle rozpětí.

### 4. Zkratová odolnost

Při zkratu teče vodičem velký proud, než ochrana vypne. Vodič se nesmí za tuto dobu ohřát nad dovolenou zkratovou teplotu. U velkých průřezů a v blízkosti transformátorů se tato podmínka kontroluje výpočtem.

**Výsledný průřez je největší z průřezů**, které vyjdou ze všech podmínek.

## Otázky k opakování

**Porovnej měď a hliník jako materiál vodičů.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Měď má menší rezistivitu (0,0178 Ω·mm²/m), je pevnější a lépe se spojuje, ale je těžší a dražší. Hliník má 1,6× větší rezistivitu, je 3× lehčí a levnější, ale ve svorkách „teče“ a oxiduje. Měď se používá v instalacích, hliník ve venkovních vedeních a kabelech velkých průřezů.</p>
</details>

---

**Jaký je rozdíl mezi vodičem, kabelem a šňůrou?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Vodič je jedno jádro (holé nebo s izolací). Kabel má jednu nebo více izolovaných žil ve společném plášti, který je chrání. Šňůra je ohebný kabel s jemně lanovanými žilami pro pohyblivé spotřebiče.</p>
</details>

---

**Jakými barvami se značí vodiče L1, L2, L3, N a PE?**

<details>
<summary>Zobrazit odpověď</summary>
<p>L1 hnědá, L2 černá, L3 šedá, N modrá, PE zelenožlutá. PEN zelenožlutá s modrými konci.</p>
</details>

---

**Co znamená označení CYKY-J 3×2,5?**

<details>
<summary>Zobrazit odpověď</summary>
<p>C – měděné jádro, Y – PVC izolace žil, K – kabel, Y – PVC plášť, J – se zelenožlutou žílou, 3 žíly o průřezu 2,5 mm².</p>
</details>

---

**Co znamená označení H07V-K 6?**

<details>
<summary>Zobrazit odpověď</summary>
<p>H – harmonizovaný typ, 07 – jmenovité napětí 450/750 V, V – PVC izolace, K – jemně lanované jádro pro pevné uložení, průřez 6 mm².</p>
</details>

---

**Jak se liší kabel VN od kabelu NN?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Má silnější izolaci (nejčastěji XLPE), polovodivé vrstvy na jádru a na izolaci, které vyrovnávají elektrické pole, a uzemněné kovové stínění.</p>
</details>

---

**Podle jakých hledisek se dimenzují vodiče?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Podle dovoleného oteplení (s ohledem na způsob uložení a teplotu okolí), podle úbytku napětí, podle mechanické pevnosti a podle zkratové odolnosti. Výsledný průřez je největší z vypočtených.</p>
</details>

---

**Proč závisí dovolený proud vodiče na způsobu uložení?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Teplo vzniklé ve vodiči se musí odvést do okolí. Na vzduchu se vodič chladí dobře, v trubce, v tepelné izolaci nebo ve svazku s jinými kabely hůř, a proto při stejném proudu dosáhne vyšší teploty.</p>
</details>

---

**Vypočítej úbytek napětí na jednofázovém vedení Cu 1,5 mm² délky 25 m při proudu 10 A. Vyhoví pro světelný okruh?**

<details>
<summary>Zobrazit odpověď</summary>
<p>ΔU = 2 · 0,0178 · 25 · 10 / 1,5 ≈ <b>5,9 V</b>, tj. 5,9 / 230 ≈ <b>2,6 %</b>. Vyhoví (doporučená mez pro světelné okruhy je 3 %).</p>
</details>

---

**Jaký vztah musí platit mezi proudem obvodu, jističem a dovoleným proudem vodiče?**

<details>
<summary>Zobrazit odpověď</summary>
<p>I<sub>B</sub> ≤ I<sub>n</sub> ≤ I<sub>Z</sub> – proud obvodu nesmí být větší než jmenovitý proud jističe a ten nesmí být větší než dovolený proud vodiče.</p>
</details>

### [Zpět na obsah](../README.md)
