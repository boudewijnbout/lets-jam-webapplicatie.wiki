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
