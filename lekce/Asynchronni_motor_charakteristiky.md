<script type="text/javascript" id="MathJax-script" async 
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"> 
</script> 


# Asynchronní motor – momentová charakteristika

**Momentová charakteristika** je závislost momentu motoru na otáčkách, $$M = f(n)$$, případně na skluzu, $$M = f(s)$$, při stálém napětí a frekvenci. Je to nejdůležitější charakteristika motoru: ukazuje, jestli se motor se zátěží **rozběhne**, při jakých otáčkách bude **pracovat** a jak velké **přetížení** vydrží.

## Průběh momentové charakteristiky

<img width="900" alt="Momentová charakteristika asynchronního motoru" src="../files/am_momentova_charakteristika.svg" />

Charakteristiku čteme od rozběhu ($$n = 0$$, $$s = 1$$) k synchronním otáčkám ($$n = n_s$$, $$s = 0$$):

- **Záběrný moment $$M_z$$** – moment při stojícím rotoru. Musí být **větší než zátěžný moment**, jinak se motor nerozběhne. Bývá 1,5 až 2,5násobek jmenovitého momentu.
- **Zvratný (maximální) moment $$M_{max}$$** – největší moment, který motor může vyvinout. Bývá 2 až 3násobek jmenovitého momentu. Skluz, při kterém nastává, se nazývá **zvratný skluz** $$s_k$$ (typicky 10 až 30 %).
- **Jmenovitý moment $$M_n$$** – moment při jmenovitém výkonu a jmenovitých otáčkách. Pracovní bod leží blízko synchronních otáček, skluz je jen několik procent.
- **Při synchronních otáčkách** je moment **nulový** (viz kapitola o principu).

Poměr $$M_{max}/M_n$$ se nazývá **přetížitelnost** motoru. Motor s přetížitelností 2,5 vydrží krátkodobé zvýšení zátěže na 2,5násobek, aniž by se zastavil.

### Proč má charakteristika tento tvar

Moment motoru je úměrný součinu magnetického toku, proudu rotoru a jeho **činné složky**: $$M \sim \Phi \cdot I_2 \cdot \cos\psi_2$$.

- **Při malém skluzu** (pracovní oblast) má rotor malou frekvenci, převládá jeho **odpor** a proud je téměř ve fázi s napětím. Proud i moment rostou se skluzem **téměř přímo úměrně** – charakteristika je strmá, téměř přímka.
- **Při velkém skluzu** (rozběh) má rotor vysokou frekvenci a převládá **rozptylová reaktance** $$X_{\sigma 2} = s \cdot X_{\sigma 20}$$. Proud je velký, ale **zpožděný**, jeho činná složka je malá, a moment proto klesá.

### Stabilní a nestabilní oblast

V **pracovním bodě** se moment motoru rovná zátěžnému momentu ($$M = M_{zát}$$) a otáčky jsou ustálené. Pokud je moment motoru větší než zátěžný, motor **zrychluje**; pokud je menší, **zpomaluje**.

- **Stabilní oblast** (od zvratu k synchronním otáčkám): když se zátěž zvětší, motor zpomalí, skluz vzroste a **moment motoru se zvětší**, takže se ustálí v novém pracovním bodě. Otáčky se se zátěží mění jen málo, charakteristika je **tvrdá**.
- **Nestabilní oblast** (od rozběhu ke zvratu): když motor zpomalí, jeho moment se ještě **zmenší**, motor dál zpomaluje a zastaví se. Motor touto oblastí jen projíždí při rozběhu.

Pokud zátěžný moment překročí zvratný moment, motor se **překlopí** přes zvrat a zastaví. Pak odebírá záběrový proud a bez ochrany by se spálil.

## Proudová charakteristika a záběrový proud

Proud statoru je největší při rozběhu a s rostoucími otáčkami klesá. **Záběrový proud** $$I_z$$ bývá **5 až 8 $$I_n$$**. Velký záběrový proud:

- způsobuje **pokles napětí** v síti, který ruší ostatní spotřebiče (blikání světel),
- zahřívá vinutí; motor nesmí rozbíhat příliš často,
- vyžaduje jističe a pojistky s charakteristikou odolnou proti rozběhovému proudu (jistič s charakteristikou C nebo D, motorový spouštěč).

Pozor na rozdíl: velký záběrový **proud** neznamená velký záběrný **moment**. Při rozběhu je proud zpožděný a jen malá část z něj vytváří moment.

## Vliv napětí

Moment asynchronního motoru je úměrný **druhé mocnině napětí**:

$$
\large M \sim U^2
$$

Při poklesu napětí o 10 % klesne moment přibližně na $$0{,}9^2 = 0{,}81$$, tedy o 19 %. Při rozběhu v hvězdě, kdy je na vinutí $$1/\sqrt{3}$$ napětí, klesne moment na **třetinu**. Motor při podpětí také víc zpomalí, odebírá větší proud a přehřívá se.

## Vliv odporu rotoru a tvaru rotorové drážky

Odpor rotoru **nemění velikost zvratného momentu**, ale posouvá zvrat k větším skluzům:

- **malý odpor rotoru**: malý skluz za chodu, vysoká účinnost, ale **malý záběrný moment** a velký záběrový proud,
- **velký odpor rotoru**: velký záběrný moment, menší záběrový proud, ale za chodu větší skluz a ztráty v rotoru.

Ideální by byl rotor, který má **velký odpor při rozběhu a malý za chodu**. Toho se u motorů nakrátko dosahuje **tvarem rotorové drážky**, u kroužkových motorů **spouštěcími odpory**.

<img width="900" alt="Tvary rotorových drážek" src="../files/am_rotorove_drazky.svg" />

**Vytlačení proudu (skinefekt).** Při rozběhu má proud v rotoru frekvenci 50 Hz. Část tyče hluboko v drážce je obklopená železem a má velkou rozptylovou reaktanci, proto se proud **vytlačí k povrchu rotoru**. Proud teče jen malou částí průřezu tyče a její **odpor je velký**. Za chodu je frekvence v rotoru jen několik hertzů, proud se rozloží po celém průřezu a odpor je malý.

- **Kruhová nebo oválná drážka** – malé motory, vytlačení proudu se téměř neuplatní.
- **Hluboká (vysoká, úzká) drážka** – výrazné vytlačení proudu, větší záběrný moment a menší záběrový proud.
- **Dvojitá klec** – vnější klec má malý průřez z materiálu s větším odporem (mosaz, bronz) a pracuje hlavně při rozběhu. Vnitřní klec z mědi má malý odpor a velkou rozptylovou reaktanci a pracuje za chodu. Používá se pro těžké rozběhy.

## Simulace

<iframe
  src="https://tomaschovanec.github.io/ELZ/files/momentova_charakteristika_applet.html"
  width="100%" height="760"
  style="border:0; max-width:900px;"
  loading="lazy"
  title="Simulace momentové charakteristiky">
</iframe>

V simulaci si vyzkoušejte:

- zvětšit **zátěžný moment** nad zvratný moment a sledovat, co se stane s pracovním bodem,
- snížit **napětí** na 58 % (rozběh v hvězdě) a porovnat záběrný moment,
- zvětšit **odpor rotoru** a sledovat posun zvratu, záběrný moment a skluz v pracovním bodě,
- zapnout **hlubokou drážku**,
- přepnout na **ventilátorovou zátěž**, která se rozbíhá snadno, protože při malých otáčkách má malý moment.

## Otázky k opakování

**Co je momentová charakteristika a jaké jsou její význačné body?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Závislost momentu motoru na otáčkách (nebo skluzu). Význačné body: záběrný moment M<sub>z</sub> (n = 0), zvratný (maximální) moment M<sub>max</sub> při zvratném skluzu s<sub>k</sub>, jmenovitý moment M<sub>n</sub> v pracovním bodě a nulový moment při synchronních otáčkách.</p>
</details>

---

**Jakou podmínku musí splnit záběrný moment, aby se motor rozběhl?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Záběrný moment musí být větší než zátěžný moment při nulových otáčkách. Moment motoru musí být větší než zátěžný moment i po celou dobu rozběhu.</p>
</details>

---

**Proč je pracovní oblast mezi zvratem a synchronními otáčkami stabilní?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Když se zvětší zátěž, motor zpomalí, skluz vzroste a moment motoru se zvětší. Motor se tak sám ustálí v novém pracovním bodě s jen o málo menšími otáčkami.</p>
</details>

---

**Co se stane, když zátěžný moment překročí zvratný moment?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Motor se překlopí do nestabilní oblasti a zastaví se. Stojící motor odebírá záběrový proud (5 až 8 Iₙ) a bez ochrany se rychle přehřeje.</p>
</details>

---

**Proč je při rozběhu proud velký, ale moment poměrně malý?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Při rozběhu má proud v rotoru frekvenci 50 Hz a převládá rozptylová reaktance rotoru. Proud je velký, ale silně zpožděný, takže jeho činná složka, která vytváří moment, je malá.</p>
</details>

---

**Jak se změní moment motoru, když napětí klesne na 80 % jmenovité hodnoty?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Moment je úměrný druhé mocnině napětí: 0,8² = 0,64. Moment klesne na <b>64 %</b>.</p>
</details>

---

**Motor má jmenovitý moment 20 N·m a přetížitelnost 2,4. Jaký je jeho zvratný moment?**

<details>
<summary>Zobrazit odpověď</summary>
<p>M<sub>max</sub> = 2,4 · 20 = <b>48 N·m</b>.</p>
</details>

---

**Jak ovlivní zvětšení odporu rotoru momentovou charakteristiku?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Velikost zvratného momentu se nezmění, ale zvrat se posune k větším skluzům (menším otáčkám). Záběrný moment se zvětší a záběrový proud zmenší. Za chodu je ale skluz větší a ztráty v rotoru vyšší.</p>
</details>

---

**Vysvětli, proč hluboká drážka zlepšuje rozběh motoru.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Při rozběhu má proud v rotoru vysokou frekvenci a vytlačí se k povrchu tyče (skinefekt). Teče jen malou částí průřezu, odpor tyče je velký a motor má větší záběrný moment a menší záběrový proud. Za chodu je frekvence v rotoru malá, proud teče celým průřezem a odpor je malý, takže motor má malý skluz a dobrou účinnost.</p>
</details>

---

**Jak funguje motor s dvojitou klecí?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Vnější klec má velký odpor a malou reaktanci, vnitřní klec malý odpor a velkou reaktanci. Při rozběhu (vysoká frekvence v rotoru) teče proud hlavně vnější klecí a motor má velký záběrný moment. Za chodu (nízká frekvence) teče proud hlavně vnitřní klecí s malým odporem.</p>
</details>

### [Zpět na obsah](../README.md)
