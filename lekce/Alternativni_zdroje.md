<script type="text/javascript" id="MathJax-script" async 
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"> 
</script> 


# Větrné, fotovoltaické a biomasové elektrárny

**Obnovitelné zdroje energie (OZE)** využívají energii, která se v přírodě neustále obnovuje: slunce, vítr, vodu a biomasu. Při jejich provozu nevzniká CO₂ (u biomasy jen tolik, kolik ho rostliny předtím spotřebovaly). V ČR vyrobily v roce 2025 přibližně **17 % elektřiny**, nejvíce z nich fotovoltaika, biomasa a bioplyn a vodní elektrárny.

Výroba ze slunce a větru **závisí na počasí** a nedá se řídit podle spotřeby. Soustava s velkým podílem těchto zdrojů proto potřebuje **pružné zdroje a akumulaci** (viz kapitola o odběrovém diagramu).

## Větrné elektrárny

<img width="980" alt="Větrná elektrárna a její výkonová křivka" src="../files/vetrna_elektrarna.svg" />

### Konstrukce

- **Rotor** se třemi listy (průměr dnes 100 až 170 m) zachycuje energii větru. Listy se **natáčejí** (regulace výkonu, při silném větru se stavějí „do praporu“).
- **Gondola** na vrcholu stožáru obsahuje hřídel, u některých typů **převodovku** (zvyšuje otáčky rotoru 10 až 20 min⁻¹ na otáčky generátoru) a **generátor**. Celá gondola se **natáčí proti větru**.
- **Generátor** je buď **asynchronní s kroužkovým rotorem** (dvojitě napájený), nebo **synchronní s permanentními magnety** bez převodovky (velký průměr, mnoho pólů).
- **Měnič** upraví napětí a frekvenci generátoru (otáčky se mění s větrem) na 50 Hz sítě.
- **Transformátor** zvýší napětí na 22 kV nebo 110 kV.

### Výkon

Výkon větru procházejícího plochou rotoru $$S$$:

$$
\large P = \frac{1}{2} \cdot \rho \cdot S \cdot v^3 \cdot c_p
$$

kde $$\rho$$ je hustota vzduchu (asi 1,2 kg/m³), $$v$$ rychlost větru a $$c_p$$ účinnost využití větru. Fyzikálně nelze odebrat větru více než **59,3 %** energie (**Betzova mez**), skutečné elektrárny dosahují $$c_p$$ asi 45 až 50 %.

Výkon roste s **třetí mocninou rychlosti větru**: při dvojnásobné rychlosti větru je výkon **8× větší**. Proto se elektrárny staví na místa s větrem (hřebeny hor, pobřeží, moře) a na vysoké stožáry, kde fouká silněji.

Elektrárna se rozbíhá při rychlosti asi 3 m/s, jmenovitého výkonu dosáhne kolem 12 m/s a při silném větru nad asi 25 m/s se z bezpečnostních důvodů odstaví.

- **Výhody**: bez paliva a emisí, nízké provozní náklady, rychlá výstavba.
- **Nevýhody**: výroba kolísá s větrem, v ČR má elektrárna průměrně jen asi 20 až 25 % jmenovitého výkonu, hluk, vliv na krajinu a ptáky.

## Fotovoltaické elektrárny

### Fotovoltaický článek

**Fotovoltaický článek** přeměňuje energii slunečního záření přímo na elektrickou energii. Je to **velkoplošná dioda (přechod PN)** z křemíku: dopadající fotony uvolní v polovodiči elektrony a díry a elektrické pole přechodu PN je rozdělí – na článku vznikne **stejnosměrné napětí asi 0,5 až 0,6 V**.

- Články se spojují **do série** (vyšší napětí) a **paralelně** (vyšší proud) do **panelů** (moduly 400 až 500 W, napětí 30 až 50 V) a panely do **řetězců**.
- Účinnost běžných křemíkových panelů je asi **20 až 23 %**.
- Výkon panelu se udává ve **Wp** (watt peak) – výkon při standardních podmínkách (ozáření 1000 W/m², teplota článku 25 °C). Skutečný výkon závisí na ozáření, sklonu a orientaci panelu a na teplotě (s rostoucí teplotou výkon klesá).

### Fotovoltaická elektrárna

<img width="900" alt="Síťová fotovoltaická elektrárna" src="../files/fve_schema.svg" />

- **Střídač** mění stejnosměrné napětí panelů na střídavé napětí sítě 230/400 V, 50 Hz. Obsahuje sledovač bodu maximálního výkonu (**MPPT**), který nastavuje pracovní bod panelů tak, aby dávaly největší výkon.
- **Síťová (on-grid)** elektrárna dodává přebytky do sítě přes **obousměrný elektroměr**. **Ostrovní (off-grid)** systém není připojen k síti a potřebuje **baterie** (chaty, odlehlá místa).
- **Hybridní** systém kombinuje obojí – s baterií, která ukládá polední přebytky na večer.

Instalovaný výkon fotovoltaických elektráren v ČR už převýšil výkon jaderných elektráren (přes 4 GW), většina je na střechách rodinných domů a firem, a stále rychle roste. Fotovoltaika vyrobila v roce 2025 asi 4,7 TWh.

- **Výhody**: bez paliva, emisí a hluku, bez pohyblivých částí, výroba v místě spotřeby, klesající cena.
- **Nevýhody**: výroba jen ve dne a hlavně v létě (v ČR se ročně vyrobí asi 1000 až 1100 kWh z 1 kWp), nemožnost řídit výrobu, polední přebytky v síti, střídače přes měniče nedodávají setrvačnost.

## Biomasa a bioplyn

**Biomasa** je organická hmota rostlinného původu: dřevo, štěpka, sláma, energetické plodiny (řepka, kukuřice, rychle rostoucí dřeviny) a odpady ze zemědělství a lesnictví.

- **Spalování biomasy** – v kotlích (roštových, fluidních) teplárny nebo v upravených uhelných kotlích spolu s uhlím. Výroba je stejná jako v tepelné elektrárně (kotel, parní turbína, alternátor).
- **Bioplyn** – vzniká **anaerobním kvašením** (bez přístupu vzduchu) organických látek v **bioplynové stanici**: kejda, siláž kukuřice, zbytky potravin. Hlavní složkou je **metan**. Bioplyn spaluje **kogenerační jednotka** – plynový spalovací motor, který pohání generátor; teplo z chlazení motoru a spalin se využije k vytápění. Bioplyn lze i vyčistit na **biometan** a vtláčet do plynárenské sítě.

Biomasa se dá **skladovat** a vyrábět z ní elektřinu podle potřeby, na rozdíl od slunce a větru. Je ale potřeba velká plocha pro pěstování a pěstování energetických plodin soupeří s výrobou potravin.

## Akumulace energie

S rostoucím podílem slunce a větru roste význam ukládání energie:

- **přečerpávací vodní elektrárny** – velké kapacity, vysoká účinnost (asi 75 %), ale potřebují vhodný terén,
- **bateriová úložiště** (lithium-iontová) – velmi rychlá reakce (zlomky sekundy), vhodná pro regulaci frekvence a přesun polední výroby na večer; v ČR rychle přibývají,
- domácí baterie u fotovoltaických elektráren,
- **vodík** – výroba elektrolýzou z přebytků elektřiny a zpětná výroba elektřiny v palivových článcích; zatím drahý a s nízkou účinností.

## Otázky k opakování

**Proč výkon větrné elektrárny tolik závisí na rychlosti větru?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Výkon větru je úměrný třetí mocnině rychlosti (P = ½ · ρ · S · v³ · c<sub>p</sub>). Při dvojnásobné rychlosti větru je výkon osmkrát větší.</p>
</details>

---

**Co je Betzova mez?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Fyzikální maximum podílu energie, kterou lze odebrat proudícímu větru: 59,3 %. Skutečné elektrárny využijí asi 45 až 50 %.</p>
</details>

---

**Popiš hlavní části větrné elektrárny.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Rotor se třemi natáčivými listy, gondola (hřídel, případně převodovka, generátor), natáčení gondoly proti větru, stožár, měnič, který upravuje napětí a frekvenci na 50 Hz, a transformátor pro připojení do sítě VN nebo VVN.</p>
</details>

---

**Jaké generátory se používají ve větrných elektrárnách a proč je nutný měnič?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Asynchronní s kroužkovým rotorem (dvojitě napájený) nebo synchronní s permanentními magnety. Otáčky rotoru se mění podle větru, takže napětí a frekvence generátoru nejsou stálé. Měnič je upraví na 50 Hz sítě.</p>
</details>

---

**Na jakém principu pracuje fotovoltaický článek? Jaké napětí dává?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Je to velkoplošná dioda (přechod PN) z křemíku. Fotony uvolní v polovodiči nosiče náboje, elektrické pole přechodu je rozdělí a vznikne stejnosměrné napětí asi 0,5 až 0,6 V na článek.</p>
</details>

---

**K čemu slouží střídač ve fotovoltaické elektrárně a co je MPPT?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Střídač mění stejnosměrné napětí panelů na střídavé napětí sítě 230/400 V, 50 Hz. MPPT (sledovač bodu maximálního výkonu) nastavuje pracovní bod panelů tak, aby při daném osvitu a teplotě dávaly největší výkon.</p>
</details>

---

**Jaký je rozdíl mezi síťovou a ostrovní fotovoltaickou elektrárnou?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Síťová elektrárna je připojena k síti a přebytky do ní dodává přes obousměrný elektroměr. Ostrovní není připojena k síti a energii pro dobu bez slunce ukládá do baterií.</p>
</details>

---

**Jak vzniká bioplyn a jak se z něj vyrábí elektřina?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Anaerobním kvašením organických látek (kejda, siláž, zbytky potravin) v bioplynové stanici; hlavní složkou je metan. Spaluje se v kogenerační jednotce – plynovém motoru s generátorem, jehož odpadní teplo se využije k vytápění.</p>
</details>

---

**Proč soustava s velkým podílem slunce a větru potřebuje akumulaci? Uveď příklady akumulace.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Výroba ze slunce a větru závisí na počasí a nekryje se se spotřebou. Přebytky je potřeba uložit a použít v době nedostatku. Akumulace: přečerpávací vodní elektrárny, bateriová úložiště, domácí baterie, výhledově vodík.</p>
</details>

### [Zpět na obsah](../README.md)
