<script type="text/javascript" id="MathJax-script" async 
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"> 
</script> 


# Asynchronní motor – konstrukce a princip

Asynchronní (indukční) motor je **nejrozšířenější elektrický motor**. Je jednoduchý, levný, spolehlivý a téměř nepotřebuje údržbu, protože u nejběžnějšího provedení nemá rotor žádné elektrické přívody, kartáče ani komutátor. Pohání čerpadla, ventilátory, kompresory, dopravníky, obráběcí stroje, výtahy i pračky.

Název **asynchronní** znamená, že se rotor **netočí synchronně** s točivým polem, ale vždy o něco pomaleji. Název **indukční** vystihuje, že proud do rotoru se nepřivádí, ale **indukuje** se v něm.

## Konstrukce

### Stator

Stator je stejný u všech asynchronních motorů: kostra, **statorový svazek z plechů** a v jeho drážkách **trojfázové vinutí**, které vytváří točivé magnetické pole (viz kapitola Točivé magnetické pole). Začátky a konce tří fází jsou vyvedené na **svorkovnici**.

### Rotor

Rotor tvoří **svazek plechů** nalisovaný na hřídeli, v jehož drážkách je rotorové vinutí. Podle provedení vinutí rozlišujeme dva druhy motorů:

<img width="900" alt="Klecový a kroužkový rotor" src="../files/am_rotory.svg" />

**Rotor nakrátko (klecový, kotva nakrátko)**

- Vinutí tvoří **tyče** z hliníku (u větších motorů z mědi), které jsou na obou koncích spojené **kruhy nakrátko**. Celek připomíná klec pro veverku (anglicky *squirrel cage*).
- U menších motorů se klec vyrábí **odléváním hliníku** přímo do drážek rotorového svazku, kruhy nakrátko mají často odlitá i lopatky ventilátoru.
- Tyče jsou mírně **zešikmené**: motor tak běží tišeji a jeho moment je rovnoměrnější.
- Výhody: jednoduchost, odolnost, žádné opotřebení. Nevýhoda: při přímém připojení velký záběrový proud a omezené možnosti ovlivnit rozběh.

**Vinutý (kroužkový) rotor**

- V drážkách je **trojfázové vinutí** podobné statorovému, zapojené do hvězdy.
- Konce vinutí jsou vyvedené na **tři kroužky** na hřídeli, po kterých kloužou **kartáče**. Přes ně se k rotoru připojují **spouštěcí odpory**.
- Zařazením odporů do rotoru se **zmenší záběrový proud a zvětší záběrný moment**. Po rozběhu se odpory vyřadí a kroužky se spojí nakrátko.
- Používá se u velkých motorů s těžkým rozběhem (jeřáby, drtiče, mlýny). Dnes ho většinou nahrazuje motor nakrátko s frekvenčním měničem.

<img width="640" alt="Kroužky a kartáče elektromotoru" src="https://upload.wikimedia.org/wikipedia/commons/d/da/Schleifringeinheit.jpg" />

*Kroužky na hřídeli a kartáče přitlačované pružinami. Foto: WWSS1, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Schleifringeinheit.jpg), licence [CC BY-SA 3.0 DE](https://creativecommons.org/licenses/by-sa/3.0/de/).*

### Svorkovnice a zapojení vinutí

Trojfázový motor má na svorkovnici **6 svorek**: začátky vinutí **U1, V1, W1** a konce **U2, V2, W2**. Konce jsou na svorkovnici **posunuté o jednu pozici** (W2, U2, V2), takže obě zapojení se dají udělat **třemi stejnými propojkami**:

<img width="850" alt="Zapojení svorkovnice do hvězdy a do trojúhelníku" src="../files/am_svorkovnice.svg" />

- **Hvězda (Y)**: propojky spojí všechny tři konce do uzlu. Na každém vinutí je **fázové napětí** 230 V.
- **Trojúhelník (D)**: propojky spojí konec jedné fáze se začátkem další. Na každém vinutí je **sdružené napětí** 400 V.

Zapojení volíme podle štítku a podle napětí sítě. Motor se štítkem **Δ 230 V / Y 400 V** zapojíme na naši síť 3 × 400 V **do hvězdy**. Motor se štítkem **Δ 400 V / Y 690 V** zapojíme na naši síť **do trojúhelníku**, a takový motor lze rozbíhat přepínačem hvězda–trojúhelník (viz kapitola o rozběhu).

## Princip činnosti

1. Trojfázové vinutí statoru vytvoří **točivé magnetické pole**, které se otáčí synchronními otáčkami $$n_s$$.
2. Pole **protíná tyče rotoru** a indukuje v nich napětí (generátorový princip, $$u = B \cdot l \cdot v$$).
3. Tyče jsou spojené kruhy nakrátko, takže indukovaným napětím vznikne v rotoru **proud**.
4. Na tyče s proudem v magnetickém poli působí **síla** (motorový princip, $$F = B \cdot I \cdot l$$). Síly na všech tyčích vytvoří **moment**, který roztáčí rotor **ve směru otáčení pole**.

Podle Lenzova zákona se indukovaný proud snaží zmenšit příčinu svého vzniku, tedy **pohyb pole vůči rotoru**. Rotor proto pole „dohání“.

### Proč se rotor netočí synchronně

Kdyby se rotor točil stejně rychle jako pole, pole by se vůči tyčím rotoru **nepohybovalo**. Tyče by nebyly protínány, neindukovalo by se v nich napětí, netekl by proud a motor by neměl **žádný moment**. Moment vzniká jen tehdy, když se rotor otáčí pomaleji než pole. Asynchronní motor proto vždy pracuje s **otáčkami menšími než synchronní**.

## Skluz

Rozdíl mezi otáčkami pole a rotoru vyjadřuje **skluz**:

$$
\large \boxed{s = \frac{n_s - n}{n_s}}
\qquad\text{nebo v procentech}\qquad
s = \frac{n_s - n}{n_s} \cdot 100\ \%
$$

kde $$n_s$$ jsou synchronní otáčky a $$n$$ skutečné otáčky rotoru. Odtud otáčky rotoru:

$$
\large n = n_s \cdot (1 - s)
$$

| Stav motoru | Otáčky | Skluz |
|---|---|---|
| rotor stojí (okamžik rozběhu) | $$n = 0$$ | $$s = 1$$ (100 %) |
| jmenovité zatížení | $$n = n_n$$ | $$s_n$$ = 2 až 6 % (velké motory méně, malé více) |
| chod naprázdno | $$n \approx n_s$$ | $$s \approx 0$$ (desetiny procenta) |
| synchronní otáčky (nedosažitelné motorem) | $$n = n_s$$ | $$s = 0$$, moment je nulový |
| stroj poháněný nad synchronní otáčky | $$n > n_s$$ | $$s < 0$$, stroj pracuje jako **generátor** |
| rotor poháněný proti směru pole | $$n < 0$$ | $$s > 1$$, stroj **brzdí** (protiproud) |

Příklad: čtyřpólový motor má na štítku 1440 min⁻¹. Synchronní otáčky jsou 1500 min⁻¹, takže skluz je $$s = (1500 - 1440)/1500 = 0{,}04 = 4\ \%$$.

### Frekvence proudu v rotoru

Pole protíná tyče rotoru jen **rozdílovou rychlostí** $$n_s - n$$. Frekvence napětí a proudu indukovaného v rotoru proto závisí na skluzu:

$$
\large f_2 = s \cdot f_1
$$

Při rozběhu ($$s = 1$$) má proud v rotoru stejnou frekvenci jako síť, 50 Hz. Při jmenovitém chodu je frekvence v rotoru jen 1 až 3 Hz. Proto v rotorovém svazku vznikají jen malé ztráty v železe.

## Asynchronní motor jako transformátor

Asynchronní motor si můžeme představit jako **transformátor s otočným sekundárem**: stator je primár, rotor je sekundár spojený nakrátko a oba spojuje magnetický tok přes vzduchovou mezeru.

- **Rotor stojí** ($$s = 1$$): motor se chová jako **transformátor ve stavu nakrátko** při plném napětí. Odebírá velký **záběrový proud**, typicky **5 až 8 Iₙ**.
- **Rotor se točí**: indukované napětí v rotoru je úměrné skluzu, $$U_{i2} = s \cdot U_{i20}$$, takže při malém skluzu je proud rotoru malý a odpovídá zatížení.

Proto i náhradní schéma asynchronního motoru vypadá stejně jako u transformátoru. Veličiny rotoru přepočítáme na stator (index 21) a mechanickou zátěž nahradíme **odporem, který závisí na skluzu**:

<img width="900" alt="Náhradní schéma asynchronního motoru" src="../files/am_nahradni_schema.svg" />

Na odporu $$R_{21} \cdot \frac{1 - s}{s}$$ se „spotřebovává“ výkon, který se ve skutečnosti mění na **mechanický výkon** na hřídeli. Při chodu naprázdno ($$s \to 0$$) je jeho hodnota nekonečná (rozpojený obvod), při rozběhu ($$s = 1$$) je nulová (zkrat).

Oproti transformátoru má motor **vzduchovou mezeru**, takže potřebuje mnohem větší **magnetizační proud**. Proud naprázdno asynchronního motoru je 25 až 50 % jmenovitého proudu (u transformátoru jen jednotky procent). Proto má motor horší **účiník**, zvlášť při malém zatížení.

## Výkonová bilance

Výkon přijatý ze sítě prochází motorem a cestou se zmenšuje o jednotlivé ztráty:

| Krok | Vztah | Příklad: motor 1,5 kW |
|---|---|---|
| příkon ze sítě | $$P_1 = \sqrt{3} \cdot U \cdot I \cdot \cos\varphi$$ | 1760 W |
| − ztráty ve vinutí statoru | $$\Delta P_{Cu1} = 3 \cdot R_1 \cdot I_1^2$$ | 110 W |
| − ztráty v železe statoru | $$\Delta P_{Fe}$$ | 50 W |
| = výkon přenášený vzduchovou mezerou | $$P_\delta = P_1 - \Delta P_{Cu1} - \Delta P_{Fe}$$ | 1600 W |
| − ztráty v rotoru (ve kleci) | $$\Delta P_{Cu2} = s \cdot P_\delta$$ | 0,04 · 1600 = 64 W |
| = vnitřní mechanický výkon | $$P_{mech} = (1 - s) \cdot P_\delta$$ | 1536 W |
| − mechanické ztráty (ložiska, ventilátor) | $$\Delta P_m$$ | 36 W |
| = **výkon na hřídeli** | $$P_2$$ | **1500 W** |

Účinnost:

$$
\large \eta = \frac{P_2}{P_1} = \frac{1500}{1760} \approx 0{,}85 = 85\ \%
$$

Ze vztahu $$\Delta P_{Cu2} = s \cdot P_\delta$$ plyne důležitý závěr: **čím větší skluz, tím větší část výkonu se v rotoru mění na teplo**. Motor, který běží s velkým skluzem (je přetížený nebo zabrzděný), se rychle přehřívá.

Moment motoru na hřídeli určíme z výkonu a otáček:

$$
\large M = \frac{P_2}{\omega} = \frac{60 \cdot P_2}{2\pi \cdot n} = \frac{60 \cdot 1500}{2\pi \cdot 1440} \approx 9{,}9\ \text{N·m}
$$

## Otázky k opakování

**Proč se asynchronní motor nazývá asynchronní a proč indukční?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Asynchronní: rotor se netočí synchronně s točivým polem, ale vždy pomaleji. Indukční: proud se do rotoru nepřivádí, ale indukuje se v něm točivým polem statoru.</p>
</details>

---

**Popiš princip činnosti asynchronního motoru v několika krocích.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Stator vytvoří točivé pole. Pole protíná tyče rotoru a indukuje v nich napětí. Tyče jsou spojené nakrátko, takže jimi teče proud. Na vodiče s proudem v magnetickém poli působí síla, síly vytvoří moment a rotor se otáčí ve směru pole.</p>
</details>

---

**Proč rotor asynchronního motoru nemůže dosáhnout synchronních otáček?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Při synchronních otáčkách by se pole vůči rotoru nepohybovalo, v tyčích by se neindukovalo napětí, netekl by proud a motor by neměl žádný moment. Tření a ventilátor by ho hned zpomalily.</p>
</details>

---

**Jaký je rozdíl mezi rotorem nakrátko a kroužkovým rotorem?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Rotor nakrátko má vinutí z tyčí spojených kruhy nakrátko, nemá žádné vývody. Kroužkový rotor má trojfázové vinutí vyvedené přes kroužky a kartáče, takže do jeho obvodu lze připojit spouštěcí odpory a ovlivnit rozběh.</p>
</details>

---

**Proč jsou konce vinutí na svorkovnici posunuté (W2, U2, V2)?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Aby se zapojení do hvězdy i do trojúhelníku dalo udělat stejnými třemi propojkami. Pro hvězdu se propojky položí vodorovně přes spodní řadu, pro trojúhelník svisle (U1–W2, V1–U2, W1–V2).</p>
</details>

---

**Motor má na štítku Δ 400 V / Y 690 V. Jak ho zapojíš na síť 3 × 400 V?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Do trojúhelníku. Každé vinutí je navrženo na 400 V a v trojúhelníku je na něm sdružené napětí sítě 400 V.</p>
</details>

---

**Šestipólový motor má otáčky 960 min⁻¹. Urči skluz a frekvenci proudu v rotoru.**

<details>
<summary>Zobrazit odpověď</summary>
<p>n<sub>s</sub> = 60 · 50 / 3 = 1000 min⁻¹<br>
s = (1000 − 960) / 1000 = <b>0,04 = 4 %</b><br>
f<sub>2</sub> = s · f<sub>1</sub> = 0,04 · 50 = <b>2 Hz</b></p>
</details>

---

**Dvoupólový motor má skluz 3 %. Jaké má otáčky?**

<details>
<summary>Zobrazit odpověď</summary>
<p>n = n<sub>s</sub> · (1 − s) = 3000 · 0,97 = <b>2910 min⁻¹</b></p>
</details>

---

**Proč má asynchronní motor při rozběhu velký proud?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Při stojícím rotoru je skluz s = 1, pole protíná rotor plnou rychlostí a indukuje v něm velké napětí. Motor se chová jako transformátor se sekundárem nakrátko, proud omezují jen malé odpory a rozptylové reaktance vinutí. Záběrový proud bývá 5 až 8 Iₙ.</p>
</details>

---

**Proč má asynchronní motor horší účiník než transformátor?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Magnetický tok musí projít vzduchovou mezerou, která má velký magnetický odpor. Motor proto potřebuje velký magnetizační (jalový) proud, 25 až 50 % jmenovitého proudu.</p>
</details>

---

**Motor přenáší vzduchovou mezerou výkon 10 kW a pracuje se skluzem 5 %. Jaké jsou ztráty v rotoru a jaký je vnitřní mechanický výkon?**

<details>
<summary>Zobrazit odpověď</summary>
<p>ΔP<sub>Cu2</sub> = s · P<sub>δ</sub> = 0,05 · 10 000 = <b>500 W</b><br>
P<sub>mech</sub> = (1 − s) · P<sub>δ</sub> = 0,95 · 10 000 = <b>9500 W</b></p>
</details>

---

**Proč se zabrzděný nebo přetížený asynchronní motor rychle přehřeje?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Ztráty v rotoru jsou ΔP<sub>Cu2</sub> = s · P<sub>δ</sub>. Při velkém skluzu se velká část přeneseného výkonu mění v rotoru na teplo. Navíc roste proud a s ním ztráty ve vinutí statoru (s druhou mocninou proudu) a vlastní ventilátor při nízkých otáčkách málo chladí.</p>
</details>

### [Zpět na obsah](../README.md)
