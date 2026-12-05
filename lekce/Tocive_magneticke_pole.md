<script type="text/javascript" id="MathJax-script" async 
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"> 
</script> 


# Točivé magnetické pole

Točivé magnetické pole je magnetické pole, které má **stálou velikost** a **otáčí se** kolem osy stroje, i když se žádná část stroje nepohybuje. Vytváří ho nepohyblivé vinutí statoru napájené trojfázovým proudem. Na točivém poli je založena činnost **asynchronních i synchronních motorů**: rotor se snaží „dohnat“ otáčející se pole a točí se s ním.

Představa: kdybychom kolem kompasu otáčeli permanentním magnetem, střelka by se otáčela s ním. Točivé pole dělá totéž, jen místo otáčení magnetu se postupně mění proudy ve třech nepohyblivých cívkách.

## Vznik točivého pole

Ve statoru jsou **tři cívky (fáze U, V, W)**, jejichž osy jsou vzájemně **prostorově posunuté o 120°**. Cívky napájíme trojfázovým proudem, jehož fáze jsou **časově posunuté o 120°**:

$$
\large i_U = I_m \cos \omega t, \qquad i_V = I_m \cos(\omega t - 120°), \qquad i_W = I_m \cos(\omega t - 240°)
$$

Každá cívka sama vytváří **pulzující pole**: má stálý směr (v ose cívky) a jeho velikost se mění se proudem, včetně změny znaménka. Pole všech tří cívek se ve středu statoru **vektorově sčítají**.

<img width="900" alt="Výsledné pole ve čtyřech okamžicích" src="../files/tocive_pole_okamziky.svg" />

Na obrázku je výsledné pole ve čtyřech okamžicích:

- **t1 (0°)**: proud $$i_U$$ je největší, $$i_V$$ a $$i_W$$ jsou poloviční a záporné. Výsledné pole míří ve směru osy cívky U.
- **t2 (60°)**: největší záporný proud má $$i_W$$, pole se pootočilo o 60°.
- **t3 (120°)**: největší je $$i_V$$, pole míří ve směru osy cívky V.
- **t4 (180°)**: pole se otočilo o půl otáčky.

Za jednu periodu proudu se pole otočí o **celou otáčku**. Jeho velikost je přitom stále stejná, a to **1,5násobek** největšího pole jedné cívky.

Stejný děj s póly statoru: v každém okamžiku je pól s kladným proudem severní (N), pól se záporným proudem jižní (S). Mezi dvěma sousedními okamžiky (60°) se dvojice N–S posune o jeden pól a výsledné pole se pootočí o 60°.

<img width="980" alt="Průběhy proudů a póly statoru v sedmi okamžicích" src="../files/tocive_pole_prubehy.svg" />

**Podmínky vzniku točivého pole:**

1. alespoň dvě cívky, jejichž osy jsou **prostorově posunuté**,
2. proudy v cívkách jsou **časově (fázově) posunuté**.

Trojfázová soustava splňuje obě podmínky přirozeně, proto se trojfázové motory samy rozbíhají a jsou nejjednodušší.

### Simulace

<iframe
  src="https://tomaschovanec.github.io/ELZ/files/tocive_pole_applet.html"
  width="100%" height="680"
  style="border:0; max-width:900px;"
  loading="lazy"
  title="Simulace točivého magnetického pole">
</iframe>

V simulaci si vyzkoušejte:

- zastavit animaci v různých okamžicích a porovnat šipky s okamžitými hodnotami proudů v grafu,
- **prohodit fáze V a W** a sledovat směr otáčení,
- nechat napájenou **jen jednu cívku** a pozorovat pulzující pole,
- změnit **počet pólových dvojic** a sledovat, jak se zpomalí otáčení pole.

## Synchronní otáčky a počet pólů

Vinutí na obrázku vytváří **jeden severní a jeden jižní pól**, tedy jednu **pólovou dvojici** ($$p = 1$$). Pole se otočí jednou za periodu, při 50 Hz tedy 50× za sekundu, což je 3000 otáček za minutu.

Pokud vinutí rozdělíme na více skupin cívek po obvodu statoru, vznikne více pólů (N, S, N, S, …). Za jednu periodu proudu se pak pole posune jen o **jednu pólovou dvojici**, tedy o $$1/p$$ otáčky. Otáčky točivého pole se nazývají **synchronní otáčky**:

$$
\large \boxed{n_s = \frac{60 \cdot f}{p}}
$$

kde:

- $$n_s$$ jsou synchronní otáčky [min⁻¹],
- $$f$$ je frekvence napájení [Hz],
- $$p$$ je počet pólových dvojic [-], počet pólů je $$2p$$.

| Pólové dvojice $$p$$ | Počet pólů | $$n_s$$ při 50 Hz [min⁻¹] | Skutečné otáčky asynchronního motoru (přibližně) |
|---|---|---|---|
| 1 | 2 | 3000 | 2850 až 2950 |
| 2 | 4 | 1500 | 1400 až 1470 |
| 3 | 6 | 1000 | 920 až 970 |
| 4 | 8 | 750 | 700 až 730 |

Otáčky na štítku asynchronního motoru jsou vždy **o něco menší** než synchronní (o skluz, viz další kapitola). Ze štítku tak snadno poznáme počet pólů: motor s 1440 min⁻¹ má 4 póly ($$n_s = 1500$$ min⁻¹).

Synchronní otáčky můžeme měnit jen dvěma způsoby:

- **změnou frekvence** – frekvenčním měničem, plynule,
- **změnou počtu pólů** – přepínáním vinutí, jen ve skocích (např. 1500/3000 min⁻¹).

## Změna směru otáčení

Směr otáčení pole závisí na **pořadí fází** (sledu fází). Pokud **prohodíme libovolné dva přívody** k motoru, pole se začne otáčet opačně, a s ním i motor. Na tom je založen **reverzační stykačový obvod**: jeden stykač připojuje motor se sledem L1, L2, L3, druhý se sledem L1, L3, L2.

Prohodit všechny tři fáze „dokola“ (L1 → L2 → L3 → L1) směr nezmění, sled fází zůstane stejný.

## Pulzující pole a jednofázové motory

Jedna cívka napájená jednofázovým proudem vytváří jen **pulzující pole**. Takové pole se dá matematicky rozložit na **dvě točivá pole poloviční velikosti, která se otáčejí proti sobě**. Stojící rotor je oběma poli tažen stejně silně na opačné strany, a proto se **sám nerozběhne**. Pokud ho ale roztočíme rukou, převládne pole otáčející se ve směru pohybu a motor se rozběhne do tohoto směru.

Aby jednofázový motor vytvořil točivé pole sám, musí splnit obě podmínky ze začátku kapitoly. Používá se proto:

- **pomocná fáze**: druhé vinutí posunuté o 90° prostorově, jehož proud je fázově posunutý **kondenzátorem**,
- **stíněný pól**: část pólu je obepnutá závitem nakrátko, ve kterém se indukuje proud a tok pod ním se zpožďuje.

Podrobněji se jednofázovými motory zabývá samostatná kapitola.

## Otázky k opakování

**Jaké dvě podmínky musí být splněny, aby vzniklo točivé magnetické pole?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Musí být alespoň dvě cívky prostorově posunuté a proudy v nich musí být časově (fázově) posunuté. Trojfázová soustava má cívky posunuté o 120° v prostoru a proudy posunuté o 120° v čase.</p>
</details>

---

**Jak se mění velikost výsledného pole třífázového vinutí během otáčení?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Nemění se. Výsledné pole má stálou velikost, 1,5× větší než největší pole jedné cívky. Mění se jen jeho směr.</p>
</details>

---

**Vypočítej synchronní otáčky šestipólového motoru napájeného ze sítě 50 Hz.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Šest pólů znamená p = 3 pólové dvojice. n<sub>s</sub> = 60 · f / p = 60 · 50 / 3 = <b>1000 min⁻¹</b>.</p>
</details>

---

**Na štítku motoru je 2880 min⁻¹. Kolik má motor pólů?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Nejbližší vyšší synchronní otáčky jsou 3000 min⁻¹, tedy p = 1 a motor má <b>2 póly</b>.</p>
</details>

---

**Jaké jsou synchronní otáčky čtyřpólového motoru napájeného frekvenčním měničem na 35 Hz?**

<details>
<summary>Zobrazit odpověď</summary>
<p>n<sub>s</sub> = 60 · 35 / 2 = <b>1050 min⁻¹</b>.</p>
</details>

---

**Jak změníš směr otáčení trojfázového motoru?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Prohodím libovolné dva fázové přívody. Změní se sled fází a pole se začne otáčet opačně.</p>
</details>

---

**Proč se jednofázový motor bez pomocné fáze sám nerozběhne?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Jedna cívka vytváří jen pulzující pole, které lze rozložit na dvě stejně velká pole otáčející se proti sobě. Na stojící rotor působí obě stejně silně opačným směrem, takže výsledný moment je nulový.</p>
</details>

---

**Proč motor napájený z frekvenčního měniče může mít otáčky vyšší než 3000 min⁻¹?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Synchronní otáčky jsou úměrné frekvenci. Pokud měnič dodává frekvenci vyšší než 50 Hz, například 100 Hz, má dvoupólový motor synchronní otáčky 6000 min⁻¹. Motor i poháněné zařízení ale musí být pro takové otáčky mechanicky dimenzované.</p>
</details>

### [Zpět na obsah](../README.md)
