<script type="text/javascript" id="MathJax-script" async 
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"> 
</script> 


# Synchronní stroje – alternátor

Synchronní stroj se otáčí **přesně synchronními otáčkami**, tedy stejně rychle jako točivé magnetické pole. Nejčastěji pracuje jako **generátor střídavého proudu – alternátor**. Alternátory vyrábějí téměř veškerou elektrickou energii ve světě: v tepelných, jaderných, vodních i plynových elektrárnách. Jako motor se synchronní stroj používá pro velké pohony a v podobě motoru s permanentními magnety v elektromobilech (viz další kapitola).

## Princip alternátoru

Alternátor je **obrácený** princip točivého pole:

1. **Rotor** je elektromagnet. Jeho **budicí vinutí** napájí **stejnosměrný budicí proud** $$I_b$$, takže rotor má severní a jižní póly. Místo elektromagnetu mohou být na rotoru i **permanentní magnety**.
2. Rotor roztáčí **turbína** (parní, plynová, vodní) nebo spalovací motor.
3. Otáčející se rotor vytváří **točivé magnetické pole**, které protíná vodiče trojfázového vinutí **statoru**.
4. V každé fázi statoru se indukuje sinusové napětí. Protože jsou fáze posunuté o 120°, vznikne **trojfázová soustava napětí**.

Velikost indukovaného napětí je dána stejným vztahem jako u transformátoru:

$$
\large U_i = 4{,}44 \cdot f \cdot N \cdot \Phi \cdot k_v
$$

kde $$k_v$$ je činitel vinutí (zohledňuje, že vodiče jedné fáze jsou rozložené v několika drážkách, obvykle 0,9 až 0,96). Napětí tedy řídíme **budicím proudem** (mění se tok $$\Phi$$).

Frekvence napětí závisí na otáčkách a počtu pólů:

$$
\large \boxed{f = \frac{p \cdot n}{60}}
$$

Aby měla síť frekvenci **50 Hz**, musí se alternátor točit přesně synchronními otáčkami, například 3000 min⁻¹ při 2 pólech nebo 1500 min⁻¹ při 4 pólech.

**Proč je budicí vinutí na rotoru a hlavní vinutí na statoru:** výkonové vinutí s velkými proudy a vysokým napětím (u velkých alternátorů až desítky kV a desítky kA) je nepohyblivé a připojuje se pevnými vodiči. Na rotor se přes kroužky přivádí jen malý budicí výkon (asi 1 % výkonu stroje).

## Konstrukce

- **Stator** je stejný jako u asynchronního motoru: kostra, svazek z plechů a trojfázové vinutí v drážkách.
- **Rotor** nese budicí vinutí nebo permanentní magnety. Podle tvaru rozlišujeme rotor **s vyniklými póly** a **hladký (válcový) rotor**.
- **Buzení** – zdroj stejnosměrného budicího proudu:
  - **budič** – malý stejnosměrný generátor nebo usměrňovač, proud se přivádí přes **kroužky a kartáče**,
  - **bezkartáčové buzení** – na hřídeli je malý alternátor (budič) a **rotující usměrňovač**, takže nejsou potřeba kroužky,
  - **permanentní magnety** – žádné buzení, ale napětí nelze regulovat (malé generátory, větrné elektrárny, motory).
- **Chlazení** – velké alternátory se chladí **vodíkem** (lepší odvod tepla a menší ztráty třením než vzduch) a vinutí statoru **vodou** protékající dutými vodiči.

## Rozdělení alternátorů podle tvaru rotoru

<img width="900" alt="Rotor s vyniklými póly a hladký rotor" src="../files/sm_rotory.svg" />

| | Rotor s vyniklými póly | Hladký (válcový) rotor |
|---|---|---|
| konstrukce | póly s cívkami jsou připevněné na náboji rotoru | budicí vinutí je uloženo v drážkách masivního ocelového válce |
| počet pólů | mnoho (desítky) | 2, u velkých jaderných bloků i 4 |
| otáčky | malé (desítky až stovky min⁻¹) | velké (3000 nebo 1500 min⁻¹) |
| tvar | velký průměr, krátký | malý průměr, dlouhý a štíhlý (kvůli odstředivé síle) |
| pohon | vodní turbína, dieselový motor | parní nebo plynová turbína |
| název | **hydroalternátor** | **turboalternátor** |
| použití | vodní elektrárny, dieselagregáty | tepelné, jaderné a paroplynové elektrárny |

Příklad: vodní turbína se otáčí 125 min⁻¹. Aby alternátor dával 50 Hz, potřebuje $$p = \dfrac{60 \cdot f}{n} = \dfrac{60 \cdot 50}{125} = 24$$ pólových dvojic, tedy **48 pólů**.

Malým příkladem alternátoru je **alternátor v automobilu**. Má **drápkový rotor** (dvě ocelové poloviny s „drápy“ kolem jedné budicí cívky), trojfázové vinutí statoru a **vestavěný usměrňovač** a regulátor napětí, takže dobíjí baterii stejnosměrným napětím asi 14 V.

## Práce alternátoru

### Samostatný (ostrovní) provoz

Alternátor napájí samostatnou síť, například dieselagregát na stavbě nebo záložní zdroj v nemocnici.

- **Frekvenci** určují **otáčky** – regulátor otáček motoru musí udržovat stálé otáčky i při změně zatížení.
- **Napětí** určuje **buzení** – při větším zatížení napětí klesá (úbytek na vnitřní impedanci, reakce kotvy) a regulátor napětí musí zvýšit budicí proud.

### Spolupráce se sítí

Velké alternátory pracují **paralelně** do společné rozvodné sítě. Síť je tak „tvrdá“, že jeden alternátor její napětí ani frekvenci prakticky nezmění.

**Přifázování** – připojení alternátoru k síti. Okamžik sepnutí vypínače musí splnit čtyři podmínky:

1. **stejné napětí** alternátoru a sítě,
2. **stejná frekvence**,
3. **stejný sled fází**,
4. **stejná fáze** – fázory napětí alternátoru a sítě se v okamžiku sepnutí kryjí.

Pokud by podmínky nebyly splněny, tekl by mezi alternátorem a sítí velký vyrovnávací proud a na hřídel by působil ráz, který může stroj poškodit. Ke kontrole slouží **synchronoskop** nebo automatický **synchronizátor**, ve škole **fázovací žárovky**.

Po přifázování se alternátor otáčí synchronně se sítí a jeho otáčky už nelze změnit. Výkon se řídí takto:

- **Činný výkon** $$P$$ řídíme **pohonem** (přívodem páry nebo vody do turbíny). Větší moment turbíny pootočí rotor o něco dopředu vůči točivému poli sítě – zvětší se **zatěžovací úhel** $$\beta$$ – a alternátor dodává víc činného výkonu.
- **Jalový výkon** $$Q$$ řídíme **buzením**:
  - **přebuzený** alternátor (velký budicí proud) **dodává do sítě jalový (induktivní) výkon** – chová se jako kondenzátor; tak alternátory pracují běžně, protože spotřebiče (motory, transformátory) jalový induktivní výkon odebírají,
  - **podbuzený** alternátor (malý budicí proud) **odebírá jalový výkon** ze sítě – chová se jako tlumivka; využívá se v noci při malém zatížení, kdy dlouhá vedení vysokého napětí jalový výkon naopak vyrábějí.

### V-křivky

Závislost proudu statoru na budicím proudu při stálém činném výkonu tvoří křivky tvaru písmene V:

<img width="860" alt="V-křivky synchronního stroje" src="../files/sm_v_krivky.svg" />

V minimu každé křivky dodává stroj jen činný výkon a má **účiník cos φ = 1**. Vlevo od minima je stroj podbuzený, vpravo přebuzený; v obou případech teče statorem navíc jalový proud.

## Otázky k opakování

**Vysvětli princip vzniku trojfázového napětí v alternátoru.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Rotor buzený stejnosměrným proudem je elektromagnet. Turbína ho roztáčí a jeho magnetické pole se otáčí spolu s ním. Pole protíná vodiče tří fází statoru posunutých o 120° a indukuje v nich sinusová napětí posunutá o 120°, tedy trojfázovou soustavu.</p>
</details>

---

**Proč je u alternátoru budicí vinutí na rotoru a výkonové vinutí na statoru?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Výkonové vinutí přenáší velké proudy při vysokém napětí; na statoru je nepohyblivé a připojuje se pevnými vodiči. Na rotor se přes kroužky přivádí jen malý budicí výkon (asi 1 %), což je technicky mnohem jednodušší.</p>
</details>

---

**Jakými otáčkami se musí točit osmipólový alternátor, aby dával 50 Hz?**

<details>
<summary>Zobrazit odpověď</summary>
<p>p = 4, n = 60 · f / p = 60 · 50 / 4 = <b>750 min⁻¹</b>.</p>
</details>

---

**Porovnej turboalternátor a hydroalternátor.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Turboalternátor má hladký válcový rotor, obvykle 2 póly a 3000 min⁻¹, je dlouhý a štíhlý a pohání ho parní nebo plynová turbína (tepelné a jaderné elektrárny). Hydroalternátor má rotor s vyniklými póly, mnoho pólů a malé otáčky, má velký průměr a pohání ho vodní turbína.</p>
</details>

---

**Proč má turboalternátor hladký rotor malého průměru?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Při 3000 min⁻¹ působí na rotor obrovská odstředivá síla, která roste s průměrem. Vyniklé póly by se utrhly, proto je budicí vinutí uloženo v drážkách masivního válce a rotor má malý průměr a velkou délku.</p>
</details>

---

**Jaké podmínky musí být splněny při přifázování alternátoru k síti?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Stejné napětí, stejná frekvence, stejný sled fází a stejná fáze (fázory napětí alternátoru a sítě se v okamžiku sepnutí kryjí).</p>
</details>

---

**Čím se řídí činný a čím jalový výkon alternátoru připojeného k síti?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Činný výkon se řídí pohonem – přívodem páry nebo vody do turbíny (mění se zatěžovací úhel). Jalový výkon se řídí budicím proudem.</p>
</details>

---

**Co znamená, že alternátor je přebuzený? Proč tak alternátory obvykle pracují?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Přebuzený alternátor má velký budicí proud a dodává do sítě jalový induktivní výkon, chová se jako kondenzátor. Spotřebiče v síti (motory, transformátory, tlumivky) jalový induktivní výkon odebírají, takže ho alternátory musí dodávat.</p>
</details>

---

**Co vyjadřují V-křivky synchronního stroje?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Závislost proudu statoru na budicím proudu při stálém činném výkonu. V minimu je cos φ = 1, vlevo je stroj podbuzený (odebírá jalový výkon), vpravo přebuzený (dodává jalový výkon).</p>
</details>

---

**Jak se v ostrovním provozu (dieselagregát) udržuje stálá frekvence a stálé napětí?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Frekvenci udržuje regulátor otáček motoru (f = p · n / 60). Napětí udržuje regulátor buzení, který při větším zatížení zvětší budicí proud.</p>
</details>

### [Zpět na obsah](../README.md)
