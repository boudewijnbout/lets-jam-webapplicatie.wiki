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

> De functie van deze route is de data ophalen vanuit de URL van de `/auth` route en deze meesturen in een `POST` request naar de discord api. Vervolgens word de access token en refresh token die terugkomen vanuit deze POST request opgeslagen in de cookies van een eindgebruiker zijn browser.

- `/refresh`

> De functie van deze route is kijken of de cookies uit de vorige route bestaan in de browser, als dat zo is word de eindgebruiker gewoon doorgestuurd naar de overzichtspagina, maar als dit niet zo is dan word er opnieuw net zoals in de vorige route een POST request gestuurd die via de discord api een nieuwe refresh en access token genereerd en teruggeeft. Deze tokens worden dan beide weer in de cookies van de eindgebruiker zijn browser opgeslagen.

- `/signout`

> De functie van deze route is niets meer dan het legen van een eindgebruiker zijn cookies (als hij wil uitloggen). Als een eindgebruiker deze route gebruikt worden de waardes van beide cookies geleegd en word het `user` object ook leeggemaakt, waardoor een eindgebruiker niet meer is ingelogd.

Los van de routes was er nog één heel belangrijk element wat nodig was om de authenticatie via discord werkend te krijgen: een custom hook. Ik heb in JavaScript een custom SvelteKit hook geschreven die bij elke pagina refresh kijkt welke cookies er in de browser zijn gezet en aan de hand hiervan een nieuwe access token maakt (als er een refresh token cookie is). Als beide cookies aanwezig zijn dan word er een user object gemaakt. Hierin staan de naam, foto en id van de user en deze kunnen gebruikt worden in de verschillende pagina's en componenten van de applicatie.

Zie hier de code van de hook:

```js
const DISCORD_API_URL = import.meta.env.VITE_DISCORD_API_URL;
const HOST = import.meta.env.VITE_HOST;

import { redirect } from "@sveltejs/kit";

export async function handle({ event, resolve }) {
    const request = event.request;
    const refreshToken = event.cookies.get('disco_refresh_token')
    const accessToken = event.cookies.get('disco_access_token')

    // if only refresh token is found, then access token has expired. perform a refresh on it.
    if (refreshToken && !accessToken) {
        const discord_request = await fetch(`${HOST}/api/refresh?code=${refreshToken}`);

        const discord_response = await discord_request.json();

        if (discord_response.disco_access_token) {

            const request = await fetch(`${DISCORD_API_URL}/users/@me`, {
                headers: {
                    'Content-Type': 'application/json',
                    'Authorization': `Bearer ${discord_response.disco_access_token}`
                }
            });

            //returns a discord user if JWT was valid
            const response = await request.json();

            if (response.id) {
                const user = {
                    id: response.id,
                    username: response.username
                };

                return {
                    user: user,
                }
            }
        }

        return redirect(302, "/");
    }

    if (accessToken) {
        const request = await fetch(`${DISCORD_API_URL}/users/@me`, {
            headers: {
                'Content-Type': 'application/json',
                'Authorization': `Bearer ${accessToken}`
            }
        });

        // returns a discord user if JWT was valid
        const response = await request.json();
        
        if (response.id) {
            const user = {
                id: response.id,
                username: response.username,
                avatar: response.avatar,
            };

            event.locals.user = user
            const rs = await resolve(event)
            return rs
        }
    }

    const defaultResponse = await resolve(event)
    return defaultResponse;
}
```

<hr>

### 🎴 Detailpagina

Het bouwen van de detailpagina deze sprint was niet ontzettend moeilijk. Ik maakte hiervoor een dynamische route aan in SvelteKit. Hierdoor kon ik aan de hand van een `id` de data van de geselecteerde vraag op de overzichtspagina ophalen. Toen ik deze data eenmaal had kon ik deze renderen en hoefde ik alleen nog maar wat CSS te schrijven om detailpagina vorm te geven.

Zie hier de code van de detailpagina:

```html
<script>
    import ThreadCard from "../../../lib/components/detail/ThreadCard.svelte";
    import ReactionCard from "../../../lib/components/detail/ReactionCard.svelte";

    export let data;

    const threadInfo = data.threadInfo;
    const members = data.members;
    const threadData = data.threadData;
    const threadCreationDate = threadInfo.thread_metadata.create_timestamp;
    const reactions = threadData.slice(1);
    const reactionsCount = threadData.length;

    const threadAuthor = members.find(
        (value) => value.user.id === threadInfo.owner_id
    );

    const formattedDate = new Date(threadCreationDate).toLocaleDateString();
</script>

<main>

    <!-- Thread info -->
    <section class="threadQuestion">
        <ThreadCard
            author={threadAuthor}
            publishDate={formattedDate}
            threadBody={threadData[0]}
            {threadInfo}
        />
    </section>

    <!-- Thread reactions -->
    <section class="threadReactions">
        <h3>{reactionsCount} Reacties</h3>

        <ul>
            {#each reactions as reaction}
                <ReactionCard reactionData={reaction} publishDate={formattedDate} />
            {/each}
        </ul>
    </section>
</main>

<style>
    main {
        padding: 1rem;
    }

    .threadReactions {
        color: var(--green);
    }

    .threadReactions {
        width: 100%;
    }

    .threadReactions h3 {
        margin: 1rem 0;
    }

    @media (min-width: 30rem) {
        .threadQuestion {
            width: 100%;
        }
    }

    @media (min-width: 60rem) {
        main {
            display: grid;
            grid-template-columns: 2fr 1fr;
            place-items: start;
            grid-gap: 2rem;
            padding: 1rem 2rem;
        }

        .threadQuestion {
            position: sticky;
            top: 2rem;
        }

        .threadReactions h3 {
            margin-top: 0;
            margin-bottom: 1rem;
        }
    }

    @media (min-width: 75rem) {
        main {
            padding: 1rem 4.7rem;
        }
    }
</style>
```

<hr>

## 📤 Integreren

Het integreren van dit project betekende in deze sprint dat ik mijn project moest plaatsen op de `stack` branch van de FDND Agency GitHub repository. Om dit te doen hoefde ik alleen maar een git `remote` toe te voegen aan mijn lokale project en hierna kon ik mijn project publiceren op de stack branch.

<hr>

## 🔬 Testen

Het testen van mijn applicatie in deze sprint stelde niet heel veel voor en nam dus ook niet onwijs veel tijd in beslag. Dit kwam omdat 99% van mijn code hergebruikt was vanuit deze vorige sprints en ik dus al wist dat een groot gedeelte van mijn code goed geschreven was. Wel heb ik tijdens het maken van de discord login functionaliteit veel getest tijdens het ontwikkelen op bugs en andere problemen. Tijdens het bouwen van de detailpagina heb ik ook wel getest, maar dit was meer tijdens het responsive maken van de detailpagina om te kijken of alles er goed uit zag op verschillende apparaten.