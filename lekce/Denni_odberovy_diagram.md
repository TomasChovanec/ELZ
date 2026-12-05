<script type="text/javascript" id="MathJax-script" async 
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"> 
</script> 


# Denní odběrový diagram

**Denní odběrový diagram (DOD)** je graf, který ukazuje, jak se během dne mění **zatížení elektrizační soustavy**, tedy výkon odebíraný všemi spotřebiteli. Podle něj dispečink ČEPS plánuje, které elektrárny budou kdy vyrábět.

## Průběh spotřeby během dne

<img width="900" alt="Denní odběrový diagram a pásma zatížení" src="../files/dod_pasma.svg" />

Typický průběh v pracovní den:

- **v noci** (asi 0 až 5 h) je spotřeba nejmenší – **noční minimum**,
- **ráno** (6 až 8 h) spotřeba prudce roste: začíná práce v továrnách, jezdí doprava, domácnosti vstávají,
- **dopoledne a v poledne** je spotřeba vysoká – **polední maximum** (průmysl, kanceláře, vaření),
- **odpoledne** mírně klesá,
- **večer** (17 až 20 h) přichází **večerní maximum**, v zimě výrazné: svícení, vaření, domácnosti,
- **v noci** spotřeba opět klesá.

Průběh se mění podle **ročního období** (v zimě je spotřeba vyšší a večerní špička výraznější kvůli svícení a vytápění), podle **dne v týdnu** (o víkendu a svátcích je spotřeba menší, chybí průmysl) i podle **počasí**. V ČR se zatížení soustavy pohybuje zhruba od 5 až 6 GW (letní noc) do 10 až 11 GW (zimní špička).

## Pásma zatížení

Plochu pod křivkou dělíme vodorovnými čarami na tři pásma:

| Pásmo | Vymezení | Doba provozu | Požadavky na elektrárny | Elektrárny |
|---|---|---|---|---|
| **základní** | od nuly do denního minima $$P_{min}$$ | **nepřetržitě 24 h** | nízké náklady na palivo, stálý výkon; nemusí rychle měnit výkon | **jaderné**, velké uhelné, průtočné vodní |
| **pološpičkové** | od $$P_{min}$$ do průměrného zatížení | **většinu dne**, v noci útlum | dobrá regulovatelnost, najetí v řádu hodin | **regulovatelné uhelné**, **paroplynové**, teplárny |
| **špičkové** | nad průměrným zatížením | jen **několik hodin denně** | **rychlé najetí** (minuty), výkon lze často měnit; vyšší náklady na palivo nevadí | **přečerpávací vodní**, akumulační vodní, **plynové turbíny**, bateriová úložiště |

Proč se elektrárny dělí do pásem:

- **Jaderná elektrárna** má velmi levné palivo, ale drahou výstavbu. Vyplatí se, jen když běží nepřetržitě na plný výkon. Navíc velké změny výkonu jsou u ní technologicky náročné.
- **Uhelné elektrárny** potřebují k najetí ze studeného stavu mnoho hodin. Mohou ale v určitém rozsahu měnit výkon, proto pracují v základním i pološpičkovém pásmu.
- **Přečerpávací vodní elektrárna** najede na plný výkon za 1 až 2 minuty a umí energii i **akumulovat**: v noci, kdy je elektřiny přebytek, čerpá vodu do horní nádrže, a ve špičce vyrábí.
- **Plynové turbíny** najedou za desítky minut, ale palivo je drahé, proto pracují jen ve špičce.

Přečerpávací elektrárny tak diagram **vyrovnávají**: zvyšují spotřebu v době minima (čerpání) a pokrývají špičky (výroba).

## Vliv fotovoltaiky

S rostoucím výkonem fotovoltaických elektráren se diagram, který musí pokrýt ostatní zdroje, výrazně mění:

- v **poledne** fotovoltaika vyrábí nejvíc a ostatní zdroje musí **snížit výkon** – vzniká polední propad,
- **večer** fotovoltaika přestane vyrábět právě ve chvíli, kdy roste spotřeba. Ostatní zdroje musí **velmi rychle zvýšit výkon**,
- o slunečných víkendech v létě může výroba převýšit spotřebu. Přebytky se ukládají do PVE a baterií, vyvážejí do zahraničí, nebo se výroba musí omezit. Na trhu pak vznikají **záporné ceny elektřiny**.

Graf zatížení zbývajících zdrojů po odečtení fotovoltaiky má tvar připomínající kachnu, proto se mu říká **kachní křivka** (*duck curve*). Soustava s velkým podílem fotovoltaiky potřebuje víc **pružných zdrojů a akumulace**.

## Simulace

<iframe
  src="https://tomaschovanec.github.io/ELZ/files/odberovy_diagram_applet.html"
  width="100%" height="720"
  style="border:0; max-width:920px;"
  loading="lazy"
  title="Simulace denního odběrového diagramu">
</iframe>

V simulaci si vyzkoušejte:

- porovnat **zimní a letní** pracovní den a sledovat, jak se mění pásma a počet nasazených zdrojů,
- přepnout na **víkend** a pozorovat menší spotřebu,
- zvýšit **výkon fotovoltaiky** v létě a sledovat, kdy PVE začnou v poledne čerpat a kdy už je nutné elektřinu vyvážet,
- přepnout na **zataženo** a sledovat, které zdroje musí výpadek slunce nahradit.

## Otázky k opakování

**Co je denní odběrový diagram a k čemu slouží?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Graf průběhu zatížení elektrizační soustavy během dne. Podle něj dispečink plánuje nasazení elektráren tak, aby výroba v každém okamžiku pokryla spotřebu.</p>
</details>

---

**Popiš typický průběh spotřeby během zimního pracovního dne.**

<details>
<summary>Zobrazit odpověď</summary>
<p>V noci je minimum, ráno spotřeba prudce roste, dopoledne a v poledne je vysoká (polední maximum), odpoledne mírně klesá, večer je výrazné večerní maximum (svícení, domácnosti) a v noci spotřeba opět klesá.</p>
</details>

---

**Jak se dělí odběrový diagram na pásma? Jak jsou pásma vymezena?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Základní pásmo od nuly do denního minima, pološpičkové od minima do průměrného zatížení a špičkové nad průměrným zatížením.</p>
</details>

---

**Které elektrárny pracují v základním pásmu a proč?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Jaderné, velké uhelné a průtočné vodní elektrárny. Mají nízké náklady na palivo (vodní žádné) a vyplatí se jim nepřetržitý provoz se stálým výkonem. Jaderné elektrárny navíc nejsou vhodné pro časté změny výkonu.</p>
</details>

---

**Jaké vlastnosti musí mít špičková elektrárna? Uveď příklady.**

<details>
<summary>Zobrazit odpověď</summary>
<p>Musí rychle najet (minuty) a rychle měnit výkon; vyšší cena paliva nevadí, protože běží jen několik hodin denně. Příklady: přečerpávací a akumulační vodní elektrárny, plynové turbíny, bateriová úložiště.</p>
</details>

---

**Jakou roli mají přečerpávací vodní elektrárny v odběrovém diagramu?**

<details>
<summary>Zobrazit odpověď</summary>
<p>Vyrovnávají diagram: v době přebytku (v noci, v poledne při velké výrobě fotovoltaiky) čerpají vodu do horní nádrže a zvyšují spotřebu, ve špičce rychle najedou a vyrábějí.</p>
</details>

---

**Jak ovlivňuje fotovoltaika odběrový diagram ostatních zdrojů?**

<details>
<summary>Zobrazit odpověď</summary>
<p>V poledne musí ostatní zdroje snížit výkon (polední propad), večer, když slunce zapadá a spotřeba roste, musí velmi rychle zvýšit výkon. O slunečných víkendech mohou vznikat přebytky. Soustava proto potřebuje více pružných zdrojů a akumulace.</p>
</details>

### [Zpět na obsah](../README.md)
