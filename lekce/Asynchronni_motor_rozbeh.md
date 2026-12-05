<script type="text/javascript" id="MathJax-script" async 
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"> 
</script> 


# Asynchronní motor – rozběh, řízení otáček a brzdění

Při přímém připojení k síti odebírá asynchronní motor **záběrový proud 5 až 8 $$I_n$$**. U malých motorů to nevadí, u větších by velký proud způsoboval poklesy napětí v síti a namáhal by jističe, vedení i mechanické části poháněného stroje. Proto se pro větší motory používají **způsoby rozběhu**, které proud omezují. Současně potřebujeme otáčky motoru **řídit**, motor **reverzovat** a **brzdit**.

## Způsoby rozběhu

| Způsob rozběhu | Záběrový proud | Záběrný moment | Použití |
|---|---|---|---|
| přímé připojení | 5 až 8 $$I_n$$ (100 %) | 100 % | malé motory, obvykle do 4 až 5,5 kW (podle distributora a sítě) |
| přepínač hvězda–trojúhelník | 1/3 | 1/3 | lehký rozběh (ventilátory, čerpadla, obráběcí stroje naprázdno) |
| softstartér | plynule nastavitelný, typicky 2 až 4 $$I_n$$ | klesá s druhou mocninou napětí | čerpadla, ventilátory, dopravníky, plynulý rozběh |
| frekvenční měnič | do 1,5 $$I_n$$ | až 150 % $$M_n$$ od nulových otáček | regulované pohony, těžký rozběh |
| rotorový spouštěč (kroužkový motor) | nastavitelný | lze dosáhnout $$M_{max}$$ | velké motory s těžkým rozběhem (jeřáby, mlýny) |

### Přímé připojení

Motor se připojí na plné napětí jističem nebo stykačem. Je to nejjednodušší a nejlevnější způsob a motor má **největší záběrný moment**. Nevýhodou je velký záběrový proud. Pro malé motory je to nejběžnější způsob rozběhu.

### Přepínač hvězda–trojúhelník (Y/D)

Motor, který **pracuje v trojúhelníku**, se rozbíhá zapojený **do hvězdy** a po rozběhu se přepne do trojúhelníku. Lze tak rozbíhat jen motor, jehož vinutí je navrženo na sdružené napětí sítě, tedy se štítkem **Δ 400 V / Y 690 V**.

**Proč klesne proud na třetinu:**

- V **trojúhelníku** je na vinutí napětí $$U$$, fázový proud je $$I_f = U/Z$$ a proud v přívodu $$I_D = \sqrt{3} \cdot U/Z$$.
- Ve **hvězdě** je na vinutí napětí $$U/\sqrt{3}$$ a proud v přívodu je stejný jako ve vinutí: $$I_Y = \dfrac{U}{\sqrt{3} \cdot Z}$$.

$$
\large \frac{I_Y}{I_D} = \frac{U / (\sqrt{3} \cdot Z)}{\sqrt{3} \cdot U / Z} = \frac{1}{3}
$$

Moment je úměrný druhé mocnině napětí na vinutí, $$(1/\sqrt{3})^2 = 1/3$$, takže **i moment klesne na třetinu**.

<img width="900" alt="Momentová charakteristika při rozběhu hvězda–trojúhelník" src="../files/am_hvezda_trojuhelnik_moment.svg" />

**Zapojení přepínače se stykači:**

<img width="900" alt="Stykačový přepínač hvězda–trojúhelník" src="../files/am_hvezda_trojuhelnik_schema.svg" />

Princip funkce:

1. Po zapnutí sepnou **KM1** (hlavní stykač, připojí začátky vinutí U1, V1, W1 na síť) a **KM2** (spojí konce U2, V2, W2 do uzlu). Motor se rozbíhá **v hvězdě**.
2. Po nastaveném čase (časové relé, obvykle 3 až 10 s), kdy motor dosáhne téměř jmenovitých otáček, **KM2 vypne**.
3. Po krátké prodlevě (desítky milisekund, aby zhasl oblouk na kontaktech KM2) **sepne KM3**. Ten připojí konce vinutí k síti tak, že vznikne **trojúhelník**: W2 k L1, U2 k L2, V2 k L3. Motor pracuje v trojúhelníku.
4. KM2 a KM3 jsou **vzájemně blokované** (mechanicky i pomocnými kontakty). Kdyby sepnuly současně, vznikl by zkrat mezi fázemi.

Tepelné relé F je zapojené v přívodu k začátkům vinutí, takže měří **fázový proud vinutí**. Nastavuje se proto na $$I_n / \sqrt{3} \approx 0{,}58 \cdot I_n$$.

Nevýhody: moment při rozběhu je jen třetinový, takže Y/D se nehodí pro těžký rozběh. Při přepnutí vznikne **proudový ráz**, protože motor je na okamžik odpojen a znovu připojen.

### Softstartér

Softstartér plynule zvyšuje napětí na motoru pomocí **tyristorů** (fázové řízení, podobně jako stmívač). Proud i moment rostou postupně, rozběh je plynulý a bez rázů. Umí také **plynulý doběh**, který u čerpadel zabraňuje vodnímu rázu. Po rozběhu se tyristory obvykle přemostí stykačem. Softstartér **nemění frekvenci**, takže neumí řídit otáčky.

Tyristor v každé půlperiodě sepne až se zpožděním o **úhel sepnutí α** a část sinusovky „ořízne“. Na začátku rozběhu je α velký a na motor se dostane jen malá část napětí. Během rozběhu se α zmenšuje, až motor dostane plné napětí sítě.

<img width="980" alt="Fázové řízení napětí softstartérem při rozběhu" src="../files/softstarter_prubeh.svg" />

### Frekvenční měnič

Frekvenční měnič mění **frekvenci i napětí** napájení motoru. Motor se rozbíhá od nízké frekvence, a proto má **malý proud a přitom plný moment**. Měnič je dnes nejběžnějším způsobem rozběhu i řízení otáček (viz dále).

### Rozběh kroužkového motoru

Do obvodu rotoru se přes kroužky zařadí **spouštěcí odpory**. Zvětší se odpor rotoru, záběrový proud se zmenší a záběrný moment zvětší (viz kapitola o momentové charakteristice). Během rozběhu se odpory postupně vyřazují, až se kroužky spojí nakrátko.

**Co kdyby se odpory po rozběhu nevyřadily?** Motor by běžel dál, ale:

- **otáčky by byly nižší** – s větším odporem rotoru roste skluz, momentová charakteristika je „měkčí“ a otáčky víc klesají se zatížením,
- **účinnost by byla špatná** – ve spouštěcích odporech se trvale ztrácí výkon úměrný skluzu (ztráty v rotorovém obvodu jsou s · P<sub>δ</sub>, kde P<sub>δ</sub> je výkon přenášený ze statoru do rotoru); např. při skluzu 20 % se pětina tohoto výkonu mění v odporech na teplo,
- **spouštěcí odpory by se přehřály** – jsou dimenzované jen na krátkodobý provoz během rozběhu, při trvalém zatížení by se mohly spálit.

Dříve se toho záměrně využívalo k **řízení otáček** (regulační odpory u jeřábů), za cenu velkých ztrát. Dnes se otáčky řídí frekvenčním měničem.

## Řízení otáček

Ze vztahu pro otáčky asynchronního motoru plynou tři možnosti, jak otáčky měnit:

$$
\large n = n_s \cdot (1 - s) = \frac{60 \cdot f}{p} \cdot (1 - s)
$$

### Změnou frekvence – frekvenční měnič

Nejpoužívanější a nejhospodárnější způsob. Měnič má tři hlavní části:

<img width="900" alt="Blokové schéma frekvenčního měniče a závislost U/f" src="../files/am_frekvencni_menic.svg" />

1. **Usměrňovač** usměrní střídavé napětí sítě.
2. **Stejnosměrný meziobvod** s kondenzátory napětí vyhladí.
3. **Střídač** z tranzistorů IGBT vytvoří **pulzně šířkovou modulací (PWM)** trojfázové napětí s nastavitelnou frekvencí a velikostí.

Aby magnetický tok motoru zůstal stálý, musí měnič se snižováním frekvence snižovat i napětí, tedy udržovat **poměr U/f stálý** (podle $$U \approx 4{,}44 \cdot f \cdot N \cdot \Phi$$ jako u transformátoru). Nad 50 Hz už měnič napětí zvýšit nemůže a motor pracuje s **oslabeným tokem** (odbuzováním) a menším momentem.

Výhody: plynulé řízení otáček, rozběh s malým proudem, úspora energie u čerpadel a ventilátorů, brzdění, reverzace bez stykačů. Nevýhody: cena, rušení (vyšší harmonické), namáhání izolace motoru strmými pulzy a horší chlazení vlastním ventilátorem při nízkých otáčkách.

### Změnou počtu pólů – pólově přepínatelné motory

Vinutí statoru lze přepínat tak, aby vytvářelo různý počet pólů. Otáčky se mění **skokově**, například 1500/3000 min⁻¹. Nejčastější je **Dahlanderovo zapojení**, kde se přepínáním jednoho vinutí mění počet pólů v poměru 2 : 1. Použití: ventilátory, výtahy (starší), obráběcí stroje, míchačky.

### Změnou skluzu

Skluz lze zvětšit **snížením napětí** nebo u kroužkových motorů **odporem v rotoru**. Otáčky se tak dají snížit jen o málo a za cenu **velkých ztrát v rotoru** ($$\Delta P_{Cu2} = s \cdot P_\delta$$). Dnes se tento způsob téměř nepoužívá.

## Reverzace

Směr otáčení změníme **prohozením dvou fází** přívodu. Reverzační stykačová kombinace má dva stykače: jeden připojuje motor se sledem fází L1, L2, L3, druhý s prohozenými fázemi L1 a L3. Stykače musí být **vzájemně blokované**, aby nesepnuly současně. Frekvenční měnič mění směr otáčení elektronicky.

## Brzdění

- **Generátorické (rekuperační) brzdění**: motor poháněný zátěží nad synchronní otáčky pracuje jako **generátor** a vrací energii do sítě. Nastává např. při spouštění břemene jeřábem nebo s měničem, který sníží frekvenci rychleji, než motor doběhne. Měnič energii maří v **brzdném odporu** nebo ji vrací do sítě.
- **Brzdění protiproudem**: za chodu se prohodí dvě fáze. Pole se začne točit opačně a motor prudce brzdí. Je nutné motor **včas odpojit**, jinak se rozběhne opačným směrem. Brzdění je velmi účinné, ale motor se silně zahřívá.
- **Dynamické brzdění stejnosměrným proudem**: motor se odpojí od sítě a do vinutí statoru se přivede stejnosměrný proud. Vznikne **stojící** magnetické pole, které v otáčejícím se rotoru indukuje proudy, a ty rotor brzdí. Používá se u pil, brusek a obráběcích strojů.
- **Mechanická brzda**: elektromagnetická brzda na hřídeli (brzdový motor), která drží rotor při výpadku napájení. Používá se u zdvihadel a výtahů.

## Otázky k opakování

**Proč se větší asynchronní motory nerozbíhají přímým připojením?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Záběrový proud je 5 až 8 Iₙ. U velkých motorů by způsobil velký pokles napětí v síti, namáhal by jističe a vedení a ráz momentu by namáhal mechanické části poháněného stroje.</p>
</details>

---

**Jak se změní záběrový proud a záběrný moment při rozběhu hvězda–trojúhelník? Odvoď.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Ve hvězdě je na vinutí napětí U/√3 místo U. Proud vinutím klesne √3×, a protože v trojúhelníku je proud v přívodu √3× větší než ve vinutí, klesne proud v přívodu celkem 3×. Moment je úměrný druhé mocnině napětí: (1/√3)² = 1/3. Proud i moment klesnou na třetinu.</p>
</details>

---

**Jaký motor lze rozbíhat přepínačem Y/D na síti 3 × 400 V?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Motor, který na této síti pracuje v trojúhelníku, tedy se štítkem Δ 400 V / Y 690 V. Motor se štítkem Δ 230 V / Y 400 V pracuje v hvězdě a do trojúhelníku ho přepnout nelze.</p>
</details>

---

**Popiš funkci stykačového přepínače hvězda–trojúhelník podle schématu.**

<details>
<summary>Zobrazit odpověď</summary>
<p>KM1 připojí začátky vinutí U1, V1, W1 na síť, KM2 současně spojí konce U2, V2, W2 do uzlu a motor se rozbíhá ve hvězdě. Po nastaveném čase časové relé vypne KM2 a s malou prodlevou sepne KM3, který připojí konce vinutí na síť (W2–L1, U2–L2, V2–L3) a vznikne trojúhelník. KM2 a KM3 jsou vzájemně blokované, aby nevznikl zkrat.</p>
</details>

---

**Proč se Y/D nehodí pro motor, který se rozbíhá s plným zatížením (např. dopravník plný materiálu)?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Záběrný moment ve hvězdě je jen třetinový. Pokud je zátěžný moment větší, motor se ve hvězdě nerozběhne nebo dosáhne jen nízkých otáček a po přepnutí vznikne velký proudový ráz.</p>
</details>

---

**Na jakou hodnotu nastavíš tepelné relé u motoru s Iₙ = 26 A rozbíhaného přepínačem Y/D, je-li relé ve vinutí motoru?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Relé měří fázový proud vinutí: I = Iₙ / √3 = 26 / 1,73 ≈ <b>15 A</b>.</p>
</details>

---

**Jaký je rozdíl mezi softstartérem a frekvenčním měničem?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Softstartér mění jen napětí (tyristory, fázové řízení), frekvence zůstává 50 Hz. Umí plynulý rozběh a doběh, ale neumí řídit otáčky a moment při rozběhu klesá. Frekvenční měnič mění frekvenci i napětí, řídí otáčky v celém rozsahu a rozbíhá motor s plným momentem a malým proudem.</p>
</details>

---

**Proč musí frekvenční měnič při snižování frekvence snižovat i napětí?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Magnetický tok je úměrný poměru U/f. Kdyby se při nižší frekvenci napětí nesnížilo, tok by vzrostl, magnetický obvod by se přesytil a motor by odebíral velký magnetizační proud.</p>
</details>

---

**Jakými způsoby lze měnit otáčky asynchronního motoru?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Změnou frekvence (frekvenční měnič, plynule), změnou počtu pólů (pólově přepínatelné motory, skokově) a změnou skluzu (snížení napětí nebo odpor v rotoru, s velkými ztrátami).</p>
</details>

---

**Popiš brzdění protiproudem a stejnosměrným proudem.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Protiproud: za chodu se prohodí dvě fáze, pole se točí opačně a motor prudce brzdí; při zastavení se musí odpojit, jinak se rozběhne opačně. Stejnosměrný proud: motor se odpojí od sítě a do statoru se přivede stejnosměrný proud, vznikne stojící pole, které indukuje v otáčejícím se rotoru proudy a ty ho brzdí.</p>
</details>

### [Zpět na obsah](../README.md)
