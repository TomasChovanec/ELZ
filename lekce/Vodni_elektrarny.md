<script type="text/javascript" id="MathJax-script" async 
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"> 
</script> 


# Vodní elektrárny a turbíny

Vodní elektrárna přeměňuje **polohovou (potenciální) a pohybovou energii vody** na elektrickou energii. Voda protéká **vodní turbínou**, která pohání **alternátor** (hydroalternátor s mnoha póly, viz kapitola o alternátoru).

Výkon vodní elektrárny:

$$
\large P = \rho \cdot g \cdot Q \cdot H \cdot \eta
$$

kde:

- $$\rho$$ je hustota vody (1000 kg/m³),
- $$g$$ je tíhové zrychlení (9,81 m/s²),
- $$Q$$ je průtok [m³/s],
- $$H$$ je spád [m] – výškový rozdíl hladin před a za elektrárnou,
- $$\eta$$ je celková účinnost (turbína, alternátor, transformátor), u velkých elektráren až 90 %.

Výkon závisí na **součinu průtoku a spádu**: stejný výkon dá malý průtok s velkým spádem (horské elektrárny) i velký průtok s malým spádem (elektrárny na velkých řekách).

Příklad: elektrárna se spádem 20 m a průtokem 50 m³/s s účinností 88 % má výkon $$P = 1000 \cdot 9{,}81 \cdot 50 \cdot 20 \cdot 0{,}88 \approx 8{,}6\ \text{MW}$$.

## Rozdělení vodních elektráren

| Druh | Princip | Provoz v diagramu | Příklady v ČR |
|---|---|---|---|
| **průtočné** | využívají průtok řeky tak, jak přitéká, bez velké nádrže | **základní pásmo** (běží nepřetržitě podle průtoku) | elektrárny na Labi a Vltavě pod Prahou, malé vodní elektrárny |
| **akumulační** | přehrada zadržuje vodu ve velké nádrži, elektrárna vyrábí, kdy je potřeba | **špičkové a pološpičkové pásmo** | Orlík, Slapy, Lipno, Kamýk (Vltavská kaskáda) |
| **přečerpávací (PVE)** | dvě nádrže v různé výšce, voda se čerpá nahoru a pouští dolů | **špičkové pásmo**, regulace, akumulace | Dlouhé Stráně, Dalešice, Štěchovice II |
| **malé vodní elektrárny (MVE)** | výkon do 10 MW, jezy a náhony na menších tocích | základní pásmo | stovky elektráren na menších řekách |

## Přečerpávací vodní elektrárny (PVE)

<img width="900" alt="Přečerpávací vodní elektrárna" src="../files/pve.svg" />

PVE má **horní a dolní nádrž** a ve strojovně **reverzní turbínu** (Francisova turbína, která umí pracovat i jako čerpadlo) spojenou s **motorgenerátorem** (synchronní stroj, který pracuje jako motor i generátor):

- při **přebytku elektřiny** (v noci, v poledne při vysoké výrobě fotovoltaiky) stroj pracuje jako **motor s čerpadlem** a čerpá vodu do horní nádrže,
- při **nedostatku elektřiny** (ve špičce, při výpadku zdroje) voda teče dolů a stroj pracuje jako **turbína s alternátorem**.

PVE elektřinu nevyrábí, ale **ukládá**: z energie spotřebované na čerpání se vrátí asi **75 %**. Přesto jsou pro elektrizační soustavu velmi cenné:

- **akumulace energie** ve velkém (největší „baterie“ v soustavě),
- **velmi rychlý start** – na plný výkon najedou za 1 až 2 minuty, přepnou z čerpání na výrobu během několika minut,
- **regulace výkonu a frekvence** (podpůrné služby pro ČEPS),
- **vyrovnávání odběrového diagramu** – zvyšují spotřebu v době přebytku a kryjí špičky,
- **start ze tmy** – po blackoutu se rozběhnou bez napětí ze sítě a pomohou obnovit soustavu.

| PVE | Výkon | Zajímavost |
|---|---|---|
| **Dlouhé Stráně** (Jeseníky) | 2 × 325 MW = 650 MW | největší reverzní turbína v Evropě, největší spád v ČR (510,7 m), horní nádrž ve výšce 1350 m |
| **Dalešice** (Vysočina) | 4 soustrojí, celkem 475 MW | součást vodního díla Dalešice–Mohelno, najede na plný výkon do 60 s |
| **Štěchovice II** (Vltava) | 45 MW | nejstarší česká PVE (1947) |

ČEZ připravuje přestavbu **vodní elektrárny Orlík** na přečerpávací: dvě ze čtyř soustrojí dostanou reverzní turbíny.

## Vodní turbíny

Turbíny dělíme na dva základní druhy:

- **rovnotlaké** – celý spád se přemění na rychlost vody v dýze ještě před turbínou, kolo se otáčí na vzduchu a voda na něj působí jen svým pohybem (Pelton, Bánki),
- **přetlakové** – kolo je celé zaplavené vodou, tlak vody se mění na pohyb až v oběžném kole (Francis, Kaplan).

<img width="1000" alt="Vodní turbíny Pelton, Francis, Kaplan a Bánki" src="../files/vodni_turbiny.svg" />

### Peltonova turbína

- **Oběžné kolo s dvojitými lžícemi** (korečky) po obvodu, na které z **dýzy** dopadá tenký proud vody velkou rychlostí. Výkon se řídí **jehlou** v dýze, která mění průřez paprsku.
- Rovnotlaká turbína, **velké spády** (stovky až přes 1000 m), **malé průtoky**.
- Použití: vysokohorské elektrárny (Alpy, Norsko). V ČR téměř není využitelná.

### Francisova turbína

- Voda přitéká **spirální skříní** (spirálou), přes **rozváděcí lopatky** (natáčením se řídí průtok a výkon) vstupuje do **oběžného kola** ze stran a vytéká středem dolů do **savky**.
- Přetlaková turbína, **střední spády** (asi 10 až 700 m) a střední průtoky. **Nejrozšířenější** turbína.
- Lze ji stavět jako **reverzní** (turbína i čerpadlo) – používá se v PVE (Dlouhé Stráně, Dalešice) a v akumulačních elektrárnách (Orlík, Slapy).

<img width="400" alt="Oběžné kolo Francisovy turbíny" src="https://upload.wikimedia.org/wikipedia/commons/3/32/Sanxia_Runner04_300.jpg" />

*Oběžné kolo Francisovy turbíny pro elektrárnu Tři soutěsky. Foto: Voith Siemens Hydro Power Generation, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Sanxia_Runner04_300.jpg), licence [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).*

### Kaplanova turbína

- Oběžné kolo má tvar **lodního šroubu** se 3 až 6 lopatkami, voda protéká **osově** (ve směru hřídele).
- Lopatky oběžného kola i rozváděcí lopatky jsou **natáčivé**, proto má turbína vysokou účinnost i při kolísajícím průtoku (**dvojitá regulace**).
- Přetlaková turbína, **malé spády** (asi 2 až 50 m) a **velké průtoky**.
- Použití: **průtočné elektrárny na velkých řekách**, v ČR většina elektráren na Labi a dolní Vltavě. Varianta s vodorovnou osou a generátorem v obtékaném pouzdře se nazývá **turbína přímoproudá (Bulb)**.

<img width="300" alt="Oběžné kolo Kaplanovy turbíny" src="https://upload.wikimedia.org/wikipedia/commons/7/76/Kaplan_turbine_bonneville.jpg" />

*Oběžné kolo Kaplanovy turbíny, elektrárna Bonneville (USA). Foto: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Kaplan_turbine_bonneville.jpg), volné dílo (public domain).*

### Bánkiho turbína

- **Průtočná (příčná) turbína**: oběžné kolo má tvar **válce s mnoha zakřivenými lopatkami** po obvodu. Voda z obdélníkové dýzy protéká kolem **dvakrát** – vstoupí lopatkami dovnitř, projde vnitřkem kola a podruhé předá energii při výstupu.
- Jednoduchá a levná konstrukce, snese i znečištěnou vodu, dobrá účinnost i při malém průtoku.
- Použití: **malé vodní elektrárny** (spády asi 2 až 150 m, malé průtoky).

### Srovnání turbín

| Turbína | Druh | Spád | Průtok | Oběžné kolo | Použití |
|---|---|---|---|---|---|
| **Pelton** | rovnotlaká | velký (100 až 1800 m) | malý | lžíce po obvodu, dýza s jehlou | vysokohorské elektrárny |
| **Francis** | přetlaková | střední (10 až 700 m) | střední | zakřivené lopatky, spirála | akumulační elektrárny, PVE (reverzní) |
| **Kaplan** | přetlaková | malý (2 až 50 m) | velký | lodní šroub s natáčivými lopatkami | průtočné elektrárny na řekách |
| **Bánki** | rovnotlaká (průtočná) | malý až střední | malý | válec s lopatkami, voda protéká 2× | malé vodní elektrárny |

<img width="760" alt="Oblasti použití vodních turbín" src="../files/vodni_turbiny_pouziti.svg" />

## Otázky k opakování

**Na čem závisí výkon vodní elektrárny? Napiš vztah.**

<details>
<summary>Zobrazit odpověď</summary>
<p>P = ρ · g · Q · H · η – na průtoku Q, spádu H a účinnosti η (ρ je hustota vody, g tíhové zrychlení).</p>
</details>

---

**Vypočítej výkon malé vodní elektrárny se spádem 8 m, průtokem 3 m³/s a účinností 80 %.**

<details>
<summary>Zobrazit odpověď</summary>
<p>P = 1000 · 9,81 · 3 · 8 · 0,8 ≈ <b>188 kW</b>.</p>
</details>

---

**Jak se dělí vodní elektrárny a ve kterém pásmu odběrového diagramu pracují?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Průtočné (základní pásmo), akumulační (špičkové a pološpičkové pásmo), přečerpávací (špičkové pásmo, regulace, akumulace) a malé vodní elektrárny (základní pásmo).</p>
</details>

---

**Popiš činnost přečerpávací vodní elektrárny.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Má horní a dolní nádrž a reverzní turbínu s motorgenerátorem. Při přebytku elektřiny čerpá vodu do horní nádrže (motor + čerpadlo), při nedostatku pouští vodu dolů a vyrábí (turbína + alternátor). Účinnost cyklu je asi 75 %.</p>
</details>

---

**Jaký je význam PVE pro elektrizační soustavu, když spotřebují více energie, než vyrobí?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Akumulují energii ve velkém, velmi rychle najíždějí (1 až 2 minuty), regulují výkon a frekvenci, vyrovnávají odběrový diagram (spotřeba v době přebytku, výroba ve špičce) a umožňují start soustavy po blackoutu.</p>
</details>

---

**Uveď naše přečerpávací elektrárny a jejich výkon.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Dlouhé Stráně 650 MW (2 × 325 MW), Dalešice 475 MW, Štěchovice II 45 MW.</p>
</details>

---

**Jaký je rozdíl mezi rovnotlakou a přetlakovou turbínou? Uveď příklady.**

<details>
<summary>Zobrazit odpověď</summary>
<p>U rovnotlaké turbíny se spád přemění na rychlost vody v dýze a kolo se otáčí na vzduchu (Pelton, Bánki). U přetlakové turbíny je kolo zaplavené a tlak vody se mění na pohyb až v oběžném kole (Francis, Kaplan).</p>
</details>

---

**Kterou turbínu použiješ pro elektrárnu na Labi se spádem 5 m a velkým průtokem? Proč?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Kaplanovu turbínu. Je určena pro malé spády a velké průtoky a díky natáčivým lopatkám má vysokou účinnost i při kolísajícím průtoku řeky.</p>
</details>

---

**Proč se v PVE používá Francisova turbína?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Francisova turbína je vhodná pro střední a velké spády, které PVE mají, a dá se konstruovat jako reverzní – pracuje jako turbína i jako čerpadlo.</p>
</details>

### [Zpět na obsah](../README.md)
