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