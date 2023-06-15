## 🔎 Analyseren

In deze laatste sprint heb ik geprobeerd om FDND Stack zoveel mogelijk naar een echt werkend product te brengen. Om dit te bereiken heb ik verschillende functionaliteiten toegevoegd. Zo heb ik bijvoorbeeld de applicatie een nieuwe look en feel gegeven, heb ik een detailpagina voor een vraag toegevoegd, heb ik de lay-out van de vragen op de overzichtspagina veranderd en heb ik mijn code zo netjes mogelijk gemaakt, zodat er eventueel later iemand anders aan verder zou kunnen gaan werken.

<hr>

## ✏️ Ontwerpen

### ✍🏼 Analoge schetsen

**Homepagina**:

![thumbnail_IMG_0956](https://github.com/boudewijnbout/lets-jam-webapplicatie/assets/45170095/2b8cc7e8-1899-413a-8f0f-2aeb13cbac26)

**Detailpagina**:

![thumbnail_IMG_0955](https://github.com/boudewijnbout/lets-jam-webapplicatie/assets/45170095/c9ff24c1-b9ee-494a-9df2-2caa86fc1541)
![thumbnail_IMG_0954](https://github.com/boudewijnbout/lets-jam-webapplicatie/assets/45170095/6455b552-2155-4a06-9484-e1cfc0f98671)

<hr>

### 💻 Figma prototypes

<img width="800" alt="image" src="https://github.com/boudewijnbout/lets-jam-webapplicatie/assets/45170095/2a34bc8b-22cd-41da-9426-ed5a932e5661">
<img width="800" alt="image" src="https://github.com/boudewijnbout/lets-jam-webapplicatie/assets/45170095/6690ec66-2302-4df9-be8d-3526be7356c0">
<img width="800" alt="image" src="https://github.com/boudewijnbout/lets-jam-webapplicatie/assets/45170095/a6e2614e-7549-4224-9b63-d22215bbe79d">
<img width="800" alt="image" src="https://github.com/boudewijnbout/lets-jam-webapplicatie/assets/45170095/84189b30-1f29-43f0-aab4-b90f9b803586">
<img width="800" alt="image" src="https://github.com/boudewijnbout/lets-jam-webapplicatie/assets/45170095/cecd9b0a-54fa-4520-b3d2-5c99a9766472">
<img width="800" alt="image" src="https://github.com/boudewijnbout/lets-jam-webapplicatie/assets/45170095/9c05e438-f9df-480d-9085-96babcb911ef">

<hr>
 
## 🔧 Bouwen

### 🏠 Huisstijl aanpassingen

Na de ontwerpfase heb ik samen met een aantal docenten de keuze gemaakt om FDND Stack te gaan maken in de richtlijnen van de FDND huisstijl, omdat FDND Stack natuurlijk een project is wat bij FDND zelf hoort. Het was gelukkig voor mij niet ontzettend veel werk om de eerdere huisstijl te veranderen naar de FDND huisstijl, het was voornamelijk een kwestie van CSS variabelen aanpassen.

Zo stonden mijn CSS variabelen er in de oude stijl bij:

```css
/*--------------------------------------------------------------
# Variables
--------------------------------------------------------------*/
:root {
    --element-primary: #5864F2;
    --element-primary-action: #4751c4;
    --element-secondary: #F4F4F5;
    --element-border: #E5E5E5;
    --element-border-dark: #E2E2E2;
    --element-white: #FFFFFF;

    --text-primary: #051D26;
    --text-secondary:#707070;
    --text-special: #4751c4;
    --text-white: #FFFFFF;
}
```

En zo in de huisstijl van FDND:

```css
/*--------------------------------------------------------------
# Variables
--------------------------------------------------------------*/
:root {

    /* Colors */
    --blue: #050542;
    --green: #66e5bf;
    --purple: #a675f5;
    --white: #ffffff;

    /* Borders */
    --border-round: 10px;
    --border-round-pilled: 2rem;
}
```

Zoals te zien is scheelde dit veel in de complexiteit van de kleuren die gebruikt werden in deze huisstijl. Een ander groot voordeel van deze nieuwe huisstijl is dat door de wijzigingen in de lay-out er nu veel minder componenten nodig waren voor de overzichtspagina. Ik heb in totaal wel meer dan 5 componenten kunnen verwijderen, omdat deze niet in de applicatie werden gebruikt.

<hr>

### 🔑 Inloggen met discord

Dit was in deze sprint voor mij het hoogtepunt op het gebied van nieuwe toevoegingen aan FDND Stack qua functionaliteiten. Tot voorheen was het namelijk niet mogelijk om in te loggen met een discord account. In deze sprint heb ik het mogelijk gemaakt om door middel van custom routes in de applicatie in te loggen met een discord account, super cool!

Om het inloggen werkend te krijgen heb ik een aantal nieuwe routes gemaakt die nodig zijn om een gebruiker te authentiseren via discord. Deze waren als volgt:

- `/auth`

> De functie van deze route is uit het `.env` bestand alle nodige keys ophalen, hierbij een authenticatie URL maken en tot slot de gebruiker doorsturen naar de URL die door deze route is aangemaakt. Deze URL bevatte dan ook de nodige keys om een gebruiker te authenticeren.

- `/callback`

> 
