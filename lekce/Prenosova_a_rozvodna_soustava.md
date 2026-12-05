<script type="text/javascript" id="MathJax-script" async 
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"> 
</script> 


# Přenos a rozvod elektrické energie

Elektrická energie se od elektráren ke spotřebitelům dostává po **vedeních** přes **transformovny a rozvodny**, kde se mění napětí a kde se vedení navzájem propojují.

- **Přenosová soustava** (400 kV a 220 kV) přenáší velké výkony na velké vzdálenosti a propojuje elektrárny, velké transformovny a sousední státy. V ČR ji provozuje **ČEPS**.
- **Distribuční (rozvodná) soustava** (110 kV, 22 kV a 35 kV, 0,4 kV) rozvádí energii k odběratelům. Provozují ji distributoři v jednotlivých regionech.

## Venkovní a kabelová vedení

| | Venkovní vedení | Kabelové vedení |
|---|---|---|
| provedení | holé vodiče zavěšené na izolátorech na stožárech, izoluje je vzduch | izolované vodiče uložené v zemi, v kabelových kanálech nebo tunelech |
| cena | výrazně levnější | při vysokém napětí mnohonásobně dražší |
| poruchy | ohrožuje je vítr, námraza, blesk, padající stromy; poruchy se ale rychle najdou a opraví | chráněné před počasím; porucha se hůře hledá a opravuje |
| použití | přenosová soustava, většina sítí 110 kV a 22 kV mimo města | města, průmyslové areály, sítě NN, místa, kde nelze postavit stožáry |

## Vodiče venkovních vedení – lano AlFe

Vodiče venkovních vedení musí dobře vést proud a zároveň vydržet velkou **mechanickou sílu**: vlastní tíhu mezi stožáry vzdálenými stovky metrů, vítr a námrazu. Proto se používají **kombinovaná lana AlFe** (hliník + ocel):

<img width="860" alt="Řez lanem AlFe6" src="../files/alfe6.svg" />

- **ocelové jádro** z pozinkovaných drátů zajišťuje **pevnost**,
- **hliníkové dráty** ve vrstvách kolem jádra **vedou proud**. Hliník je lehký a levný a při střídavém proudu teče proud hlavně v povrchových vrstvách (povrchový jev), takže ocelové jádro proud téměř nevede.

**Číslo za označením AlFe** udává přibližný **poměr průřezů hliníku a oceli**. Lano **AlFe6** má hliníku asi **6× větší průřez** než oceli, např. lano 240/40 má 240 mm² hliníku a 40 mm² oceli. Lana s menším číslem (AlFe4, AlFe3) mají více oceli a používají se pro dlouhá rozpětí, např. přes řeky a údolí.

## Svazkové vodiče

U vedení 220 kV a 400 kV tvoří jednu fázi **svazek 2, 3 nebo 4 vodičů**, které drží ve vzdálenosti asi 40 cm od sebe **distanční rozpěrky**. V ČR se na vedeních 400 kV používají nejčastěji **svazky tří vodičů AlFe**.

<img width="860" alt="Svazkové vodiče" src="../files/svazkove_vodice.svg" />

Důvody použití svazkových vodičů:

- **omezení koróny** – na povrchu tenkého vodiče s vysokým napětím je velmi silné elektrické pole, vzduch se kolem něj ionizuje a vzniká **koróna**: praskání, světélkování, **ztráty energie** a rušení rádiového příjmu. Svazek se chová jako jeden vodič s velkým průměrem, elektrické pole na jeho povrchu je slabší a koróna se omezí,
- **menší indukčnost** vedení, a tím menší úbytek napětí a větší **přenosová schopnost**,
- **větší celkový průřez** při menším povrchovém jevu, lepší chlazení vodičů,
- více tenčích vodičů se snáz vyrábí, montuje a natahuje než jeden velmi tlustý.

Aby byly indukčnosti všech tří fází na dlouhém vedení stejné, fáze se ve stožárech po určité vzdálenosti **vzájemně prohazují** (transpozice vedení).

## Stožáry

Stožáry nesou vodiče a udržují předepsané vzdálenosti vodičů od země a mezi sebou. Pro vysoká napětí jsou **ocelové příhradové**, pro VN a NN také **betonové a dřevěné**. Podle funkce rozlišujeme stožáry **nosné** (na rovných úsecích), **kotevní a rohové** (zachycují tah vodičů na koncích úseků a v lomech trasy) a **odbočné**.

Podle tvaru (rozmístění vodičů) se stožáry pojmenovávají:

<img width="960" alt="Typy stožárů venkovních vedení" src="../files/stozary.svg" />

| Tvar | Popis | Použití |
|---|---|---|
| **portál** | dva sloupy a příčník, vodiče vedle sebe ve vodorovné rovině | rozvodny, VN |
| **jedle** | tři konzoly nad sebou, nahoru se zužují | dvojitá vedení 110 kV, 220 kV |
| **soudek** | tři konzoly, prostřední nejširší | dvojitá vedení 110 kV, 220 kV |
| **donau** | dvě konzoly: nahoře kratší se dvěma vodiči, dole delší se čtyřmi vodiči | dvojitá vedení 110 kV a 220 kV, nejčastější tvar |
| **delta** | vodiče vedle sebe v jedné rovině, hlava stožáru tvaru V | jednoduchá vedení 400 kV |
| **kočka** | prostřední fáze uprostřed „okna“ v hlavě stožáru, krajní fáze na bocích (hlava připomíná kočičí hlavu) | jednoduchá vedení 400 kV |

Na vrcholu stožárů vysokých napětí jsou **zemnicí lana**. Chrání vodiče před přímým zásahem blesku a často obsahují optická vlákna pro komunikaci (lano OPGW).

**Izolátory** oddělují vodiče od uzemněného stožáru. Jsou **porcelánové, skleněné nebo kompozitní** (silikon na skelném vlákně). Pro vysoká napětí se skládají do **závěsů** – čím vyšší napětí, tím delší závěs. Podle uchycení jsou **podpěrné** (vodič leží na izolátoru, nižší napětí) a **závěsné**.

## Rozvodny a transformovny

**Rozvodna** je místo, kde se vedení propojují a kde se elektrická energie rozděluje do dalších vedení. **Transformovna** je rozvodna s transformátory, ve které se mění napětí (např. 400/110 kV, 110/22 kV).

Hlavní části rozvodny:

- **přípojnice** – vodiče (lana nebo trubky), ke kterým se připojují všechna vedení a transformátory. Větší rozvodny mají **dvě nebo více soustav přípojnic** (např. HRA a HRB), aby šlo kterékoli vedení přepojit a údržbu provádět bez přerušení dodávky,
- **pole** – každé vedení nebo transformátor má vlastní pole s **odpojovači, výkonovým vypínačem, měřicími transformátory proudu a napětí a svodiči přepětí**,
- **ochrany a řídicí systém** – vyhodnocují poruchy a ovládají vypínače, většina rozvoden je řízena dálkově.

Rozvodny mohou být **venkovní** (vzduch jako izolace, potřebují velkou plochu) nebo **zapouzdřené** plynem SF₆ (**GIS**), které zabírají jen zlomek plochy a staví se ve městech. V distribuci NN se používají **distribuční trafostanice 22/0,4 kV** – stožárové, kioskové nebo zděné.

## Otázky k opakování

**Jaký je rozdíl mezi přenosovou a distribuční soustavou?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Přenosová soustava (400 a 220 kV) přenáší velké výkony na velké vzdálenosti a propojuje elektrárny se sousedními státy, provozuje ji ČEPS. Distribuční soustava (110 kV, 22 kV, 0,4 kV) rozvádí energii k jednotlivým odběratelům, provozují ji regionální distributoři.</p>
</details>

---

**Porovnej venkovní a kabelové vedení.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Venkovní vedení je levnější, poruchy se rychle najdou a opraví, ale ohrožuje ho počasí a zabírá prostor. Kabelové vedení je chráněné a nezabírá prostor nad zemí, ale je mnohem dražší a poruchy se hůře hledají. Kabely se používají hlavně ve městech a v sítích NN.</p>
</details>

---

**Popiš lano AlFe6. Co znamená číslo 6?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Kombinované lano s ocelovým jádrem (pevnost) a hliníkovými dráty kolem jádra (vedou proud). Číslo 6 znamená, že průřez hliníku je asi 6× větší než průřez oceli, např. 240/40 mm².</p>
</details>

---

**Proč ocelové jádro lana AlFe téměř nevede proud?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Ocel má mnohem větší rezistivitu než hliník a střídavý proud se vlivem povrchového jevu soustřeďuje do vnějších vrstev vodiče, tedy do hliníku.</p>
</details>

---

**Co je svazkový vodič a proč se používá?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Jedna fáze tvořená 2 až 4 vodiči drženými distančními rozpěrkami ve vzdálenosti asi 40 cm. Svazek se chová jako vodič velkého průměru: omezuje korónu (ztráty a rušení), zmenšuje indukčnost vedení a zvětšuje jeho přenosovou schopnost.</p>
</details>

---

**Co je koróna a jaké má následky?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Ionizace vzduchu v silném elektrickém poli na povrchu vodiče vysokého napětí. Projevuje se praskáním a světélkováním, způsobuje ztráty energie a rušení rádiového příjmu.</p>
</details>

---

**Vyjmenuj tvary stožárů a uveď, pro jaká napětí se používají.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Portál (rozvodny, VN), jedle a soudek (dvojitá vedení 110 a 220 kV), donau (dvojitá vedení 110 a 220 kV), delta a kočka (vedení 400 kV).</p>
</details>

---

**K čemu slouží zemnicí lano na vrcholu stožáru?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Chrání fázové vodiče před přímým zásahem blesku a odvádí bleskový proud přes stožáry do země. Často obsahuje i optická vlákna pro komunikaci.</p>
</details>

---

**Jaký je rozdíl mezi rozvodnou a transformovnou? Proč mají velké rozvodny dvě soustavy přípojnic?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Rozvodna propojuje vedení a rozděluje energii, transformovna navíc obsahuje transformátory, které mění napětí. Dvě soustavy přípojnic umožňují přepojit vedení z jedné soustavy na druhou a provádět údržbu nebo odstraňovat poruchy bez přerušení dodávky.</p>
</details>

### [Zpět na obsah](../README.md)
