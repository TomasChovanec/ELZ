<script type="text/javascript" id="MathJax-script" async 
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"> 
</script> 


# Točivé elektrické stroje – úvod

Točivý elektrický stroj přeměňuje **elektrickou energii na mechanickou** (motor) nebo **mechanickou na elektrickou** (generátor). Na rozdíl od transformátoru má **pohyblivou část – rotor**, která se otáčí uvnitř nepohyblivého **statoru**. Mezi nimi je úzká **vzduchová mezera**, přes kterou se energie přenáší magnetickým polem.

Točivé stroje jsou všude kolem nás: elektromotory spotřebují zhruba **polovinu veškeré elektrické energie** vyrobené ve světě (čerpadla, ventilátory, kompresory, dopravníky, výtahy, vozidla) a téměř veškerou elektřinu vyrábějí **generátory** v elektrárnách.

## Rozdělení točivých strojů

<img width="800" alt="Rozdělení elektrických strojů" src="../files/rozdeleni_elektrickych_stroju.svg" />

| Druh stroje | Princip, jednou větou | Typické použití |
|---|---|---|
| **Asynchronní (indukční)** | Točivé pole statoru indukuje proud do rotoru; rotor se točí o něco pomaleji než pole (skluz). | nejrozšířenější motor: čerpadla, ventilátory, kompresory, obráběcí stroje, pračky |
| **Synchronní** | Rotor je buzený (elektromagnet nebo permanentní magnet) a točí se **přesně stejně rychle** jako točivé pole. | alternátory v elektrárnách, velké pohony, motory elektromobilů (PMSM) |
| **Stejnosměrné (komutátorové)** | Napájí se stejnosměrným proudem; směr proudu ve vinutí rotoru přepíná **komutátor**. | dříve trakce a regulované pohony, dnes malé motorky, autopříslušenství; univerzální motor v nářadí a vysavačích |
| **Speciální** | Upravený princip pro zvláštní účel. | krokové motory (tiskárny, 3D tiskárny, CNC), servomotory, lineární motory, BLDC (drony, ventilátory PC) |

Každý točivý stroj je **vratný**: stejný stroj může pracovat jako motor i jako generátor. Například asynchronní motor výtahu při brzdění vrací energii do sítě a elektromobil při brzdění dobíjí baterii (rekuperace).

## Fyzikální principy

Činnost všech točivých strojů stojí na dvou jevech, které popisují vztah mezi **magnetickým polem, pohybem a proudem**.

<img width="800" alt="Generátorový a motorový princip" src="../files/tocive_principy.svg" />

### Generátorový princip – indukce pohybem

Pohybuje-li se vodič v magnetickém poli tak, že **protíná siločáry**, indukuje se v něm napětí:

$$
\large u_i = B \cdot l \cdot v
$$

kde:

- $$u_i$$ je indukované napětí [V],
- $$B$$ je magnetická indukce [T],
- $$l$$ je aktivní délka vodiče v poli [m],
- $$v$$ je rychlost pohybu kolmo na siločáry [m/s].

Je to jiný zápis Faradayova zákona, který známe z transformátoru: pohybem vodiče se mění tok, který „obepíná“ obvod. Směr indukovaného napětí určíme **pravidlem pravé ruky**: siločáry vstupují do dlaně, palec ukazuje směr pohybu, prsty ukazují směr indukovaného proudu.

Jakmile obvodem začne indukovaný proud téct, působí na vodič síla **proti směru pohybu** (Lenzův zákon). Proto se generátor při větším odběru proudu „těžší“ otáčí a turbína musí dodat více mechanického výkonu.

### Motorový princip – síla na vodič s proudem

Prochází-li vodičem proud v magnetickém poli, působí na něj síla:

$$
\large F = B \cdot I \cdot l
$$

kde $$I$$ je proud ve vodiči [A]. Směr síly určíme **pravidlem levé ruky**: siločáry vstupují do dlaně, prsty ukazují směr proudu, palec ukazuje směr síly.

V točivém stroji jsou vodiče uložené na obvodu rotoru o poloměru $$r$$, takže síly vytvářejí **moment**:

$$
\large M = F \cdot r
$$

### Výkon, moment a otáčky

Mechanický výkon na hřídeli souvisí s momentem a otáčkami:

$$
\large P = M \cdot \omega = M \cdot \frac{2\pi \cdot n}{60}
$$

kde:

- $$P$$ je výkon [W],
- $$M$$ je moment [N·m],
- $$\omega$$ je úhlová rychlost [rad/s],
- $$n$$ jsou otáčky [min⁻¹], dělením 60 převádíme na otáčky za sekundu.

Příklad: motor 1,5 kW s otáčkami 1440 min⁻¹ dává moment $$M = \dfrac{60 \cdot P}{2\pi \cdot n} = \dfrac{60 \cdot 1500}{2\pi \cdot 1440} \approx 9{,}9\ \text{N·m}$$. Motor stejného výkonu s polovičními otáčkami by musel dávat dvojnásobný moment, a proto by byl větší a těžší.

## Hlavní části točivého stroje

<img width="800" alt="Řez asynchronním motorem s kotvou nakrátko" src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/a9/Rotterdam_Ahoy_Europort_2011_%2814%29.JPG/960px-Rotterdam_Ahoy_Europort_2011_%2814%29.JPG" />

*Řez statorem uzavřeného asynchronního motoru chlazeného vlastním ventilátorem. Uvnitř je vidět rotor s klecí a lopatkami pro vnitřní cirkulaci vzduchu, kolem něj statorový svazek s vinutím. Foto: S. J. de Waard, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Rotterdam_Ahoy_Europort_2011_(14).JPG), licence [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).*

- **Stator** – nepohyblivá část:
  - **kostra** (litina nebo hliník) nese ostatní části a odvádí teplo, proto má **chladicí žebra**,
  - **statorový svazek** z tenkých izolovaných **plechů** (stejně jako jádro transformátoru, kvůli vířivým proudům),
  - **vinutí statoru** uložené v drážkách; jeho části, které vyčnívají ze svazku, se nazývají **čela vinutí**.
- **Rotor** – otáčivá část:
  - **rotorový svazek** z plechů nasazený na hřídeli,
  - **vinutí rotoru**: u asynchronního motoru nejčastěji **klec** z hliníku (tyče v drážkách spojené kruhy nakrátko), u synchronního stroje **budicí vinutí** nebo permanentní magnety, u stejnosměrného stroje vinutí kotvy s **komutátorem**.
- **Vzduchová mezera** – úzká mezera mezi statorem a rotorem, u malých motorů jen **desetiny milimetru**. Čím je menší, tím menší magnetizační proud stroj potřebuje.
- **Hřídel** přenáší moment na poháněné zařízení; na volném konci má drážku s **perem** pro spojku nebo řemenici.
- **Ložiskové štíty a ložiska** drží rotor přesně uprostřed statoru.
- **Ventilátor a kryt ventilátoru** – ventilátor na hřídeli fouká vzduch po žebrech kostry.
- **Svorkovnice** – připojení napájení; u trojfázového motoru má 6 svorek (U1, V1, W1, U2, V2, W2) a propojkami se volí zapojení **do hvězdy nebo do trojúhelníku**.
- **Patky** nebo **příruba** pro upevnění stroje.

## Štítek stroje

Každý stroj má **výkonový štítek** s jmenovitými hodnotami. **Jmenovité hodnoty** jsou hodnoty, pro které je stroj navržen a při kterých může trvale pracovat, aniž by se přehřál.

<img width="600" alt="Štítek asynchronního motoru" src="../files/tocive_stitek.svg" />

| Údaj | Význam |
|---|---|
| **3 ~ Mot.** | trojfázový střídavý motor |
| **1,5 kW** | jmenovitý **výkon na hřídeli** (mechanický, výstupní), ne příkon ze sítě |
| **Δ 230 V / Y 400 V** | motor lze zapojit do trojúhelníku na síť 3 × 230 V, nebo **do hvězdy na naši síť 3 × 400 V** |
| **5,5 A / 3,2 A** | jmenovitý proud (proud v přívodu) pro zapojení Δ / Y |
| **50 Hz** | jmenovitá frekvence |
| **1440 min⁻¹** | jmenovité otáčky; jsou o něco menší než otáčky točivého pole 1500 min⁻¹ (asynchronní motor, 4 póly) |
| **cos φ 0,80** | účiník při jmenovitém zatížení |
| **S1** | druh provozu: trvalý |
| **IP55** | stupeň krytí |
| **IM B3** | tvar a uložení: patky, vodorovná hřídel |
| **Iz. tř. F** | třída izolace (dovolená teplota vinutí 155 °C) |
| **IE3, η = 85,3 %** | třída účinnosti a účinnost při jmenovitém zatížení |

Ze štítku si můžeme ověřit, že údaje do sebe zapadají. Příkon ze sítě:

$$
\large P_1 = \sqrt{3} \cdot U \cdot I \cdot \cos\varphi = \sqrt{3} \cdot 400 \cdot 3{,}2 \cdot 0{,}80 \approx 1774\ \text{W}
$$

a účinnost:

$$
\large \eta = \frac{P_2}{P_1} = \frac{1500}{1774} \approx 0{,}85 = 85\ \%
$$

Výsledek odpovídá údaji na štítku (rozdíl je dán zaokrouhlením proudu a účiníku).

## Krytí elektrických strojů (IP)

Stupeň krytí udává, jak je stroj chráněn proti **dotyku a vniknutí cizích těles** (první číslice) a proti **vniknutí vody** (druhá číslice). Označuje se písmeny **IP** (International Protection) a dvěma číslicemi, například **IP55**.

| Číslice | 1. číslice – ochrana před dotykem a cizími tělesy | 2. číslice – ochrana před vodou |
|---|---|---|
| 0 | bez ochrany | bez ochrany |
| 1 | tělesa větší než 50 mm (hřbet ruky) | svisle kapající voda |
| 2 | tělesa větší než 12,5 mm (prst) | kapající voda při naklonění do 15° |
| 3 | tělesa větší než 2,5 mm (nástroj) | kropení (déšť do 60° od svislice) |
| 4 | tělesa větší než 1 mm (drát) | stříkající voda ze všech směrů |
| 5 | chráněno před prachem (prach nesmí ovlivnit funkci) | tryskající voda |
| 6 | prachotěsné | silně tryskající voda |
| 7 | – | dočasné ponoření |
| 8 | – | trvalé ponoření |
| 9 | – | vysokotlaké čištění horkou vodou (značí se 9K) |

Pokud se jedna z ochran neudává, píše se místo číslice **X** (například IPX4).

Typické hodnoty u strojů:

- **IP23** – otevřený stroj chlazený vzduchem procházejícím vnitřkem, do suchých a čistých prostor,
- **IP44, IP54** – uzavřené motory pro běžné dílny a venkovní prostředí pod přístřeškem,
- **IP55** – nejběžnější uzavřený průmyslový motor,
- **IP65, IP66** – prašné a mokré provozy, potravinářství,
- **IP68** – ponorná čerpadla.

## Chlazení, druhy provozu, tvary a izolace

### Chlazení (IC)

Ztráty ve stroji se mění v teplo, které je nutné odvést. Způsob chlazení se označuje kódem **IC** (International Cooling):

- **IC 411** – uzavřený stroj chlazený povrchově **vlastním ventilátorem** na hřídeli; nejběžnější provedení,
- **IC 416** – povrchové chlazení **cizím ventilátorem** s vlastním motorkem; používá se u motorů řízených frekvenčním měničem, které běží dlouho v nízkých otáčkách, kdy vlastní ventilátor nestačí,
- **IC 410** – bez ventilátoru, teplo odchází jen sáláním a prouděním z povrchu (malé motory, servomotory),
- **IC 01** – otevřený stroj, vzduch prochází vnitřkem stroje.

Velké stroje (alternátory v elektrárnách) se chladí **vodíkem nebo vodou** protékající dutými vodiči vinutí.

### Druhy provozu (S)

Druh provozu udává, jak dlouho a jak často stroj pracuje. Podle něj výrobce určuje jmenovitý výkon:

- **S1 – trvalý provoz**: stroj běží se stálým zatížením tak dlouho, že se ustálí jeho teplota (čerpadla, ventilátory),
- **S2 – krátkodobý provoz**: stroj běží krátce (např. S2 10 min) a pak stojí tak dlouho, až vychladne (pohony vrat, závor),
- **S3 – přerušovaný provoz**: pravidelné střídání chodu a klidu, udává se poměrné zatížení (např. S3 40 %), (jeřáby, výtahy).

Další druhy S4 až S10 zohledňují i vliv rozběhů a brzdění. Motor pro krátkodobý provoz může mít při stejné velikosti větší výkon, protože se nestihne přehřát.

### Tvary a uložení (IM)

Kód **IM** (International Mounting) udává, jak se stroj upevňuje:

- **IM B3** – patky, vodorovná hřídel (nejběžnější),
- **IM B5** – velká příruba, bez patek,
- **IM B14** – malá příruba se závity,
- **IM V1** – příruba, svislá hřídel směrem dolů (např. čerpadla).

### Třída izolace

Izolace vinutí je část stroje, která nejvíce omezuje jeho zatížení. Třída izolace udává **nejvyšší dovolenou teplotu vinutí**:

| Třída | B | F | H |
|---|---|---|---|
| dovolená teplota | 130 °C | 155 °C | 180 °C |

Platí orientační pravidlo, že **zvýšení teploty vinutí o 10 °C zkrátí životnost izolace přibližně na polovinu**. Proto je přetěžování motoru nebezpečné, i když motor „vydrží“.

### Třída účinnosti (IE)

Třída účinnosti udává, jak hospodárný je motor: **IE1** (standardní), **IE2** (vysoká), **IE3** (prémiová), **IE4** (super prémiová), **IE5**. V EU musí mít nově prodávané trojfázové motory od 0,75 kW do 1000 kW nejméně třídu **IE3**. Rozdíl několika procent účinnosti se zdá malý, ale motor běžící nepřetržitě spotřebuje za rok elektřinu v ceně mnohonásobně vyšší, než je jeho pořizovací cena.

## Otázky k opakování

**Jaký je rozdíl mezi točivým a netočivým elektrickým strojem? Uveď příklad každého.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Točivý stroj má pohyblivou část (rotor) a přeměňuje elektrickou energii na mechanickou nebo naopak, například asynchronní motor nebo alternátor. Netočivý stroj nemá pohyblivé části a mění elektrickou energii na elektrickou s jinými parametry, například transformátor.</p>
</details>

---

**Jaké jsou čtyři hlavní skupiny točivých strojů?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Asynchronní (indukční), synchronní, stejnosměrné (komutátorové) a speciální (krokové, servomotory, lineární, BLDC).</p>
</details>

---

**Na jakých dvou fyzikálních jevech je založena činnost točivých strojů?**

<details>
<summary>Zobrazit odpověď</summary>
<p>1. Elektromagnetická indukce: ve vodiči, který se pohybuje v magnetickém poli, se indukuje napětí u = B · l · v (generátorový princip).<br>
2. Silové působení magnetického pole: na vodič s proudem v magnetickém poli působí síla F = B · I · l (motorový princip).</p>
</details>

---

**Co znamená, že elektrické stroje jsou vratné? Uveď příklad z praxe.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Stejný stroj může pracovat jako motor i jako generátor. Například elektromobil při brzdění využívá motor jako generátor a dobíjí baterii (rekuperace).</p>
</details>

---

**Proč se generátor otáčí „těžší“, když z něj odebíráme větší proud?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Indukovaný proud v magnetickém poli vytváří sílu, která podle Lenzova zákona působí proti pohybu. Čím větší proud, tím větší brzdná síla, a pohon (turbína) musí dodat větší mechanický výkon.</p>
</details>

---

**Proč je statorový svazek složený z plechů?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Ze stejného důvodu jako jádro transformátoru: magnetický tok ve statoru se mění, a v plném materiálu by vznikaly velké vířivé proudy a ztráty. Tenké izolované plechy dráhy vířivých proudů přeruší.</p>
</details>

---

**Proč se vzduchová mezera dělá co nejmenší?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Vzduch má velký magnetický odpor. Čím je mezera větší, tím větší magnetizační proud stroj potřebuje k vytvoření pole, a tím horší je jeho účiník a účinnost.</p>
</details>

---

**Motor má na štítku 1,5 kW. Je to výkon, který odebírá ze sítě?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Ne. Na štítku motoru je jmenovitý výkon na hřídeli, tedy mechanický výstupní výkon. Příkon ze sítě je větší o ztráty: P₁ = P₂ / η.</p>
</details>

---

**Na štítku motoru je Δ 230 V / Y 400 V. Jak motor zapojíš na síť 3 × 400 V?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Do hvězdy (Y). Každé vinutí je navrženo na 230 V; ve hvězdě je na vinutí fázové napětí 400 / √3 = 230 V. V trojúhelníku by na vinutí bylo celých 400 V a motor by se zničil.</p>
</details>

---

**Motor má výkon 4 kW a otáčky 2880 min⁻¹. Jaký moment dává na hřídeli?**

<details>
<summary>Zobrazit odpověď</summary>
<p>M = 60 · P / (2π · n) = 60 · 4000 / (2π · 2880) ≈ <b>13,3 N·m</b></p>
</details>

---

**Co znamená označení IP54? Hodí se takový motor do prostředí, kde se podlaha myje tlakovou vodou?**

<details>
<summary>Zobrazit odpověď</summary>
<p>5: chráněno před prachem, 4: chráněno proti stříkající vodě ze všech směrů. Pro mytí tlakovou vodou nestačí, potřebujeme alespoň IP55 (tryskající voda), lépe IP66 nebo IP69K.</p>
</details>

---

**Jaký je rozdíl mezi druhem provozu S1 a S3 40 %?**

<details>
<summary>Zobrazit odpověď</summary>
<p>S1 je trvalý provoz se stálým zatížením. S3 40 % je přerušovaný provoz: motor v každém pracovním cyklu běží 40 % času a 60 % času stojí, a mezitím chladne.</p>
</details>

---

**Proč je nebezpečné motor dlouhodobě přetěžovat, i když se nezastaví?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Při přetížení teče větší proud a vinutí se víc zahřívá (ztráty rostou s druhou mocninou proudu). Zvýšení teploty vinutí o 10 °C zkrátí životnost izolace přibližně na polovinu, takže motor dříve selže průrazem izolace.</p>
</details>

### [Zpět na obsah](../README.md)
