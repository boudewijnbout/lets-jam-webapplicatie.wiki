# 🔎 Analyseren

## 📚 Opdracht

Ik begon met het analyseren van deze opdracht door goed de instructies door te lezen, hierdoor wist ik wat de vereisten voor het afronden van de opdracht waren en kon ik voor mijzelf een beeld scheppen hoe ik deze vereisten kon halen. 

Toen ik eenmaal de basis doelen van de opdracht begreep plande ik een call in met mijn opdrachtgever Joost.

## 🔎 Analyse

In mijn gesprek met Joost hebben wij het samen gehad over de verschillende `user stories` die van belang waren bij het project. Wij hebben samen ook direct een prioritering gegeven aan de verschillende user stories. Dit was voor mij erg prettig, omdat ik hierdoor erg snel doorhad waar de opdracht echt om draaide en hoe de prioriteiten waren verdeeld over de verschillende user stories die bij de opdracht horen. Zo werd tijdens het gesprek tussen Joost en mij al snel duidelijk dat een overzicht van alle vragen uit de FDND Discord server de hoogste prioriteit had. Ook was het erg belangrijk dat gebruikers van de applicatie de verschillende vragen konden zoeken, filteren en sorteren. Dit waren dan ook de belangrijkste user stories en criteria voor de FDND Stack opdracht. Andere zaken zoals dat de applicatie responsive en een bijvoorbeeld een goede performance had waren uiteraard ook belangrijk, maar zijn destijds door Joost en mij niet besproken.

<hr>

# ✏️ Ontwerpen

## ✍🏼 Analoge schetsen

<img width="700" alt="Scherm­afbeelding 2023-01-26 om 20 16 35" src="https://user-images.githubusercontent.com/45170095/214928799-d2043e99-64ba-4faa-9010-06d7a165c783.png">

### Versie 1

Overzichtspagina waarop alle vragen te zien zijn. Deze pagina bied ook de mogelijkheid om te zoeken, filteren en sorteren. Op deze overzichtspagina is ook de discord widget verwerkt, in deze versie heeft de discord widget een `fixed` positie.

Deze versie van de overzichtspagina heeft ook pagination om door de vragen te navigeren, omdat anders de lijst met vragen naarmate er meer vragen komen te lang zal gaan worden.

<hr>

<img width="700" alt="Scherm­afbeelding 2023-01-26 om 20 23 24" src="https://user-images.githubusercontent.com/45170095/214930258-9478b9ec-4915-40b6-98b7-b601d3ae18ad.png">

### Versie 2

Overzichtspagina waarop alle vragen te zien zijn. Deze pagina bied ook de mogelijkheid om te zoeken, filteren en sorteren. In deze schets variatie is ook de discord widget verwerkt, alleen heeft de widget in deze versie geen `fixed` positie meer. Deze versie heeft ook de pagination die op de eerste versie ook al was verwerkt.

De verschillen tussen versie een en twee zitten voornamelijk in de drie koloms `lay-out` en de andere manier waarop de vragen worden gepresenteerd. Dit bied de eindgebruiker iets meer informatie over de pagina waarop hij/zij zich bevind.

## 💻 Digitale schetsen

<img width="700" alt="Scherm­afbeelding 2023-01-26 om 20 28 14" src="https://user-images.githubusercontent.com/45170095/214931346-1f403d71-4d49-4678-92eb-3379518021a5.png">

<img width="200" alt="Scherm­afbeelding 2023-01-26 om 20 31 16" src="https://user-images.githubusercontent.com/45170095/214931982-9efc178c-b905-4de0-8d89-5b24d0411022.png">

<img width="200" alt="Scherm­afbeelding 2023-01-26 om 20 32 38" src="https://user-images.githubusercontent.com/45170095/214932280-bd9c81a4-e9f6-4554-bbb8-1dfe7a0e9a89.png">

### Versie 1

Deze schets is de eerste digitale uitwerking die ik tijdens het schetsen van de applicatie heb gemaakt. Ik persoonlijk vond de eerste opzet niet slecht, maar dit ontwerp was erg somber qua kleurgebruik en was over het algemeen een ietwat saai ogend ontwerp. Dit was ook de feedback die ik van meerdere docenten en mede-studenten te horen kreeg. Deze variatie heeft daarentegen wel een strak uiterlijk en is overzichtelijk en makkelijk in de gebruik voor de eindgebruiker iets wat tijdens dit project erg belangrijk was.

<hr>

<img width="700" alt="Scherm­afbeelding 2023-01-26 om 20 35 14" src="https://user-images.githubusercontent.com/45170095/214932801-56aa26bc-bcd5-4e39-8af4-3efb4326f833.png">

<img width="200" alt="Scherm­afbeelding 2023-01-26 om 20 38 56" src="https://user-images.githubusercontent.com/45170095/214933479-a901c7e4-bb64-4ebe-a504-8078dbf28814.png">

### Versie 2

In deze versie wou ik expres andere kleuren gebruiken, omdat versie een als somber werd ervaren wilde ik graag kijken hoe er op deze kleuren gereageerd zou worden. Verder heb ik in deze versie de derde kolom toegevoegd met algemene informatie over de applicatie en de mogelijkheid om een vraag toe te voegen. Door het gebruik van de derde kolom is er ruimte ontstaan waarin algemene informatie over de pagina kan worden getoond aan de eindgebruiker.

<hr>

<img width="700" alt="Scherm­afbeelding 2023-01-26 om 20 39 47" src="https://user-images.githubusercontent.com/45170095/214933627-d1aa1c53-db06-4ce0-bbc1-f6a9be4a374e.png">

<img width="200" alt="Scherm­afbeelding 2023-01-26 om 20 43 48" src="https://user-images.githubusercontent.com/45170095/214934564-43714966-fd92-49e7-9cf3-daafd4260b81.png">

### Versie 3

In versie drie lag voor mij de focus voornamelijk op het combineren van elementen uit versie een en twee die ik goed vond en waar mede-studenten positief op hadden gereageerd. Verder had ik nog twee elementen toegevoegd die lieten zien hoeveel gestelde vragen er waren en hoeveel reacties er in totaal waren. Tot slot heb ik in deze versie de vragen kaartjes een complete make-over gegeven en heb ik de filter `radio buttons` vervangen met `rangesliders`.

<hr>

# 🔧 Bouwen

Ik begon met de bouwfase binnen dit project door de git repository te clonen en hierin een basis `SvelteKit` project op te zetten, zodat ik een leeg project had waarin ik kon gaan bouwen aan de hand van de verschillende job stories.

Voordat ik begon met het bouwen van mijn component voegde ik twee css bestanden toe aan mijn project: theme.css en main.css. In het theme bestand plaatste ik alle kleuren die ik in de applicatie meerdere malen zou gaan gebruiken. In het main bestand plaatste ik alle css die voor de hele applicatie gold, op deze manier hoefde ik heel veel css maar een keer te schrijven.

## 🙋 Header
Zoals altijd begon ik boven aan de overzichtspagina met het bouwen van de applicatie. Dit hield in dat ik een `header` en een `navigation` component aanmaakte in SvelteKit. Het header component functioneerde voornamelijk als een omliggend element voor het logo van de website en de navigatie links. Nadat ik de header had afgerond begon ik met het bouwen van het navigation component en hierin plaatste ik ook de verschillende navigatie links. Toen ik deze linkjes had toegevoegd en had gestyled sprak importeerde en gebruikte ik het navigation component in het header component.

## 🖼️ Hero

Het maken van de hero stelde niet heel veel voor. Het was een simpele html `section` met daarin tekst. Ik was met dit component dan ook niet lang bezig. Ik heb wel even gepuzzeld met de goede marges vinden, omdat de marges van mijn ontwerp niet direct goed toepasbaar waren op de daadwerkelijke web versie van de applicatie.

## ❓ Vragen overzicht

Het overzicht van alle vragen was voor mij een van de grootste uitdagingen binnen dit project. Dit kwam omdat de gegevens van de vragen uit de `Discord API` moest komen en dit erg veel werk, omdat ik de vragen, categorieën en makers van een vraag allemaal apart uit de API moest halen. Vervolgens moest ik de data allemaal met elkaar vergelijken om de juiste data bij de juiste vragen te krijgen. Dit was erg veel werk, maar is mij achteraf met hulp van Justus en Daan wel gelukt!

Zie hieronder een stukje code dat de juiste categorieën bij een vraag ophaalt:

```js
// Find tag belonging to thread
threads.map((thread) => {
  let emoji = thread.applied_tags.map((tagId) => {
    let found = tags.find((tag) => tagId == tag.id);
      return { emoji: found.emoji_name, name: found.name };
  });
      thread.emoji = emoji;
      return emoji;
});
```

## 🔎 Zoekbalk

Het bouwen van de zoekbalk stelde eerst niet veel voor, maar toen ik de zoekbalk daadwerkelijk werkend moest maken en moest laten werken zonder JavaScript in de browser werd alles erg gecompliceerd. Ik heb een aardig lange tijd zitten puzzelen, maar kon de oplossing die ik nodig had voor de zoekbalk niet vinden. Uiteindelijk heb ik Daan gevraagd om te helpen met het maken van de zoekbalk op de `client-side` en heb ik samen met Cyd de zoekbalk ook op de server werkend gemaakt door middel van `progressive enhancement`. 

Zie hieronder een stukje code dat de vragen op de `client-side` filtered:

```js
// Filter threads
function filterThreads(searchTerm) {
  const filteredThreads = threads.filter((thread) => {
    return thread.name.toLowerCase().includes(searchTerm);
  });
    return filteredThreads;
}
``` 

Zie hieronder een stukje code dat de vragen op de `server-side` filtered:

```js
// Form actions
export const actions = {
  search: async ({ request }) => {
    const formData = await request.formData();
    const searchTerm = formData.get("search");
    filteredThreads.set(searchTerm);
  },
};
```

Doordat ik logica heb geschreven die de zoekbalk afhandeling regelt op de client-side en server-side heb ik als het ware meerdere lagen gecreeerd van logica die de zoekbalk kan gebruiken. In iedergeval word altijd de bovenstaande server-side code gebruikt voor de afhandeling van de zoekbalk. Als er client-side JavaScript aanwezig is word de afhandeling overgenomen door de bovenstaande client-side code. Door mijn code op deze manier te schrijven heb ik nu een zoekbalk gemaakt die altijd werkt, ongeacht of JavaScript aan of uit staat.

## ✅ Checkbox filter

Dit was ook een functionaliteit die ik erg lastig vond om te maken. Bij deze functionaliteit heb ik direct Daan om hulp gevraagd, omdat ik echt geen idee had hoe ik een taak als deze op moest lossen. Samen met Daan hebben wij de code geschreven die de waardes van de geselecteerde checkboxes ophaalt en in een store stopt, zodat deze later gebruikt kan worden om de vragen te filteren.

Zie hieronder een stukje code dat de waardes van de checkboxes ophaalt:

```js
// Get value from selected checkbox
function setChecked(e) {
  if (e.target.checked) {
    checkboxes.update((state) => {
      return [...state, e.target.value];
  });
} else {
    checkboxes.update((state) => {
      return state.filter((box) => box !== e.target.value);
     });
  }
}
```

Zie hieronder een stukje code dat de vragen filtert met dezelfde categorie als de categorie als die van de checkbox:

```js
// Checkbox filter
$: threadsF = $checkboxes.length
  ? $filteredThreads.filter((thread) => {
    const hasEmoji = thread.emoji.filter((emoji) =>
      $checkboxes.includes(emoji.name)
    );
    if (hasEmoji.length) {
        return thread;
    }
})
: $filteredThreads;
```

Doordat ik logica heb geschreven die de checkbox filter afhandeling regelt op de client-side en server-side heb ik als het ware meerdere lagen gecreeerd van logica die de checkbox filter kan gebruiken. In iedergeval word altijd de bovenstaande server-side code gebruikt voor de afhandeling van de checkbox filter. Als er client-side JavaScript aanwezig is word de afhandeling overgenomen door de bovenstaande client-side code. Door mijn code op deze manier te schrijven heb ik nu een checkbox filter gemaakt die altijd werkt, ongeacht of JavaScript aan of uit staat.

<hr>

# 📤 Integreren

Het integereren van dit project stelde niets tot weinig voor. Ik heb voor het publiceren van dit project gekozen voor het gebruik van vercel, omdat dit de meest simpele en snelste optie was om ons project te publiceren. Het was voor mij puur en kwestie van een aantal clicks en toen stond ons project live op vercel.

Als kleine extra heb ik nog een webhook vanuit GitHub opgezet in de FDND Discord, zodat als ik iets publiceer dit navolgbaar is en iedereen de voortgang van FDND Stack kan volgen.

<hr>

# 🔬 Testen

Voor het testen van mijn project heb ik een aantal manieren gebruikt. Deze manieren waren: de keyboard test, testen met echte mensen en geautomatiseerd testen met lighthouse.

## ⌨️ Keyboard test

De keyboard test heb ik uitgevoerd op mijn applicatie door met mijn `Tab` toets over de overzichtspagina heen te navigeren. Tijdens het gebruiken van mijn tab toets keek ik dan of er een logische volgorde zat in de geselecteerde elementen en of alle elementen die geselecteerd moesten kunnen worden ook daadwerkelijk geselecteerd konden worden. Ik had tijdens het maken van mijn overzichtspagina pagina rekening gehouden met het gebruiken van een toetsenbord om te navigeren, maar er was alsnog één bug in mijn applicatie. Ik had namelijk een custom checkbox gemaakt, maar hierdoor was deze niet meer met de tab toets te selecteren. Helaas heb ik geen tijd meer gehad om dit op te lossen.

## 🙋 User test

Voor het testen met echte mensen heb ik tijdens mijn verjaardagsfeest op woensdag avond een aantal van mijn familieleden gevraagd om mijn applicatie te testen op een aantal verschillende cases, bijvoorbeeld: zoek een bepaalde vraag, probeer te filteren op `css` vragen en probeer de zelfde handelingen ook op een mobiel apparaat.

Uit deze test bleek dat mijn familieleden de desktop versie goed overzichtelijk vonden en alle test cases goed konden uitvoeren, alleen op een mobiel was dit anders, namelijk omdat er een stuk minder ruimte is, maar wel de zoekbalk, filter en sorteren verwerkt waren. Sommige van mijn familieleden vonden dit ietwat onoverzichtelijk en lastig te gebruiken.

## 🗼 Lighthouse

<img width="800" alt="Scherm­afbeelding 2023-01-26 om 21 58 31" src="https://user-images.githubusercontent.com/45170095/214949183-f1cf3f24-130f-4f2c-adc7-9a966eecbd31.png">

**Resultaat performance**

In ligthouse is er nog verbetering zichtbaar op het gebied van performance, maar dit komt vooral omdat vanuit de `Discord API` verschillende grote verzoeken gedaan moeten worden die allemaal op de overzichtspagina getoond moeten worden. Dit zorgt ervoor dat de `Largest Contentful Paint (LCP)` ietwat langzaam is.

<hr>

<img width="800" alt="Scherm­afbeelding 2023-01-26 om 22 02 44" src="https://user-images.githubusercontent.com/45170095/214949883-23f9ef26-ced5-4bcc-8f95-4672e16088e9.png">

**Resultaat toegankelijkheid**

De toegankelijkheid van mijn applicatie had echt een stuk beter gekund. De lage score komt voor het grootste gedeelte, omdat de door mij gekozen blauwe kleur niet genoeg contrast bied op wit. Verder mist er ook een `label` element bij de zelfgemaakte `rangeslider` in het filter component. Dit zijn gelukkig wel zaken die snel opgelost kunnen worden, maar hier had ik helaas geen tijd meer voor.
