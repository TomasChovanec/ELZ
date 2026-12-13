<script type="text/javascript" id="MathJax-script" async 
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"> 
</script> 


# Zapojení vinutí, hodinový úhel, paralelní chod transformátorů

Třífázový transformátor má na každé straně tři vinutí a ta můžeme zapojit různými způsoby. Zapojení určuje, jaká napětí transformátor poskytuje (u hvězdy fázové i sdružené, u trojúhelníku jen sdružené), jak snáší nesymetrickou zátěž a také o kolik je výstupní napětí **fázově posunuté** proti vstupnímu. Tento posun vyjadřuje **hodinový úhel**, který musíme znát, když chceme transformátory spojovat paralelně.


## Značení zapojení transformátoru

Způsoby zapojení vinutí (hvězda, trojúhelník, lomená hvězda) jsou popsané v kapitole [Vinutí transformátoru](Transformatory_elektricky_obvod.md). Zapojení obou stran transformátoru spolu s hodinovým úhlem zapisujeme zkratkou, například **Dyn1**:

| Část | Význam | V příkladu Dyn1 |
|---|---|---|
| velké písmeno | zapojení vinutí **vyššího napětí** (VN): **Y** hvězda, **D** trojúhelník, **Z** lomená hvězda | **D**: VN do trojúhelníku |
| malé písmeno | zapojení vinutí **nižšího napětí** (NN): **y**, **d**, **z** | **y**: NN do hvězdy |
| **N** / **n** | uzel hvězdy je vyvedený na svorku (lze připojit nulový vodič) | **n**: vyvedený uzel na straně NN |
| číslo | **hodinový úhel** | **1**: NN je zpožděné o 1 × 30° = 30° |


## Hodinový úhel

Hodinový úhel udává, **o kolik je fázor napětí strany NN zpožděný za odpovídajícím fázorem strany VN**. Posun je vždy násobkem 30°, a proto ho vyjadřujeme číslem **0 až 11**, stejně jako hodiny na ciferníku (12 hodin × 30° = 360°).

<img width="800" alt="Trojsloupkové jádro s cívkami primáru a sekundáru na sloupcích U, V, W a totéž ve schématu" src="../files/trafo_civky_na_sloupcich.svg" />

U zapojení **Yy0** je každá cívka NN navinutá na stejném sloupku jako cívka VN a napětí na ní je ve fázi s fázovým napětím VN. Fáze se nemění, posun je 0°. Pokud prohodíme začátky a konce cívek na jedné straně, napětí se obrátí a k posunu se přičte **180°** a dostaneme zapojení Yy6. 

U zapojení **Dy** je cívka VN na sloupku připojená mezi dva vodiče, tedy na **sdružené napětí** (například mezi U a V). Napětí cívky NN na stejném sloupku je s tímto sdruženým napětím ve fázi. Sdružené napětí je ale vůči fázovému napětí posunuté o **30°**. Proto má výstupní fázové napětí vůči vstupnímu fázovému posun 30°. 

Na tom, jestli trojúhelník uzavřeme jako U–V nebo U–W, závisí, zda posun bude +30°, nebo −30°. Pokud navíc prohodíme začátky a konce cívek na jedné straně, napětí se obrátí a k posunu se přičte 180°. Proto existuje Dyn1 i Dyn7, Dyn11 i Dyn5.

$$
\large \text{fázový posun} = \text{hodinový úhel} \times 30°
$$

<img width="800" alt="Zapojení vinutí a fázorové diagramy transformátorů Yy0, Yy6, Dy1 a Dy11" src="../files/trafo_hodinovy_uhel.svg" />

### Proč je sdružené napětí posunuté o 30° proti fázovému

Sdružené napětí je **rozdíl dvou fázových napětí**, například U<sub>UV</sub> = U<sub>U</sub> − U<sub>V</sub>. Odečíst fázor U<sub>V</sub> znamená přičíst fázor −U<sub>V</sub>, tedy U<sub>V</sub> otočený o 180°.

Fázory U<sub>U</sub> a −U<sub>V</sub> mají stejnou velikost a svírají úhel **60°** (120° − 180° = −60°). Jejich součet je úhlopříčka kosočtverce, a proto leží **přesně v polovině** mezi nimi, tedy **30°** od fázoru U<sub>U</sub>.

Stejný vektor posunutý na konce fázorů tvoří stranu trojúhelníku mezi vrcholy V a U. Konce fázorů U<sub>U</sub> a U<sub>V</sub> spolu se společným počátkem tvoří rovnoramenný trojúhelník s úhlem 120° u vrcholu, takže úhly u základny jsou (180° − 120°) / 2 = 30°. Ze stejného trojúhelníku plyne i velikost sdruženého napětí:

$$
U_s = 2 \cdot U_f \cdot \cos 30° = \sqrt{3} \cdot U_f
$$

<img width="640" alt="Sdružené napětí U_UV jako součet U_U a −U_V, posunuté o 30° proti fázovému napětí U_U" src="../files/sdruzene_napeti_30.svg" />

## Nesymetrické zatížení: proč distribuční trafa zapojujeme Dyn, a ne Yyn

V síti nízkého napětí je spousta jednofázových spotřebičů zapojených mezi fázi a nulový vodič, takže zatížení fází není nikdy úplně stejné. Jak transformátor takovou nesymetrii snese, záleží na zapojení strany VN. Nejlépe je to vidět na krajním případu: zatížíme jen fázi **u**.

<img width="800" alt="Proudy ve vinutí transformátoru Yyn a Dyn při jednofázové zátěži mezi fází u a nulovým vodičem" src="../files/trafo_nesymetricka_zatez.svg" />

*I<sub>1</sub> je proud v primárním vinutí (VN), I<sub>2</sub> proud v sekundárním vinutí (NN).*

### Yyn

Zátěží teče proud **I<sub>2</sub>** jen cívkou NN na sloupku U. Na straně VN ale uzel hvězdy není vyvedený, takže proud **I<sub>1</sub>**, který přiteče vodičem U, se musí **vrátit vodiči V a W**, tedy přes cívky na sloupcích V a W. Na těchto sloupcích ale cívky NN nevedou žádný proud, který by účinek primárního proudu vyrovnal. Důsledkem je, že napětí zatížené fáze **u** klesne a napětí fází **v** a **w** naopak stoupne. Zatížení jedné fáze tak ovlivní i zbylé dvě a spotřebiče na nich mohou dostat vyšší napětí, než je jmenovité.

Proto se u zapojení Yyn smí nulový vodič zatěžovat jen malým proudem, řádově **jednotky procent** jmenovitého proudu (6 až 10 %).

### Dyn

Cívka VN na sloupku U je připojená mezi vodiče U a V. Proud **I<sub>1</sub>** teče jen touto cívkou a do sítě VN se vrací vodičem V. Na sloupku U se magnetická napětí primáru a sekundáru **vyrovnají** a na sloupcích V a W neteče proud v žádném vinutí.

Klesne jen napětí zatížené fáze **u**, a to o obvyklý úbytek na impedanci nakrátko, stejně jako při souměrném zatížení. Nulový vodič lze proto zatěžovat i velkým proudem. To je hlavní důvod, proč jsou distribuční transformátory 22/0,4 kV v ČR zapojené **Dyn1**.

## Paralelní chod transformátorů

Když výkon jednoho transformátoru nestačí nebo když chceme zajistit, aby při poruše či údržbě jednoho z nich dodávka pokračovala, spojujeme transformátory **paralelně**: jejich primární svorky jsou připojené na společné přípojnice VN a sekundární na společné přípojnice NN.

### Podmínky paralelního chodu

| Podmínka | Co se stane, když není splněna |
|---|---|
| 1. **stejná jmenovitá napětí** (stejný převod) | sekundární napětí se liší a mezi transformátory teče **vyrovnávací proud** už naprázdno |
| 2. **stejný hodinový úhel** | sekundární napětí jsou fázově posunutá, vyrovnávací proud je **jako při zkratu** |
| 3. **stejný sled fází** a správné propojení svorek | zkrat mezi fázemi |
| 4. **přibližně stejné napětí nakrátko** uₖ (rozdíl nejvýše asi 10 %) | transformátor s menším uₖ se přetěžuje, druhý zůstává nevyužitý |

## Příklad štítku distribučního transformátoru
<img width="600"  alt="image" src="https://github.com/user-attachments/assets/d5ea30da-4a34-4cb5-bc7d-4175d7b90dec" />

*Zdroj obrázku: https://projekty-fotovoltaika.cz/reference/kioskova-trafostanice-policka/*

## Kontrolní otázky

1. Co znamená označení Dyn1? Popište význam každého znaku.
1. Proč vzniká u zapojení Dy fázový posun 30°?
1. Co je hodinový úhel a jak ho znázorníme pomocí hodin?
1. Jaký fázový posun má transformátor Yd11? A Dyn5?
1. Proč při jednofázovém zatížení transformátoru Yyn stoupne napětí nezatížených fází?
1. Proč transformátor Dyn snáší nesymetrickou zátěž lépe než Yyn? Kterými vodiči VN teče proud při zatížení jedné fáze NN?
1. Vyjmenujte podmínky paralelního chodu transformátorů.

### [Zpět na obsah](../README.md)
