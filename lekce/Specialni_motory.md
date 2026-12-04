<script type="text/javascript" id="MathJax-script" async 
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"> 
</script> 


# Krokové, lineární a servomotory

Kromě klasických motorů se používají motory navržené pro zvláštní účel: **přesné natáčení** do zadané polohy (krokové motory, servomotory) nebo **přímočarý pohyb** bez převodů (lineární motory).

## Krokový motor

Krokový motor se neotáčí plynule, ale **po krocích**. Každý elektrický impulz z řídicí elektroniky pootočí rotor o přesně daný úhel, **úhel kroku**. Poloha rotoru je tedy určena **počtem impulzů** a rychlost otáčení **frekvencí impulzů**. Motor nepotřebuje snímač polohy, stačí počítat kroky (řízení v otevřené smyčce).

Použití: **3D tiskárny, CNC frézky a plotry, tiskárny a skenery**, posuv papíru, polohování kamer a dalekohledů, ventily, ručičkové přístroje v automobilech.

### Princip

Stator má **vyniklé póly s cívkami**, které se spojují do **fází** (nejčastěji dvou: A a B). Rotor je permanentní magnet nebo zubatý kus železa. Když budíme jednu fázi, rotor se natočí tak, aby magnetický obvod měl **nejmenší magnetický odpor** (opačné póly se přitahují). Postupným přepínáním fází se rotor posouvá z polohy do polohy.

<img width="900" alt="Princip krokového motoru – čtyři kroky" src="../files/krokovy_motor_kroky.svg" />

Úhel kroku:

$$
\large \alpha = \frac{360°}{z}
$$

kde $$z$$ je počet kroků na otáčku. Zjednodušený motor na obrázku má 4 kroky na otáčku (90°). Běžný hybridní motor má **200 kroků na otáčku, úhel kroku 1,8°**.

Otáčky při frekvenci impulzů $$f_k$$:

$$
\large n = \frac{60 \cdot f_k}{z}
$$

Například motor s 200 kroky na otáčku řízený frekvencí 1000 kroků za sekundu se otáčí $$60 \cdot 1000 / 200 = 300$$ min⁻¹.

### Druhy krokových motorů

| Druh | Rotor | Úhel kroku | Vlastnosti |
|---|---|---|---|
| **reluktanční** | zubatý rotor z magneticky měkkého železa, bez magnetu | 7,5 až 15° | bez proudu nedrží polohu, malý moment |
| **s permanentním magnetem** | magnet s póly na obvodu | 7,5 až 18° | levný, drží polohu i bez proudu (přídržný moment) |
| **hybridní** | magnet + dva zubaté věnce z železa | **1,8°** nebo 0,9° | velký moment, malý krok; nejběžnější (3D tiskárny, CNC) |

### Způsoby řízení

- **Celokrokové řízení**: postupně se budí fáze A+, B+, A−, B− (jako na obrázku). Při buzení dvou fází současně (A+B+, B+A−, …) má motor větší moment.
- **Půlkrokové řízení**: střídá se buzení jedné a dvou fází (A+, A+B+, B+, B+A−, …). Úhel kroku je poloviční a chod klidnější.
- **Mikrokrokování**: proudy ve fázích se mění plynule (po malých schodech podle sinusovky), takže rotor se natáčí i do mezipoloh. Moderní drivery dělí krok na 16 až 256 mikrokroků. Chod je tichý a plynulý.

Polaritu proudu v cívkách přepíná **driver** (výkonový obvod s H-můstky). Driver dostává z řídicí jednotky jen signály **STEP** (krok) a **DIR** (směr), například z Arduina.

### Výhody a nevýhody

- **Výhody**: přesné polohování bez snímače, velký moment při nízkých otáčkách, přídržný moment v klidu, jednoduché řízení.
- **Nevýhody**: při přetížení nebo příliš rychlém zrychlení **ztrácí kroky** a řídicí jednotka o tom neví; moment s rostoucími otáčkami rychle klesá; motor odebírá proud i v klidu a hřeje se; při určitých otáčkách může rezonovat.

## Servomotor

Servomotor je motor, který pracuje v **uzavřené regulační smyčce** se **snímačem polohy** (enkodér, resolver). Řídicí jednotka neustále porovnává skutečnou polohu se žádanou a podle odchylky řídí proud do motoru. Na rozdíl od krokového motoru tak servomotor **nemůže ztratit polohu** a dosahuje vyšších otáček a dynamiky.

Jako servomotory se dnes používají hlavně **synchronní motory s permanentními magnety** (PMSM) s měničem, tzv. servozesilovačem. Použití: **průmyslové roboty**, obráběcí stroje, balicí a montážní linky. V modelářství se servem nazývá malý stejnosměrný motor s převodovkou a potenciometrem, který natočí páku do zadaného úhlu.

## Lineární motor

Lineární motor vytváří přímo **přímočarý pohyb**, bez převodu otáčivého pohybu (šroub, ozubený hřeben, řemen). Vznikne tak, že si rotační motor představíme **rozříznutý a rozvinutý do roviny**:

<img width="900" alt="Lineární motor jako rozvinutý rotační motor" src="../files/linearni_motor.svg" />

- Ze statoru se stane **primární část** s trojfázovým vinutím, z rotoru **sekundární část** (reakční kolejnice).
- Místo točivého pole vzniká **postupné (putující) magnetické pole**, které se pohybuje podél motoru a táhne sekundární část s sebou.
- **Asynchronní lineární motor** má sekundární část z vodivého pásu (hliník, měď), ve kterém se indukují proudy. **Synchronní lineární motor** má na sekundární části permanentní magnety.

Použití:

- **přesné posuvy** obráběcích strojů, laserů a polohovacích stolů (vysoká rychlost i přesnost, bez vůlí),
- doprava: vlaky na **magnetickém polštáři (maglev)**, některé linky metra,
- **katapulty** pro vzlet letadel z letadlových lodí, horské dráhy v zábavních parcích (prudký rozjezd),
- posuvné dveře, třídicí a dopravní systémy.

Nevýhody: velká vzduchová mezera (horší účinnost a účiník), drahá dlouhá primární nebo sekundární část, velké přitažlivé síly mezi částmi.

## Otázky k opakování

**Čím je určena poloha a čím rychlost krokového motoru?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Poloha je určena počtem impulzů (kroků), rychlost frekvencí impulzů.</p>
</details>

---

**Krokový motor má úhel kroku 1,8°. Kolik kroků udělá za otáčku? Kolik impulzů potřebuje na pootočení o 90°?**

<details>
<summary>Zobrazit odpověď</summary>
<p>z = 360° / 1,8° = <b>200 kroků</b> na otáčku. Na 90° potřebuje 90 / 1,8 = <b>50 impulzů</b>.</p>
</details>

---

**Jaké otáčky má krokový motor s 200 kroky na otáčku při frekvenci 2 kHz?**

<details>
<summary>Zobrazit odpověď</summary>
<p>n = 60 · f<sub>k</sub> / z = 60 · 2000 / 200 = <b>600 min⁻¹</b>.</p>
</details>

---

**Jaké druhy krokových motorů znáš? Který se nejčastěji používá ve 3D tiskárnách?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Reluktanční, s permanentním magnetem a hybridní. Ve 3D tiskárnách a CNC strojích se používá hybridní motor s úhlem kroku 1,8°.</p>
</details>

---

**Co je mikrokrokování a jakou má výhodu?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Proudy ve fázích se nemění skokově, ale po malých schodech podle sinusovky. Rotor se natáčí i do mezipoloh, krok se dělí například na 16 dílů. Chod je plynulejší, tišší a s menšími vibracemi.</p>
</details>

---

**Co znamená, že krokový motor „ztratí krok“? Proč je to problém?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Při přetížení nebo příliš rychlém zrychlení rotor nestihne sledovat pole a neudělá všechny kroky. Řídicí jednotka nemá snímač polohy, takže o chybě neví a dál počítá se špatnou polohou (např. posunutá vrstva ve 3D tisku).</p>
</details>

---

**Jaký je rozdíl mezi krokovým motorem a servomotorem?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Krokový motor pracuje bez snímače polohy (otevřená smyčka), polohu určuje počet kroků. Servomotor má snímač polohy a pracuje v uzavřené regulační smyčce, takže polohu nemůže ztratit a dosahuje vyšších otáček a dynamiky.</p>
</details>

---

**Vysvětli princip lineárního motoru.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Lineární motor je rozvinutý rotační motor. Trojfázové vinutí primární části vytváří postupné magnetické pole, které se pohybuje podél motoru. Pole indukuje proudy v reakční kolejnici (asynchronní provedení) nebo táhne magnety (synchronní provedení) a vzniká přímočará síla.</p>
</details>

---

**Uveď tři příklady použití lineárních motorů.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Například posuvy obráběcích strojů a laserů, vlaky maglev, katapulty letadlových lodí, rozjezd horských drah, posuvné dveře.</p>
</details>

### [Zpět na obsah](../README.md)
