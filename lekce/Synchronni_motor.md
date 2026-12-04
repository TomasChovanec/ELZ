<script type="text/javascript" id="MathJax-script" async 
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"> 
</script> 


# Synchronní motor a motory s permanentními magnety

Synchronní stroj může pracovat i jako **motor**. Jeho hlavní vlastností jsou **přesně stálé otáčky**, které nezávisí na zatížení:

$$
\large n = n_s = \frac{60 \cdot f}{p}
$$

Konstrukce je stejná jako u alternátoru: trojfázové vinutí ve statoru a rotor s budicím vinutím nebo s permanentními magnety.

## Princip

Trojfázové vinutí statoru vytvoří **točivé magnetické pole**. Rotor je magnet (buzený stejnosměrným proudem nebo permanentní). Opačné póly statorového pole a rotoru se přitahují, takže pole „táhne“ rotor za sebou a rotor se točí **stejnou rychlostí** jako pole. Na rozdíl od asynchronního motoru se do rotoru nic neindukuje, proto rotor nepotřebuje skluz.

### Zatěžovací úhel

Pokud motor nic nepohání, osa pólů rotoru se kryje s osou točivého pole. Když motor zatížíme, rotor se vůči poli **pootočí dozadu** o **zatěžovací úhel** $$\beta$$, ale otáčí se dál stejnou rychlostí. Magnetická vazba mezi polem a rotorem se chová jako **pružina**: čím větší zátěž, tím víc se „natáhne“. Moment motoru:

$$
\large M = M_{max} \cdot \sin \beta
$$

<img width="900" alt="Momentová charakteristika synchronního motoru" src="../files/sm_motor_moment.svg" />

- Při jmenovitém zatížení je $$\beta$$ asi **20 až 30°**.
- Největší moment motor vyvine při $$\beta = 90°$$.
- Pokud zátěžný moment překročí $$M_{max}$$, rotor se od pole „utrhne“ a **vypadne ze synchronismu**. Motor se zastaví nebo nepravidelně cuká, odebírá velký proud a ochrana ho musí odpojit.

Momentová charakteristika $$M = f(n)$$ je proto **svislá přímka** v synchronních otáčkách: otáčky se se zátěží nemění, až do vypadnutí ze synchronismu.

### Synchronní motor nemá záběrný moment

Při připojení stojícího motoru k síti se pole hned otáčí synchronní rychlostí (při 50 Hz a 2 pólech 50× za sekundu). Rotor má velkou setrvačnost a tak rychle se roztočit nedokáže. Pole ho během jedné půlperiody táhne jedním směrem a během druhé opačným, takže **průměrný moment je nulový** a rotor jen vibruje. Synchronní motor se proto **sám nerozběhne** a potřebuje rozběhové zařízení.

## Rozběh synchronního motoru

- **Autosynchronní (asynchronní) rozběh** – nejběžnější u velkých motorů. V pólových nástavcích rotoru je uložena **tlumicí (rozběhová) klec**, stejná jako klec asynchronního motoru. Motor se rozběhne **jako asynchronní** téměř na synchronní otáčky. Pak se do budicího vinutí přivede stejnosměrný proud, rotor se „zachytí“ za pole a **vtáhne se do synchronismu**. Během rozběhu musí být budicí vinutí spojeno přes odpor nakrátko, jinak by se v něm indukovalo nebezpečně vysoké napětí.
- **Rozběh frekvenčním měničem** – měnič plynule zvyšuje frekvenci od nuly a rotor sleduje pole od začátku. Tak se rozbíhají a řídí všechny motory s permanentními magnety.
- **Rozběh pomocným motorem** – malý motor roztočí synchronní motor na synchronní otáčky a pak se motor přifázuje k síti jako alternátor. Používá se u velkých strojů výjimečně.

## Kývání

Když se náhle změní zatížení, rotor se nepřestaví na nový zatěžovací úhel hned. Díky setrvačnosti ho „přestřelí“ a **kmitá kolem nové polohy**, jako závaží na pružině. Tomu se říká **kývání**. Otáčky přitom kolísají kolem synchronních. Při velkém kývání může rotor vypadnout ze synchronismu.

Kývání tlumí **tlumicí klec**: při kývání se rotor vůči poli pohybuje, v kleci se indukují proudy a ty pohyb brzdí, stejně jako u asynchronního motoru. Proto má tlumicí klec dva úkoly: **rozběh** a **tlumení kývání**.

## Synchronní motor jako kompenzátor

Synchronní motor připojený k síti se chová podle buzení stejně jako alternátor (viz V-křivky v předchozí kapitole):

- **přebuzený** motor dodává do sítě jalový induktivní výkon, chová se jako **kondenzátor** a **zlepšuje účiník** celého podniku,
- **podbuzený** motor jalový výkon odebírá, chová se jako tlumivka.

Synchronní stroj, který běží naprázdno jen kvůli řízení jalového výkonu, se nazývá **synchronní kompenzátor**.

## Použití synchronních motorů

- velké pohony se stálými otáčkami: **kompresory, čerpadla, ventilátory, mlýny, drtiče** (stovky kW až desítky MW), kde zároveň kompenzují účiník,
- pohony, kde je nutné přesně dodržet otáčky (dříve elektrické hodiny, gramofony, textilní stroje).

## Motory s permanentními magnety (PMSM a BLDC)

Dnes nejrychleji se rozšiřující skupina motorů. Rotor nemá budicí vinutí, ale **permanentní magnety** ze vzácných zemin (neodym–železo–bor). Napájí je vždy **elektronický měnič**, který podle polohy rotoru přepíná proudy ve vinutí statoru, takže motor se rozbíhá i řídí bez problémů.

- **PMSM** (permanent magnet synchronous motor) – napájení sinusovým proudem, klidný chod, vysoká účinnost i při malém zatížení. Použití: **elektromobily**, servomotory, kompresory klimatizací a tepelných čerpadel, výtahy.
- **BLDC** (brushless DC, bezkartáčový stejnosměrný motor) – napájení obdélníkovými pulzy, poloha rotoru se snímá Hallovými sondami. Navenek se chová jako stejnosměrný motor, ale nemá kartáče ani komutátor. Použití: **ventilátory počítačů, drony, elektrokola, akumulátorové nářadí**, pevné disky.

Výhody oproti asynchronnímu motoru: **vyšší účinnost** (v rotoru nevznikají ztráty, nepotřebuje magnetizační proud), menší rozměry a hmotnost při stejném výkonu. Nevýhody: vyšší cena (magnety), nutnost měniče, riziko odmagnetování magnetů při přehřátí.

Bez magnetů pracuje **synchronní reluktanční motor**: rotor z plechů má tvar, který vytváří různý magnetický odpor v různých směrech, a rotor se natáčí do polohy s nejmenším magnetickým odporem.

## Otázky k opakování

**Proč má synchronní motor stálé otáčky nezávislé na zatížení?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Rotor je magnet, který je magneticky „zachycen“ za točivé pole statoru a otáčí se s ním stejnou rychlostí. Při zatížení se jen zvětší zatěžovací úhel, otáčky se nezmění.</p>
</details>

---

**Co je zatěžovací úhel a jak souvisí s momentem?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Úhel, o který se osa pólů rotoru zpožďuje za osou točivého pole. Moment je M = M<sub>max</sub> · sin β, největší je při β = 90°. Při jmenovitém zatížení bývá β asi 20 až 30°.</p>
</details>

---

**Co se stane, když zátěžný moment překročí maximální moment synchronního motoru?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Rotor vypadne ze synchronismu: pole se od něj „utrhne“, motor ztratí moment, zastaví se nebo nepravidelně cuká a odebírá velký proud. Ochrana ho musí odpojit.</p>
</details>

---

**Proč se synchronní motor sám nerozběhne?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Pole se ihned otáčí synchronní rychlostí a rotor kvůli setrvačnosti nestihne zrychlit. Pole ho střídavě táhne oběma směry, průměrný moment je nulový.</p>
</details>

---

**Popiš autosynchronní rozběh.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Motor se rozběhne jako asynchronní pomocí tlumicí klece v rotoru téměř na synchronní otáčky. Budicí vinutí je přitom spojeno přes odpor nakrátko. Pak se do budicího vinutí přivede stejnosměrný proud a rotor se vtáhne do synchronismu.</p>
</details>

---

**Co je kývání synchronního motoru a čím se tlumí?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Při náhlé změně zatížení rotor kvůli setrvačnosti kmitá kolem nového zatěžovacího úhlu a otáčky kolísají kolem synchronních. Kývání tlumí tlumicí klec, ve které se při pohybu rotoru vůči poli indukují brzdící proudy.</p>
</details>

---

**Jak může synchronní motor zlepšit účiník podniku?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Přebuzený synchronní motor dodává do sítě jalový induktivní výkon, chová se jako kondenzátor. Kompenzuje tak jalový výkon odebíraný asynchronními motory a transformátory.</p>
</details>

---

**Jaký je rozdíl mezi PMSM a BLDC motorem? Kde se používají?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Oba mají permanentní magnety na rotoru a napájí je měnič. PMSM se napájí sinusovým proudem, běží klidně a používá se v elektromobilech, servopohonech a kompresorech. BLDC se napájí obdélníkovými pulzy podle signálu Hallových sond a používá se ve ventilátorech počítačů, dronech, elektrokolech a nářadí.</p>
</details>

---

**Proč mají motory s permanentními magnety vyšší účinnost než asynchronní motory?**

<details>
<summary>Zobrazit odpověď</summary>
<p>V rotoru nevznikají ztráty ve vinutí (rotor nemá klec s indukovaným proudem) a motor nepotřebuje magnetizační proud ze sítě, protože pole vytvářejí magnety.</p>
</details>

### [Zpět na obsah](../README.md)
