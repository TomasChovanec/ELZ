<script type="text/javascript" id="MathJax-script" async 
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"> 
</script> 


# Jednofázové asynchronní motory

Jednofázové asynchronní motory se používají tam, kde není k dispozici trojfázová síť: v domácnostech a menších dílnách. Pohánějí **čerpadla, ventilátory, pračky, kompresory chladniček, kotlová čerpadla, odsavače par** a menší stroje. Vyrábějí se obvykle do výkonu asi 2 až 3 kW.

## Proč se jednofázový motor sám nerozběhne

Jedno vinutí napájené jednofázovým proudem vytváří **pulzující magnetické pole**: pole má stálý směr a mění jen velikost a orientaci (viz kapitola Točivé magnetické pole). Pulzující pole lze rozložit na **dvě stejně velká točivá pole, která se otáčejí proti sobě**.

- **Rotor stojí**: obě pole na něj působí stejně velkým momentem opačným směrem. Výsledný moment je **nulový** a motor se nerozběhne, jen bručí a hřeje se.
- **Rotor se točí**: pole otáčející se ve směru pohybu vytváří větší moment než protiběžné. Motor se rozběhne **tím směrem, kterým jsme ho roztočili**.

Jednofázový motor proto potřebuje **pomocné opatření pro rozběh**, které vytvoří točivé (nebo aspoň eliptické) pole. Musí splnit obě podmínky vzniku točivého pole: **dvě vinutí prostorově posunutá** a **proudy v nich fázově posunuté**.

## Motor s pomocnou fází

Ve statoru jsou dvě vinutí posunutá o 90°: **hlavní (pracovní) vinutí** a **pomocné (rozběhové) vinutí**. Fázový posun proudu v pomocném vinutí se vytvoří:

- **kondenzátorem** – nejčastější řešení, proud kondenzátorem předbíhá napětí, takže posun může být téměř 90° a pole je téměř kruhové,
- **odporem** – pomocné vinutí z tenčího drátu s větším odporem; posun je malý a záběrný moment také (dnes výjimečně).

<img width="900" alt="Zapojení kondenzátorového motoru a Steinmetzova zapojení" src="../files/jf_motory_zapojeni.svg" />

### Druhy kondenzátorových motorů

- **S rozběhovým kondenzátorem** – kondenzátor s velkou kapacitou (desítky až stovky µF) je zapojený jen při rozběhu a po rozběhu ho odpojí **odstředivý spínač** nebo proudové relé. Motor má **velký záběrný moment**. Použití: kompresory, pračky, stroje s těžkým rozběhem.
- **S běhovým (trvale zapojeným) kondenzátorem** – menší kondenzátor (jednotky až desítky µF) zůstává zapojený trvale. Motor běží tišeji, má lepší účiník a účinnost, ale **menší záběrný moment**. Použití: ventilátory, čerpadla, kotlová čerpadla. Je to nejběžnější provedení.
- **S oběma kondenzátory** – velký rozběhový a malý běhový kondenzátor, spojuje výhody obou.

**Změna směru otáčení**: přehodí se vývody **pomocného vinutí** (nebo hlavního, ale ne obou), čímž se fázový posun mezi vinutími obrátí. Prohození přívodů L a N směr nezmění.

Kondenzátor motoru musí být určen **pro střídavé napětí** (motorový kondenzátor, typicky 400 až 450 V AC). Elektrolytický kondenzátor pro stejnosměrné napětí by se zničil.

## Motor se stíněným pólem

Nejjednodušší a nejlevnější jednofázový motor. Stator má **vyniklé póly** a jednu budicí cívku. Část každého pólu je obepnutá **závitem nakrátko** z mědi (stínicí závit).

<img width="520" alt="Motor se stíněným pólem" src="../files/jf_stineny_pol.svg" />

Ve stínicím závitu se indukuje proud, který podle Lenzova zákona **zpožďuje změny toku** pod touto částí pólu. Tok tak nejprve prochází nestíněnou částí pólu a se zpožděním stíněnou částí, pole se „přesouvá“ přes pól směrem ke stíněné části a rotor se točí tímto směrem.

- Výhody: velmi jednoduchý, levný, spolehlivý, bez kondenzátoru a spínače.
- Nevýhody: **velmi malá účinnost** (10 až 30 %), malý záběrný moment, malé výkony (do asi 100 W), směr otáčení nelze změnit přepojením.
- Použití: malé ventilátory, odtoková čerpadla praček a myček, ventilátory v troubách a chladničkách, starší gramofony a hodiny.

## Trojfázový motor v jednofázové síti (Steinmetzovo zapojení)

Trojfázový asynchronní motor lze provozovat i na jednofázové síti. Vinutí se zapojí **do trojúhelníku** a ke třetímu vrcholu se připojí **kondenzátor**, který vytvoří fázově posunutý proud. Motor proto musí mít vinutí na 230 V, tedy štítek **Δ 230 V / Y 400 V**.

- Kapacita běhového kondenzátoru je orientačně **70 µF na 1 kW** výkonu motoru (při 230 V, 50 Hz).
- Motor dává jen asi **60 až 70 %** svého jmenovitého výkonu a má menší záběrný moment. Pro těžší rozběh se přidává rozběhový kondenzátor.
- Směr otáčení se změní tak, že se kondenzátor odpojí od vodiče L a připojí na vodič N (druhý konec zůstane na třetím vrcholu trojúhelníku).
- Použití: kutilské stroje (cirkulárky, brusky, míchačky) v místech bez trojfázové přípojky. Lepší řešení je **jednofázový frekvenční měnič** s trojfázovým výstupem, který dodá plný výkon a umožní řídit otáčky.

## Porovnání s trojfázovým motorem

| Vlastnost | Trojfázový motor | Jednofázový motor |
|---|---|---|
| točivé pole | vzniká přirozeně | jen s pomocnou fází nebo stíněným pólem |
| rozběh | sám | jen s pomocným opatřením |
| výkon stejně velkého motoru | 100 % | přibližně 50 až 70 % |
| účinnost, účiník | lepší | horší |
| chod | klidný, stálý moment | moment pulzuje s dvojnásobnou frekvencí sítě, motor víc vibruje a hlučí |
| cena a složitost | jednodušší | navíc kondenzátor, spínač |

## Otázky k opakování

**Proč se jednofázový asynchronní motor bez pomocného vinutí sám nerozběhne?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Jedno vinutí vytváří jen pulzující pole, které se skládá ze dvou stejně velkých polí otáčejících se proti sobě. Na stojící rotor působí obě stejně velkým momentem opačného směru, výsledný moment je nulový.</p>
</details>

---

**Co se stane, když jednofázový motor bez pomocné fáze roztočíme rukou?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Rozběhne se a bude pracovat ve směru, kterým jsme ho roztočili. Pole otáčející se ve směru pohybu pak vytváří větší moment než protiběžné pole.</p>
</details>

---

**Jaký úkol má kondenzátor v jednofázovém motoru?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Fázově posune proud v pomocném vinutí oproti proudu v hlavním vinutí (až o 90°). Dvě prostorově posunutá vinutí s fázově posunutými proudy vytvoří točivé pole, takže se motor sám rozběhne.</p>
</details>

---

**Jaký je rozdíl mezi rozběhovým a běhovým kondenzátorem?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Rozběhový kondenzátor má velkou kapacitu, dává velký záběrný moment a po rozběhu ho odpojí odstředivý spínač. Běhový kondenzátor má menší kapacitu a je zapojený trvale; motor běží tišeji, s lepším účiníkem, ale má menší záběrný moment.</p>
</details>

---

**Jak změníš směr otáčení kondenzátorového motoru?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Přehodím vývody pomocného (nebo hlavního) vinutí. Prohození přívodů L a N směr nezmění.</p>
</details>

---

**Jak funguje motor se stíněným pólem a proč má malou účinnost?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Část pólu obepíná závit nakrátko. Proud indukovaný v závitu zpožďuje tok pod stíněnou částí pólu, pole se posouvá přes pól a rotor se točí. Účinnost je malá, protože ve stínicím závitu vznikají trvale velké ztráty a vytvořené pole je silně eliptické.</p>
</details>

---

**Jak zapojíš trojfázový motor 0,75 kW, Δ 230 V / Y 400 V do jednofázové sítě? Jak velký kondenzátor použiješ?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Vinutí zapojím do trojúhelníku, dva vrcholy připojím na L a N a mezi L a třetí vrchol zapojím kondenzátor (Steinmetzovo zapojení). Kapacita přibližně 70 µF/kW · 0,75 kW ≈ <b>50 µF</b>, motorový kondenzátor pro střídavé napětí 400 až 450 V. Motor dá jen asi 60 až 70 % výkonu.</p>
</details>

---

**Proč má jednofázový motor menší výkon a horší chod než stejně velký trojfázový?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Jeho pole není dokonale kruhové, protiběžná složka pole brzdí rotor a zvyšuje ztráty. Jednofázový výkon navíc pulzuje s dvojnásobnou frekvencí sítě, takže pulzuje i moment a motor víc vibruje a hlučí.</p>
</details>

### [Zpět na obsah](../README.md)
