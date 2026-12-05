<script type="text/javascript" id="MathJax-script" async 
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"> 
</script> 


# Stejnosměrné stroje – konstrukce, komutátor a dynamo

Stejnosměrné stroje pracují se **stejnosměrným proudem**. Jako **motory** se dříve používaly všude, kde bylo potřeba plynule řídit otáčky (tramvaje, lokomotivy, válcovny, výtahy, obráběcí stroje). Dnes je ve velkých pohonech nahrazují asynchronní a synchronní motory s měniči, ale malé stejnosměrné motory jsou dál všude kolem nás: v **automobilech** (stěrače, okna, ventilátory, startér), hračkách, nářadí a přístrojích. Jako **generátor** se stejnosměrný stroj nazývá **dynamo**.

## Konstrukce

Stejnosměrný stroj má oproti střídavým strojům **opačné uspořádání**: magnetické pole vytváří **stator** a pracovní vinutí je na **rotoru**.

- **Stator** (magnetová kostra) – masivní ocelový prstenec (jho), na kterém jsou:
  - **hlavní póly** s **budicím vinutím**, napájeným stejnosměrným proudem (u malých motorů místo nich **permanentní magnety**),
  - **pomocné (komutační) póly** mezi hlavními póly; zlepšují komutaci a omezují jiskření kartáčů,
  - u velkých strojů **kompenzační vinutí** v drážkách hlavních pólů; ruší reakci kotvy.
- **Rotor – kotva**: svazek z plechů s drážkami, ve kterých je **vinutí kotvy**. Konce cívek jsou připojené k **lamelám komutátoru**.
- **Komutátor**: válec složený z měděných **lamel** vzájemně izolovaných slídou nebo plastem.
- **Kartáče** z uhlíku nebo grafitu (s příměsí mědi), přitlačované pružinami ke komutátoru. Přivádějí proud do kotvy.

<img width="640" alt="Rozebraný malý stejnosměrný motor" src="https://upload.wikimedia.org/wikipedia/commons/0/0d/Brushed_dc_motor_assembly.jpg" />

*Rozebraný malý stejnosměrný motor: kotva s vinutím a komutátorem, kartáče a stator s permanentními magnety. Foto: Iliakriv, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Brushed_dc_motor_assembly.jpg), licence [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).*

Označení svorek: kotva **A1–A2**, pomocné póly **B1–B2**, kompenzační vinutí **C1–C2**, sériové buzení **D1–D2**, derivační buzení **E1–E2**, cizí buzení **F1–F2**.

## Funkce komutátoru

V závitu otáčejícím se v magnetickém poli se indukuje **střídavé napětí**: když závit projde neutrální rovinou, směr pohybu vodičů vůči pólům se obrátí. **Komutátor** připojuje konce závitu ke kartáčům tak, že se **v okamžiku, kdy se mění směr napětí v závitu, prohodí i lamely pod kartáči**. Na kartáčích je proto napětí **stále stejné polarity**.

<img width="900" alt="Funkce komutátoru" src="../files/ss_komutator.svg" />

Na obrázku je motor se dvěma póly a jednou cívkou (strany **a** a **b**). Strana **a** je připojena k lamele **1**, strana **b** k lamele **2**. Kartáč **+** se dotýká vždy horní lamely, kartáč **−** dolní.

- **Poloha 1**: proud teče z kartáče + do lamely 1, stranou a za nákresnu, stranou b zpět a přes lamelu 2 do kartáče −. Na stranu pod pólem N působí síla dolů, na stranu pod pólem S nahoru, rotor se otáčí proti směru hodinových ručiček.
- **Poloha 2** (po půl otáčce): strany cívky si vyměnily místa, ale zároveň se pod kartáči vyměnily i lamely. Proud teď teče stranou b (pod pólem N) za nákresnu a stranou a (pod pólem S) před nákresnu. Vodič pod pólem N má tedy proud **vždy stejným směrem** a moment má stále stejný směr.
- Lamely se pod kartáči přepínají v okamžiku, kdy jsou strany cívky v **neutrální rovině** (mezi póly), kde se v nich neindukuje napětí.

- U **dynama** pracuje komutátor jako **mechanický usměrňovač**: mění střídavé napětí indukované ve vinutí kotvy na stejnosměrné.
- U **motoru** pracuje jako **mechanický střídač**: přepíná směr proudu ve vodičích kotvy tak, aby vodiče pod severním pólem měly vždy proud jedním směrem a pod jižním opačným. Síly pak působí stále stejným směrem otáčení.

Se dvěma lamelami je napětí pulzující. Skutečná kotva má **desítky cívek a lamel**, jejich napětí se sčítají a výsledné napětí je téměř hladké.

Komutátor je nejslabší místo stejnosměrného stroje: kartáče se **opotřebovávají**, na komutátoru vzniká **jiskření**, které ruší rádiový příjem a znemožňuje použití ve výbušném prostředí. Stroj proto potřebuje pravidelnou údržbu.

## Indukované napětí a moment

Ve vinutí kotvy se indukuje napětí úměrné **magnetickému toku** a **otáčkám**:

$$
\large U_i = c \cdot \Phi \cdot \omega
$$

Proud kotvy $$I_a$$ v magnetickém poli vytváří **moment** úměrný toku a proudu:

$$
\large M = c \cdot \Phi \cdot I_a
$$

kde $$c$$ je **konstanta stroje** (závisí na počtu vodičů, pólů a zapojení vinutí), $$\Phi$$ je magnetický tok jednoho pólu a $$\omega = 2\pi n / 60$$ úhlová rychlost. Po vynásobení vidíme, že elektrický výkon kotvy se rovná vnitřnímu mechanickému výkonu: $$U_i \cdot I_a = M \cdot \omega$$.

### Reakce kotvy

Proud kotvy vytváří vlastní magnetické pole, které **deformuje a oslabuje** pole hlavních pólů a posouvá neutrální rovinu. Kartáče pak nepřepínají cívky ve chvíli, kdy je v nich napětí nulové, a **jiskří**. Reakci kotvy omezují **pomocné póly** a **kompenzační vinutí**, zapojené do série s kotvou, takže jejich účinek roste s proudem kotvy.

## Způsoby buzení

Podle toho, jak je budicí vinutí zapojeno vůči kotvě, rozlišujeme:

<img width="900" alt="Způsoby buzení stejnosměrných strojů" src="../files/ss_buzeni.svg" />

- **Cizí buzení** – budicí vinutí napájí samostatný zdroj. Tok nezávisí na zatížení.
- **Derivační (paralelní) buzení** – budicí vinutí je zapojeno **paralelně s kotvou**. Má mnoho závitů tenkého drátu a malý budicí proud.
- **Sériové buzení** – budicí vinutí je zapojeno **do série s kotvou**, protéká jím celý proud kotvy. Má málo závitů silného vodiče.
- **Kompaundní (smíšené) buzení** – stroj má derivační i sériové vinutí.
- **Permanentní magnety** – chovají se jako cizí buzení s konstantním tokem; malé motory.

## Dynamo

Dynamo je stejnosměrný generátor. Roztáčí ho poháněcí stroj a na svorkách kotvy dává stejnosměrné napětí.

$$
\large U = U_i - R_a \cdot I_a
$$

kde $$R_a$$ je odpor obvodu kotvy (vinutí kotvy, kartáče, pomocné póly). Při zatížení napětí klesá o úbytek na $$R_a$$ a o vliv reakce kotvy.

### Samobuzení

Dynamo s derivačním buzením se **budí samo**: v magnetovém obvodu zůstává malý **remanentní magnetismus**, který při roztočení indukuje malé napětí. To prožene malý proud budicím vinutím, tok se zesílí, napětí vzroste a tak dále, až se napětí ustálí. Podmínky samobuzení:

1. magnetový obvod má **remanentní magnetismus**,
2. budicí vinutí je zapojeno tak, aby **remanentní tok zesilovalo**, ne zeslabovalo (správná polarita a směr otáčení),
3. odpor budicího obvodu je **menší než kritický**.

### Zatěžovací (VA) charakteristiky dynam

Zatěžovací charakteristika je závislost **svorkového napětí na zatěžovacím proudu** $$U = f(I)$$ při stálých otáčkách.

<img width="900" alt="Zatěžovací charakteristiky dynam" src="../files/ss_dynamo_charakteristiky.svg" />

- **Cizí buzení**: napětí se zatížením **mírně klesá** (úbytek na $$R_a$$ a reakce kotvy).
- **Derivační buzení**: napětí klesá **víc** než u cizího buzení, protože s poklesem napětí klesá i budicí proud a tok. Při přetížení se charakteristika **zlomí zpět**: proud dosáhne maxima a dál napětí i proud klesají. Při zkratu teče jen malý proud daný remanencí, dynamo se samo **odbudí**.
- **Sériové buzení**: naprázdno má dynamo jen remanentní napětí. Se zatížením roste budicí proud a **napětí roste**. Napětí je silně závislé na zatížení, proto se jako zdroj téměř nepoužívá (dříve jako brzdový generátor nebo zesilovač napětí ve vedení).
- **Kompaundní buzení**: sériové vinutí vyrovnává pokles napětí derivačního dynama. Napětí je **téměř stálé** (při vhodném počtu sériových závitů může i mírně stoupat a vyrovnat úbytek na vedení).

Dnes se stejnosměrné napětí vyrábí téměř výhradně **usměrňovači** z polovodičů; dynama se ve výrobě energie nepoužívají. Jako **tachodynamo** (malé dynamo s permanentními magnety) se ale stále používá ke **snímání otáček**: jeho napětí je přímo úměrné otáčkám.

## Otázky k opakování

**Jaký je rozdíl v uspořádání stejnosměrného stroje a alternátoru?**

<details>
<summary>Zobrazit odpověď</summary>
<p>U stejnosměrného stroje vytváří magnetické pole stator (hlavní póly) a pracovní vinutí je na rotoru (kotva s komutátorem). U alternátoru je budicí vinutí na rotoru a pracovní vinutí na statoru.</p>
</details>

---

**Jaká je funkce komutátoru u dynama a u motoru?**

<details>
<summary>Zobrazit odpověď</summary>
<p>U dynama pracuje jako mechanický usměrňovač: mění střídavé napětí indukované ve vinutí kotvy na stejnosměrné na kartáčích. U motoru pracuje jako mechanický střídač: přepíná směr proudu ve vodičích kotvy, aby síly působily stále stejným směrem otáčení.</p>
</details>

---

**Proč má skutečná kotva mnoho cívek a lamel?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Se dvěma lamelami by napětí silně pulzovalo. Při mnoha cívkách posunutých po obvodu se jejich napětí sčítají a výsledné napětí je téměř hladké. Také moment motoru je rovnoměrnější.</p>
</details>

---

**Na čem závisí indukované napětí a moment stejnosměrného stroje?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Indukované napětí U<sub>i</sub> = c · Φ · ω je úměrné toku a otáčkám. Moment M = c · Φ · I<sub>a</sub> je úměrný toku a proudu kotvy.</p>
</details>

---

**Co je reakce kotvy a jak se omezuje?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Magnetické pole proudu kotvy, které deformuje a oslabuje pole hlavních pólů a posouvá neutrální rovinu, takže kartáče jiskří. Omezuje se pomocnými (komutačními) póly a kompenzačním vinutím zapojenými do série s kotvou.</p>
</details>

---

**Nakresli a popiš způsoby buzení stejnosměrných strojů.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Cizí buzení (budicí vinutí ze samostatného zdroje), derivační (budicí vinutí paralelně s kotvou), sériové (budicí vinutí v sérii s kotvou) a kompaundní (derivační i sériové vinutí). Malé stroje mají permanentní magnety.</p>
</details>

---

**Jaké jsou podmínky samobuzení derivačního dynama?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Remanentní magnetismus magnetového obvodu, správné zapojení budicího vinutí (remanentní tok se zesiluje, ne zeslabuje) a odpor budicího obvodu menší než kritický.</p>
</details>

---

**Porovnej zatěžovací charakteristiky dynama s cizím, derivačním a sériovým buzením.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Cizí buzení: napětí mírně klesá. Derivační: napětí klesá víc (s napětím klesá i buzení), při přetížení se charakteristika zlomí zpět a při zkratu se dynamo odbudí. Sériové: naprázdno jen remanentní napětí, se zatížením napětí roste. Kompaundní: napětí je téměř stálé.</p>
</details>

---

**Proč se dynamo s derivačním buzením při zkratu samo odbudí?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Při zkratu je svorkové napětí nulové, a tím i napětí na budicím vinutí zapojeném paralelně s kotvou. Budicí proud zanikne, zůstane jen remanentní tok a zkratový proud je malý.</p>
</details>

---

**K čemu se dnes používá tachodynamo?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Ke snímání otáček. Malé dynamo s permanentními magnety dává napětí přímo úměrné otáčkám (U<sub>i</sub> = c · Φ · ω při konstantním toku).</p>
</details>

### [Zpět na obsah](../README.md)
