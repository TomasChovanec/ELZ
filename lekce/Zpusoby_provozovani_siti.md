<script type="text/javascript" id="MathJax-script" async 
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"> 
</script> 


# Způsoby provozování sítí podle uzlu zdroje

Trojfázové sítě se rozlišují podle toho, jak je **uzel zdroje** (uzel vinutí transformátoru zapojeného do hvězdy) spojen se zemí. Na tom závisí, co se stane při **zemním spojení** – když se jedna fáze dotkne země (spadlý vodič, větev stromu, porušená izolace kabelu):

- v síti s **uzemněným uzlem** vznikne zkrat přes zem, teče velký proud a vedení se musí **okamžitě vypnout**,
- v síti s **izolovaným nebo nepřímo uzemněným uzlem** teče zemí jen malý proud a síť může **krátkou dobu pracovat dál**. Mezitím se porucha vyhledá.

## Sítě vysokého a velmi vysokého napětí

<img width="960" alt="Způsoby uzemnění uzlu v sítích VN a VVN" src="../files/site_uzel_vn.svg" />

### Přímo uzemněný uzel

Uzel transformátoru je **přímo spojen se zemí**.

- Při zemním spojení vznikne **zkrat**, ochrany vedení **okamžitě vypnou**.
- Napětí zdravých fází proti zemi se při poruše téměř nezvýší, takže izolace se dimenzuje jen na **fázové napětí** – to je u vysokých napětí velká úspora.
- Použití: **sítě VVN a ZVN (110 kV, 220 kV, 400 kV)** a **sítě NN**.

### Izolovaný uzel

Uzel transformátoru **není spojen se zemí**. Vedení ale mají **kapacitu proti zemi** (vodiče a země tvoří kondenzátor), takže při zemním spojení teče místem poruchy **kapacitní proud** zdravých fází.

- Proud je malý (jednotky až desítky ampérů), síť může pracovat dál a dodávka se nepřeruší.
- Napětí zdravých fází proti zemi vzroste na **sdružené napětí** ($$\sqrt{3}$$× víc), izolace musí být dimenzovaná na sdružené napětí.
- Při větším kapacitním proudu (rozsáhlé sítě, kabely) v místě poruchy hoří **přerušovaný oblouk**, který způsobuje přepětí.
- Použití: menší sítě VN, průmyslové sítě.

### Uzel uzemněný přes zhášecí tlumivku

Uzel je spojen se zemí přes **zhášecí (Petersenovu) tlumivku**. Při zemním spojení teče tlumivkou **indukční proud**, který je opačný než kapacitní proud vedení. Tlumivka je naladěná tak, aby se oba proudy téměř **vyrušily** (síť je **kompenzovaná**).

- Proud místem poruchy je velmi malý, oblouk na izolátorech **sám zhasne** a mnoho poruch zmizí bez vypnutí (např. dotek větve).
- Síť může se zemním spojením pracovat až několik hodin, než se porucha najde.
- Použití: **sítě VN 22 kV a 35 kV v ČR**. Kabelové sítě ve městech se často uzemňují také přes **odporník**, který omezí poruchový proud a umožní ochranám poruchu rychle vypnout.

| Způsob uzemnění uzlu | Proud při zemním spojení | Provoz při poruše | Napětí zdravých fází | Použití |
|---|---|---|---|---|
| přímo uzemněný | velký (zkrat) | okamžité vypnutí | téměř beze změny | VVN, ZVN, NN |
| izolovaný | malý kapacitní | může pokračovat | vzroste na sdružené | malé sítě VN |
| přes zhášecí tlumivku | velmi malý (kompenzovaný) | může pokračovat, oblouk sám zhasne | vzroste na sdružené | VN 22 kV, 35 kV |
| přes odporník | omezený | rychlé vypnutí | vzroste | kabelové sítě VN |

## Sítě nízkého napětí

Sítě NN se označují **dvěma až třemi písmeny**:

- **1. písmeno – uzel zdroje:**
  - **T** (*terra*) – uzel je **uzemněný**,
  - **I** (*isolation*) – uzel je **izolovaný** od země nebo uzemněný přes velkou impedanci.
- **2. písmeno – neživé části (kostry) spotřebičů:**
  - **N** (*neutral*) – kostry jsou spojené s **uzemněným uzlem zdroje** ochranným vodičem,
  - **T** – kostry jsou **uzemněné vlastním zemničem**, nezávislým na uzemnění zdroje.
- **3. písmeno (jen sítě TN) – uspořádání vodičů N a PE:**
  - **C** (*combined*) – funkci středního a ochranného vodiče plní **jeden vodič PEN**,
  - **S** (*separated*) – **střední vodič N** a **ochranný vodič PE** jsou **oddělené**.

<img width="1000" alt="Sítě NN: TN-C, TN-S, TN-C-S, TT, IT" src="../files/site_nn.svg" />

| Síť | Popis | Použití |
|---|---|---|
| **TN-C** | uzel uzemněný, společný vodič PEN (4 vodiče) | distribuční sítě NN, starší rozvody s průřezem vodičů nad 10 mm² Cu |
| **TN-S** | uzel uzemněný, oddělené vodiče N a PE v celé síti (5 vodičů) | nové rozvody v průmyslu a budovách napájených z vlastní trafostanice |
| **TN-C-S** | od zdroje PEN, v určitém místě se rozdělí na N a PE; **po rozdělení se N a PE už nesmí spojit** | **nejběžnější síť v ČR** – distribuční síť je TN-C, v elektroměrovém nebo hlavním rozvaděči budovy se PEN rozdělí |
| **TT** | uzel uzemněný, kostry uzemněné vlastním zemničem | místa bez sítě TN, venkovské sítě v některých zemích, staveniště |
| **IT** | uzel izolovaný, kostry uzemněné | **nemocnice (operační sály), doly, chemický průmysl** – místa, kde první porucha nesmí přerušit napájení; nutná kontrola izolace |

Barevné značení vodičů: **N** světle modrý, **PE** zelenožlutý, **PEN** zelenožlutý se světle modrými konci (podrobně v kapitole o vodičích a kabelech).

## Otázky k opakování

**Co je zemní spojení a jak se projeví v síti s uzemněným a s izolovaným uzlem?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Spojení jedné fáze se zemí. V síti s uzemněným uzlem vznikne zkrat s velkým proudem a vedení se musí okamžitě vypnout. V síti s izolovaným uzlem teče jen malý kapacitní proud a síť může krátkou dobu pracovat dál.</p>
</details>

---

**Proč se sítě 110 kV a vyšší provozují s přímo uzemněným uzlem?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Napětí zdravých fází proti zemi se při poruše nezvýší, takže izolace se dimenzuje jen na fázové napětí. Při vysokých napětích to znamená velkou úsporu na izolátorech, transformátorech a dalších zařízeních.</p>
</details>

---

**Kde se vezme proud při zemním spojení v síti s izolovaným uzlem, když uzel není spojen se zemí?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Vodiče vedení mají kapacitu proti zemi. Při zemním spojení se uzavře obvod přes kapacity zdravých fází a místem poruchy teče kapacitní proud.</p>
</details>

---

**Vysvětli funkci zhášecí tlumivky.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Tlumivka v uzlu transformátoru dodá při zemním spojení indukční proud, který je opačný než kapacitní proud vedení. Oba proudy se téměř vyruší, proud místem poruchy je velmi malý a oblouk sám zhasne. Síť může pracovat dál. Používá se v sítích VN 22 kV a 35 kV.</p>
</details>

---

**Co znamenají písmena v označení sítě TN-C-S?**

<details>
<summary>Zobrazit odpověď</summary>
<p>T – uzel zdroje je uzemněný; N – kostry spotřebičů jsou spojené s uzlem zdroje; C-S – část sítě má společný vodič PEN, který se v určitém místě rozdělí na oddělený střední vodič N a ochranný vodič PE.</p>
</details>

---

**Jakou síť NN najdeme v běžném rodinném domě? Kde se PEN rozděluje?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Síť TN-C-S. Přípojka z distribuční sítě je TN-C s vodičem PEN, který se rozdělí na N a PE v elektroměrovém nebo hlavním rozvaděči domu. Za tímto bodem se N a PE už nesmí spojit.</p>
</details>

---

**Kde se používá síť IT a proč?**

<details>
<summary>Zobrazit odpověď</summary>
<p>V nemocnicích (operační sály, JIP), dolech a provozech, kde první porucha izolace nesmí způsobit vypnutí napájení. Uzel je izolovaný, takže při prvním spojení fáze s kostrou teče jen malý proud. Izolace se musí trvale kontrolovat hlídačem izolace.</p>
</details>

### [Zpět na obsah](../README.md)
