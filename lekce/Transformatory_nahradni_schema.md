<script type="text/javascript" id="MathJax-script" async 
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"> 
</script> 


# Náhradní schéma transformátoru

Nejprve jsme se zabývali ideálním transformátorem, kde pokud uvažujeme ideální materiály a nulové ztráty, jsou výpočty jednoduché. Skutečný transformátor je ale složité zařízení: dvě vinutí spojená jen magneticky přes železné jádro, rozptylové toky, ztráty ve vinutí i v železe. Abychom jeho chování snadno **pochopili a popsali**, nahrazujeme ho jednoduchým elektrickým obvodem, tedy **náhradním schématem**. Na něj pak můžeme použít Kirchhoffovy zákony a nakreslit fázorový diagram.

## Co je náhradní schéma

Náhradní schéma je **model**: obvod složený jen z rezistorů a reaktancí (cívek), který se na svých svorkách chová stejně jako skutečný transformátor.

- každá součástka odpovídá jednomu **fyzikálnímu jevu**,
- z modelu vidíme, kde vznikají ztráty a proč se mění výstupní napětí,
- hodnoty součástek zjistíme dvěma měřeními: **naprázdno** a **nakrátko**.

## Přepočet sekundární strany na primární

Primár a sekundár skutečného transformátoru nejsou **galvanicky spojené** a pracují s různými napětími, např. 22 000 V a 400 V. Kdybychom je ve schématu jen spojili drátem, byla by to chyba. Proto **sekundární veličiny přepočítáme na primární stranu**, jako by měl sekundár stejný počet závitů jako primár ($$N_2' = N_1$$). Přepočtené veličiny značíme **čárkou**: $$U_2'$$, $$I_2'$$, $$R_2'$$...

Přepočet využívá převod transformátoru a musí splnit jedinou podmínku: **výkony a ztráty se přepočtem nesmí změnit**.

| Veličina | Přepočet | Proč |
|---|---|---|
| napětí | $$U_2' = p \cdot U_2$$ | napětí se transformuje jako počet závitů |
| proud | $$I_2' = \dfrac{I_2}{p}$$ | aby zůstal stejný výkon $$U_2' I_2' = U_2 I_2$$ |
| odpor | $$R_2' = p^2 \cdot R_2$$ | aby zůstaly stejné ztráty $$R_2' I_2'^2 = R_2 I_2^2$$ |
| reaktance | $$X_{2\sigma}' = p^2 \cdot X_{2\sigma}$$ | stejný jalový výkon |
| impedance zátěže | $$Z_z' = p^2 \cdot Z_z$$ | stejně jako odpor: $$Z = U/I$$, tedy $$p \cdot p$$ |

Náhradní schéma se kreslí pro **jednu fázi**.

<img width="800" alt="Úplné náhradní schéma transformátoru (T-článek)" src="../files/trafo_nahradni_schema_T.svg" />

## Co představují jednotlivé součástky

| Součástka | Fyzikální jev | Co způsobuje |
|---|---|---|
| **R₁**, **R₂′** | odpor vodičů primárního a sekundárního vinutí | **ztráty ve vinutí** (v mědi) $$\Delta P_{Cu}$$, rostou se zatížením |
| **X₁σ**, **X₂σ′** | **rozptylový tok**: část toku se uzavírá vzduchem kolem jednoho vinutí a neprochází druhým | **úbytek napětí** při zatížení, omezuje zkratový proud |
| **R_Fe** | hysterezní ztráty a ztráty vířivými proudy v jádře | **ztráty v železe** $$\Delta P_{Fe}$$, nezávisí na zatížení |
| **X_μ** | **magnetování jádra**, vytváří hlavní tok Φ | odběr magnetizačního (jalového) proudu |


## Rovnice náhradního schématu

Pro náhradní schéma napíšeme Kirchhoffovy zákony.

**II. Kirchhoffův zákon (smyčky):**

a) primární smyčka: napětí zdroje se rozdělí na úbytky na primárním vinutí a indukované napětí

$$
\large \overline{U}_1 = \Delta\overline{U}_{R1} + \Delta\overline{U}_{X\sigma1} + \overline{U}_i
$$

b) sekundární smyčka: indukované napětí se rozdělí na úbytky na sekundárním vinutí a výstupní napětí

$$
\large \overline{U}_i = \Delta\overline{U}_{R2}' + \Delta\overline{U}_{X\sigma2}' + \overline{U}_2'
$$

**I. Kirchhoffův zákon (uzly):**

A) uzel, kde se primární proud dělí na proud jádrem a proud do sekundáru

$$
\large \overline{I}_1 = \overline{I}_0 + \overline{I}_2'
$$

B) uzel v příčné větvi, kde se proud naprázdno dělí na činnou a magnetizační složku

$$
\large \overline{I}_0 = \overline{I}_\mu + \overline{I}_{Fe}
$$

Tyto čtyři rovnice platí vždy. V jednotlivých provozních stavech jsou některé veličiny nulové, a rovnice se proto zjednoduší. U každého stavu postupujeme stejně:

1. Napíšeme, **co je nulové** (proud, nebo napětí).
2. **Škrtneme úbytky**, které tím zmizí.
3. Napíšeme **zbylé rovnice**.
4. Podle nich nakreslíme **fázorový diagram**.

---

## Stav naprázdno

Transformátor je připojený k síti, ale **na sekundár není připojena žádná zátěž**. Transformátor přesto odebírá malý **proud naprázdno** $$I_0$$. Ten magnetuje jádro, tedy vytváří hlavní magnetický tok, a pokrývá ztráty v železe. Takto pracuje například distribuční transformátor v noci, když skoro nic neodebírá.

<img width="800" alt="Náhradní schéma ve stavu naprázdno" src="../files/trafo_naprazdno_schema.svg" />

Na primár je připojeno **jmenovité napětí** a sekundár je **rozpojený**.

**1. Co je nulové:** sekundárem neteče proud

$$
\large \overline{I}_2' = 0
$$

**2. Co zmizí:** bez proudu nejsou na sekundárním vinutí úbytky

$$
\large \Delta\overline{U}_{R2}' = 0, \qquad \Delta\overline{U}_{X\sigma2}' = 0
$$

**3. Zbylé rovnice:**

$$
\large \Rightarrow \quad \overline{I}_1 = \overline{I}_0, \qquad \overline{U}_2' = \overline{U}_i
$$

$$
\large \Delta\overline{U}_{R1} + \Delta\overline{U}_{X\sigma1} + \overline{U}_i = \overline{U}_1
$$

$$
\large \overline{I}_0 = \overline{I}_\mu + \overline{I}_{Fe}
$$

Proud naprázdno je malý (0,5 až 10 % jmenovitého proudu), proto jsou malé i úbytky na primáru a platí $$\overline{U}_1 \approx \overline{U}_i$$.

**4. Fázorový diagram – postup kreslení:**

1. Fázor $$\overline{U}_i$$ nakreslíme vodorovně (do reálné osy).
2. $$\overline{I}_{Fe}$$ kreslíme **ve fázi** s $$\overline{U}_i$$ (vodorovně, krátký).
3. $$\overline{I}_\mu$$ kreslíme **o 90° zpožděný** za $$\overline{U}_i$$ (svisle dolů).
4. $$\overline{I}_0$$ je jejich součet (úhlopříčka obdélníku).
5. Na konec $$\overline{U}_i$$ navážeme $$\Delta\overline{U}_{R1}$$ **rovnoběžně s** $$\overline{I}_0$$.
6. Na něj navážeme $$\Delta\overline{U}_{X\sigma1}$$ **kolmo na** $$\overline{I}_0$$ (o 90° napřed).
7. Fázor $$\overline{U}_1$$ vede od počátku ke konci posledního úbytku.

Úbytky se v diagramu kreslí **zvětšené**, aby byly vidět. Ve skutečnosti je $$\overline{U}_1$$ téměř stejné jako $$\overline{U}_i$$.

<img width="600" alt="Fázorový diagram naprázdno" src="../files/trafo_fazor_naprazdno.svg" />

### Měření naprázdno

**Jak se měří:**

- Primár připojíme přes **regulovatelný zdroj** (např. regulační autotransformátor) a nastavíme **jmenovité napětí** $$U_{1n}$$.
- Sekundár necháme **rozpojený**. Připojíme na něj jen voltmetr, který má velký odpor a téměř neodebírá proud.
- Na primáru měříme **napětí** $$U_1$$, **proud** $$I_0$$ a **příkon** $$P_0$$ (wattmetrem). Na sekundáru měříme **napětí** $$U_{20}$$.
- Často měříme pro několik napětí (např. od 0,5 do 1,1 $$U_{1n}$$) a sestrojíme **charakteristiky naprázdno** $$I_0 = f(U_1)$$ a $$P_0 = f(U_1)$$.

**Co je výstupem měření:**

| Výsledek | Výpočet | Poznámka |
|---|---|---|
| převod | $$p = \dfrac{U_1}{U_{20}}$$ | sekundárem neteče proud, takže nejsou úbytky |
| proud naprázdno | $$i_0 = \dfrac{I_0}{I_{1n}} \cdot 100\ \%$$ | obvykle 0,5 až 10 % |
| **ztráty v železe** | $$\Delta P_{Fe} \approx P_0$$ | ztráty ve vinutí $$R_1 I_0^2$$ jsou při malém proudu zanedbatelné |
| účiník naprázdno | $$\cos\varphi_0 = \dfrac{P_0}{U_1 I_0}$$ | malý, proud je převážně magnetizační |
| prvky příčné větve | $$R_{Fe} = \dfrac{U_1^2}{P_0}, \quad X_\mu = \dfrac{U_1}{I_0 \sin\varphi_0}$$ | používáme $$U_1 \approx U_i$$ |

Ztráty v železe závisí na napětí a frekvenci, ne na zatížení. Proto je stačí změřit **jednou při jmenovitém napětí** a platí pro jakékoli zatížení.

---

## Stav nakrátko

**Sekundární svorky jsou spojené vodičem s téměř nulovým odporem**, výstupní napětí je proto nulové. Proud vinutími omezují jen malé odpory a rozptylové reaktance obou vinutí. Proto stačí malé napětí na primáru, aby tekl velký proud.

<img width="800" alt="Náhradní schéma ve stavu nakrátko" src="../files/trafo_nakratko_schema.svg" />

Sekundární svorky jsou **spojené nakrátko**. Rozlišujeme:

1. **Provozní zkrat** (porucha): na primáru je plné napětí a teče **zkratový proud**, mnohonásobně větší než jmenovitý. Transformátor musí odpojit ochrany.
2. **Měření nakrátko** (zkouška): napětí zvyšujeme od nuly jen tak, aby tekl **jmenovitý proud**. Toto malé napětí je **napětí nakrátko** $$\overline{U}_k$$.

**1. Co je nulové:** výstupní napětí

$$
\large \overline{U}_2' = 0
$$

Napětí $$\overline{U}_k$$ je malé, proto je malé i $$\overline{U}_i$$ a proud jádrem je zanedbatelný:

$$
\large \overline{I}_0 \approx 0 \quad \Rightarrow \quad \overline{I}_1 = \overline{I}_2' = \overline{I}_k
$$

**2. Co zmizí:** příčnou větev můžeme vynechat. Zbudou jen podélné prvky obou vinutí, kterými teče stejný proud.

### Napětí nakrátko

**Napětí nakrátko** $$U_k$$ je napětí, které musíme přivést na primár při **sekundáru spojeném nakrátko**, aby vinutími tekl **jmenovitý proud**. Udává se v procentech jmenovitého napětí a je uvedeno na štítku transformátoru:

$$
\large u_k = \frac{U_k}{U_{1n}} \cdot 100\ \%
$$

Napětí nakrátko je vlastně **úbytek napětí na podélných prvcích** (R₁, X₁σ, R₂′, X₂σ′) při jmenovitém proudu. Říká tedy, jak „měkký“ nebo „tvrdý“ je transformátor:

- **malé $$u_k$$** znamená malý úbytek napětí při zatížení (napětí se se zátěží málo mění), ale **velký zkratový proud**,
- **velké $$u_k$$** znamená větší úbytek napětí, ale zkratový proud je omezený.

Ustálený zkratový proud při plném napětí určíme přímo z $$u_k$$:

$$
\large I_{kz} = I_n \cdot \frac{100\ \%}{u_k}
$$

Příklad: distribuční transformátor s $$u_k = 4\ \%$$ má zkratový proud $$I_{kz} = 100/4 \cdot I_n = 25\, I_n$$.

Typické hodnoty: malé transformátory do 1 kVA mají $$u_k$$ přibližně 5 až 15 %, distribuční transformátory 4 až 6 %, velké přenosové 10 až 15 %. Svařovací transformátory mají $$u_k$$ záměrně velké, aby zkrat elektrodou nebyl nebezpečný. Transformátory pro **paralelní chod** musí mít $$u_k$$ přibližně stejné.

### Měření nakrátko

**Jak se měří:**

- Sekundár **spojíme nakrátko** silným vodičem (případně přes ampérmetr).
- Primár připojíme přes **regulovatelný zdroj** a napětí zvyšujeme **pozvolna od nuly**. Při jmenovitém napětí by tekl zkratový proud a transformátor by se poškodil.
- Napětí zvyšujeme, dokud primárem neteče **jmenovitý proud** $$I_{1n}$$.
- Měříme **napětí** $$U_k$$, **proud** $$I_k$$ a **příkon** $$P_k$$ (wattmetrem). Měříme rychle, aby se vinutí nezahřálo, a zapíšeme **teplotu vinutí**.

**Co je výstupem měření:**

| Výsledek | Výpočet | Poznámka |
|---|---|---|
| **napětí nakrátko** | $$u_k = \dfrac{U_k}{U_{1n}} \cdot 100\ \%$$ | údaj na štítku |
| **ztráty ve vinutí** při jmenovitém proudu | $$\Delta P_{Cu,n} \approx P_k$$ | napětí je malé, ztráty v železe jsou zanedbatelné |
| účiník nakrátko | $$\cos\varphi_k = \dfrac{P_k}{U_k I_k}$$ | |
| impedance nakrátko | $$Z_k = \dfrac{U_k}{I_k}$$ | |
| odpor nakrátko | $$R_k = \dfrac{P_k}{I_k^2} = R_1 + R_2'$$ | |
| reaktance nakrátko | $$X_k = \sqrt{Z_k^2 - R_k^2} = X_{1\sigma} + X_{2\sigma}'$$ | |

Změřené ztráty ve vinutí přepočítáme na **provozní teplotu** (obvykle 75 °C), protože odpor mědi roste s teplotou. Podrobněji je to popsáno v kapitole o ztrátách.

---


## Zatěžovací charakteristika

**Zatěžovací charakteristika** ukazuje, jak se mění výstupní napětí $$U_2$$ se zatěžovacím proudem $$I_2$$ při stálém napětí $$U_1$$ a stálém účiníku zátěže.

Proud zátěže teče podélnými prvky (R₁, X₁σ, R₂′, X₂σ′) a vytváří na nich úbytek napětí. Úbytek se k výstupnímu napětí přičítá **fázorově**, proto záleží na **charakteru zátěže**:

- **induktivní zátěž**: napětí klesá nejvíce, protože úbytek na rozptylové reaktanci má velkou složku ve směru $$\overline{U}_2'$$,
- **činná zátěž**: napětí klesá méně,
- **kapacitní zátěž**: napětí může se zatížením dokonce **stoupat**.

Vodorovná přímka patří **ideálnímu transformátoru** (bez odporů a bez rozptylu). Pokles napětí nezpůsobují jen ztráty: velkou část úbytku tvoří rozptylová reaktance, na které se činný výkon neztrácí.

<img width="760" alt="Zatěžovací charakteristika pro různé cos φ" src="../files/trafo_zatezovaci_charakteristika.svg" />

Charakteristika **není přesně přímka**, při konstantním cos φ je to část elipsy. Do jmenovitého proudu je ale úbytek malý (jednotky procent) a křivku lze nahradit přímkou. Proto se úbytek počítá přibližným vzorcem:

$$
\large \Delta u \approx \beta \,(u_R \cos\varphi + u_X \sin\varphi)
$$

kde $$\beta = I_2 / I_{2n}$$ je zatížení. Pro kapacitní zátěž dosazujeme $$\sin\varphi$$ záporný.

## Shrnutí tří stavů

| | Naprázdno | Nakrátko (měření) | Při zatížení |
|---|---|---|---|
| sekundár | rozpojený | zkratovaný | připojena zátěž |
| co je nulové | $$\overline{I}_2' = 0$$ | $$\overline{U}_2' = 0$$, $$\overline{I}_0 \approx 0$$ | nic |
| co zanedbáme | úbytky na primáru | příčnou větev (jádro) | nic |
| co dokážeme spočítat | převod, ztráty v železe | $$u_k$$, ztráty ve vinutí | úbytek napětí, účinnost |

## Kontrolní otázky

1. Co je náhradní schéma a proč ho používáme?
1. Které součástky tvoří podélnou a které příčnou větev? Jaký fyzikální jev představuje každá z nich?
1. Proč musíme sekundární veličiny přepočítat na primár?
1. Jakým směrem kreslíme ve fázorovém diagramu úbytek napětí na rezistoru a jakým na reaktanci?
1. Napište rovnice podle II. Kirchhoffova zákona pro primární a sekundární smyčku.
1. Která veličina je nulová ve stavu naprázdno? Jak se tím zjednoduší rovnice?
1. Proč při měření naprázdno považujeme celý příkon za ztráty v železe?
1. Proč nemůžeme měřit nakrátko při jmenovitém napětí? Co je napětí nakrátko?

### [Zpět na obsah](../README.md)
