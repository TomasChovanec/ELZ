<script type="text/javascript" id="MathJax-script" async 
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"> 
</script> 


# Stejnosměrné motory a univerzální motor

Stejnosměrný motor má stejnou konstrukci jako dynamo (viz předchozí kapitola). Do kotvy přivádíme proud přes kartáče a komutátor, na vodiče kotvy v magnetickém poli hlavních pólů působí síla a vzniká moment $$M = c \cdot \Phi \cdot I_a$$.

## Rovnice motoru a otáčky

Otáčející se kotva motoru se chová i jako dynamo: indukuje se v ní napětí $$U_i = c \cdot \Phi \cdot \omega$$, které působí **proti napájecímu napětí** (proto se mu u motoru říká **protinapětí**). Pro obvod kotvy platí:

$$
\large U = U_i + R_a \cdot I_a
$$

Po dosazení za $$U_i$$ a vyjádření otáček:

$$
\large \boxed{\omega = \frac{U - R_a \cdot I_a}{c \cdot \Phi}}
$$

Ze vztahu plynou tři možnosti řízení otáček: změnou **napětí kotvy** $$U$$, změnou **toku** $$\Phi$$ (buzení) a zařazením **odporu do obvodu kotvy**.

**Protinapětí omezuje proud.** Za chodu je $$U_i$$ jen o málo menší než $$U$$, takže proud kotvy je malý. Při rozběhu ($$\omega = 0$$) je $$U_i = 0$$ a proud omezuje jen malý odpor kotvy:

$$
\large I_{a,z} = \frac{U}{R_a}
$$

Proud by byl mnohonásobně větší než jmenovitý. Proto se větší motory rozbíhají přes **spouštěč** (odpory v sérii s kotvou, postupně vyřazované) nebo se jim zvyšuje napětí kotvy postupně (řízeným usměrňovačem, PWM měničem).

## Druhy motorů a momentové charakteristiky

**Momentová charakteristika** stejnosměrného motoru je závislost otáček na zatěžovacím momentu, $$n = f(M)$$.

<img width="900" alt="Momentové charakteristiky stejnosměrných motorů" src="../files/ss_motor_charakteristiky.svg" />

### Motor s cizím a derivačním buzením

Tok $$\Phi$$ nezávisí na zatížení (derivační vinutí je připojeno na stálé napětí). S rostoucím momentem roste proud kotvy a otáčky **klesají jen nepatrně** o úbytek $$R_a \cdot I_a$$. Charakteristika je **tvrdá**, podobná asynchronnímu motoru.

- **Funkce vinutí**: derivační vinutí vytváří stálý tok, kotva vytváří moment.
- **Řízení otáček**: snížením napětí kotvy (pod jmenovité otáčky, se stálým momentem) a zeslabením buzení (nad jmenovité otáčky, s klesajícím momentem).
- **Pozor**: při **přerušení buzení** klesne tok na remanentní hodnotu a podle vztahu $$\omega = (U - R_a I_a)/(c\Phi)$$ by otáčky prudce vzrostly – motor se může **„utrhnout“** (roztočit nad bezpečné otáčky). Proto budicí obvod nesmí být jištěn pojistkou a jeho přerušení musí motor odpojit.
- **Použití**: obráběcí stroje, válcovací tratě, papírenské stroje, výtahy, pohony s přesně řízenými otáčkami (dnes nahrazovány měniči); malé motory s **permanentními magnety** (autopříslušenství, hračky, robotika) se chovají stejně.

### Motor se sériovým buzením

Budicím vinutím teče celý proud kotvy, takže **tok roste se zatížením**. Moment je úměrný $$\Phi \cdot I_a$$, a protože i tok je (do nasycení) úměrný proudu, je moment přibližně úměrný **druhé mocnině proudu**: $$M \sim I_a^2$$.

- **Velký záběrný moment** – motor se snadno rozbíhá i s těžkou zátěží.
- Charakteristika je **měkká**: při velkém momentu jsou otáčky malé, při malém momentu velké. Motor tak sám přizpůsobuje otáčky zátěži (do kopce pomalu, po rovině rychle).
- **Nesmí se spouštět naprázdno ani bez zátěže** (např. s prasklým řemenem): proud i tok jsou malé a otáčky rostou nade všechny meze, motor se **utrhne**. Proto se k zátěži připojuje pevně (spojkou, ozubeným převodem), nikdy řemenem.
- **Funkce vinutí**: sériové vinutí vytváří tok úměrný zatížení.
- **Použití**: **trakce** (tramvaje, trolejbusy, starší lokomotivy), jeřáby, **startéry automobilů**.

### Motor s kompaundním buzením

Kombinuje oba typy: derivační vinutí zabrání utržení naprázdno, sériové zvětší záběrný moment. Charakteristika leží **mezi tvrdou a měkkou**. Použití: lisy, nůžky, kompresory, výtahy (s velkými nárazovými zatíženími a setrvačníkem).

### Změna směru otáčení

Směr otáčení se změní obrácením **buď proudu kotvy, nebo budicího proudu** (ne obou současně). Prohození přívodů celého motoru se sériovým buzením směr **nezmění**, protože se obrátí proud v kotvě i v buzení.

## Jednofázový komutátorový sériový (univerzální) motor

Sériový motor funguje i **na střídavý proud**. Kotvou i budicím vinutím teče stejný proud, takže když se změní polarita napětí, změní se **současně** směr proudu v kotvě i směr toku. Součin $$\Phi \cdot I_a$$, a tedy i moment, má **stále stejný směr**. Motor, který může pracovat na stejnosměrný i střídavý proud, se nazývá **univerzální**.

<img width="640" alt="Rozebraná vrtačka s univerzálním motorem" src="https://upload.wikimedia.org/wikipedia/commons/f/f0/Drill_Open.JPG" />

*Otevřená elektrická vrtačka: uprostřed kotva univerzálního motoru s komutátorem, kolem ní stator s budicím vinutím, vpředu převodovka a vzadu kartáče. Foto: Quichot, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Drill_Open.JPG), volné dílo (public domain).*

Úpravy pro střídavý proud: **celý magnetický obvod** (i stator) je **složený z plechů** kvůli vířivým proudům, budicí vinutí má málo závitů (aby jeho reaktance příliš neomezovala proud).

Vlastnosti:

- **velmi vysoké otáčky** (10 000 až 30 000 min⁻¹) a tím **malé rozměry a hmotnost** při daném výkonu,
- velký záběrný moment, měkká charakteristika (otáčky klesají se zatížením),
- otáčky se snadno řídí změnou napětí (triakovým regulátorem, „plynové“ tlačítko vrtačky),
- nevýhody: **hlučnost**, opotřebení kartáčů, jiskření a rušení, kratší životnost.

**Použití**: ruční elektrické nářadí (**vrtačky, úhlové brusky, přímočaré pily**), **vysavače, mixéry, kuchyňské roboty, fény**, starší pračky. Dnes je postupně nahrazují **bezkartáčové motory (BLDC)**, zejména v akumulátorovém nářadí.

## Otázky k opakování

**Co je protinapětí motoru a proč je důležité?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Napětí indukované v otáčející se kotvě, U<sub>i</sub> = c · Φ · ω, které působí proti napájecímu napětí. Omezuje proud kotvy: za chodu je téměř tak velké jako napájecí napětí, takže proud je malý. Při rozběhu je nulové a proud omezuje jen malý odpor kotvy.</p>
</details>

---

**Motor má napětí kotvy 220 V a odpor kotvy 0,5 Ω. Jaký by byl proud při přímém připojení stojícího motoru? Proč se používá spouštěč?**

<details>
<summary>Zobrazit odpověď</summary>
<p>I = U / R<sub>a</sub> = 220 / 0,5 = <b>440 A</b>. Proud mnohonásobně převyšuje jmenovitý, poškodil by komutátor, vinutí i zdroj. Spouštěč zařadí do obvodu kotvy odpory, které se postupně vyřazují, jak roste protinapětí.</p>
</details>

---

**Jakými způsoby lze řídit otáčky stejnosměrného motoru s cizím buzením?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Podle vztahu ω = (U − R<sub>a</sub> · I<sub>a</sub>) / (c · Φ): změnou napětí kotvy (pod jmenovité otáčky), zeslabením buzení (nad jmenovité otáčky) a odporem v obvodu kotvy (se ztrátami).</p>
</details>

---

**Proč je nebezpečné přerušit buzení motoru s derivačním buzením za chodu?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Tok klesne na remanentní hodnotu, a protože jsou otáčky nepřímo úměrné toku, motor se prudce roztočí („utrhne“) a může se mechanicky poškodit. Proud kotvy přitom silně vzroste.</p>
</details>

---

**Popiš momentovou charakteristiku sériového motoru. Proč nesmí běžet naprázdno?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Charakteristika je měkká: při velkém momentu jsou otáčky malé, při malém momentu velké. Naprázdno je proud i tok malý a otáčky rostou nade všechny meze – motor se utrhne. Proto se k zátěži připojuje pevně, ne řemenem.</p>
</details>

---

**Proč se sériový motor používá v trakci a ve startérech?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Má velký záběrný moment (M ~ I²) a jeho otáčky se samy přizpůsobují zatížení: při rozjezdu a do kopce jede pomalu s velkým momentem, na rovině rychleji.</p>
</details>

---

**Porovnej charakteristiky motorů s cizím (derivačním), sériovým a kompaundním buzením.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Cizí a derivační: tvrdá charakteristika, otáčky se se zatížením mění jen málo. Sériové: měkká charakteristika, otáčky silně klesají se zatížením, naprázdno se utrhne. Kompaundní: mezi oběma, velký záběrný moment, ale naprázdno se neutrhne.</p>
</details>

---

**Jak změníš směr otáčení stejnosměrného motoru? Změní se směr sériového motoru po prohození přívodních vodičů?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Obrácením proudu buď v kotvě, nebo v budicím vinutí (ne v obou). U sériového motoru se po prohození přívodů obrátí proud v kotvě i v buzení, takže směr otáčení se nezmění.</p>
</details>

---

**Proč může sériový motor pracovat i na střídavý proud?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Kotvou i budicím vinutím teče stejný proud. Při změně polarity se současně obrátí proud v kotvě i tok, takže moment M ~ Φ · I<sub>a</sub> má stále stejný směr.</p>
</details>

---

**Jaké úpravy má univerzální motor oproti stejnosměrnému sériovému motoru a kde se používá?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Celý magnetický obvod včetně statoru je složený z plechů (kvůli vířivým proudům) a budicí vinutí má málo závitů. Používá se v ručním nářadí (vrtačky, brusky), vysavačích, mixérech a fénech díky vysokým otáčkám, malým rozměrům a snadné regulaci otáček.</p>
</details>

### [Zpět na obsah](../README.md)
