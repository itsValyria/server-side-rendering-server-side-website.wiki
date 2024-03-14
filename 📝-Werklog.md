# 📅 04-03-2024 | Briefing/Debriefing

Ik heb een debriefing geschreven naar aanleiding van deze opdracht. Omdat ik de vorige keer ook de Hallen als opdrachtgever had, weet ik gelukkig al heel wat over het project.

![image](https://github.com/itsValyria/server-side-rendering-server-side-website/assets/76444716/2da78208-a307-45f2-96ac-b80ec6365e94)

# 📅 04-03-2024 | Initial mindmap/design

![image](https://github.com/itsValyria/server-side-rendering-server-side-website/assets/76444716/845a76ef-2f32-4c3b-8c41-8f4bd35037b7)

# 📅 04-03-2024 | Sitemap/UML Diagram

Dit is het UML diagram die ik gemaakt heb voor de pagina's die ik deze opdracht ga bouwen.

![IMG_44AAA1953245-1](https://github.com/itsValyria/server-side-rendering-server-side-website/assets/76444716/4b2d5051-036e-465e-b8b9-6399144449e7)

# 📅 06-03-2024 | Initial schets

Ik heb een schets gemaakt voor de webpagina die ik deze opdracht ga bouwen.

![image](https://github.com/itsValyria/server-side-rendering-server-side-website/assets/76444716/94c3920b-3a8b-4324-93de-01f78fa7ae10)

# 📅 06-03-2024 | Initial breakdown

Vandaag heb ik een breakdown schets gemaakt waarin aangegeven wordt welke data statisch en dynamisch is, en welke delen van de webpagina in partials verdeeld kunnen worden.

![image](https://github.com/itsValyria/server-side-rendering-server-side-website/assets/76444716/e1754c77-dd47-490e-a75e-00b390180c50)

# 📅 06-03-2024 | Fetchen Data API

Ik heb vandaag contact gelegd met de FDND-Agency API, door gebruik te maken van de volgende code:

```js
// Fetch de data van de FDND Agency API 
const allData_advertisements = await fetchJson('https://fdnd-agency.directus.app/items/dh_services')
let all_advertisements_data = allData_advertisements.data;

// Maak een GET route voor de index
app.get('/', function (request, response) {
  response.render('index', {services: all_advertisements_data})
})
```

# 📅 09-03-2024 | Bouwen index & overzicht

Vandaag heb ik de mobiele versie gebouwd van de index en de overzicht pagina. Ook heb ik in de server.js een extra GET route toegevoegd voor deze overzicht pagina, want dat had ik nog niet gedaan. Die GET route ziet er zo uit:

```js
app.get('/overzicht', function (request, response) {
  response.render('overzicht', {services: all_advertisements_data})
})
```

Dit is tot nu toe het eindresultaat. Ik wil graag nog een filter gaan bouwen, maar ik weet niet of ik hier nog tijd voor heb deze sprint. Sowieso ben ik niet echt tevreden met de styling van de overzichtpagina, maar ik weet niet echt wat ik er aan moet veranderen. Mijn inspiratie is een beetje op deze sprint.

<img width="350" alt="Screenshot 2024-03-11 at 10 18 50" src="https://github.com/itsValyria/server-side-rendering-server-side-website/assets/76444716/79786bfb-013e-4b05-907d-1aef6b65c184">

<img width="350" alt="Screenshot 2024-03-11 at 10 19 08" src="https://github.com/itsValyria/server-side-rendering-server-side-website/assets/76444716/1a750e55-c836-45aa-9c93-f9090b713fea">

# 📅 10-03-2024 | Bouwen service page

Vandaag heb ik de service page gemaakt. Hij ziet er zo uit:

<img width="350" alt="Screenshot 2024-03-11 at 10 19 15" src="https://github.com/itsValyria/server-side-rendering-server-side-website/assets/76444716/776bf9f0-981f-4319-8d7b-6e05d789dc62">

Ook had ik wat problemen met het importeren van de ```long_description```, dit omdat er vanuit de database al een ```<p>``` element mee gegeven wordt. Dit werd dus ook als tekst weergeven op de pagina, wat ik natuurlijk niet wilde. Ik heb geprobeerd zelf de oplossing te googlen, maar bij gebrek aan de goede term/vraag kon ik het niet vinden. Uiteindelijk heeft een vriend van mij geholpen. In de opening tag moest ik de ```=``` veranderen voor een ```-```.

```html
<%- service.long_description %> ipv <%= service.long_description %>
```

# 📅 11-03-2024 | Responsiveness Overzicht & Service

Vandaag heb ik de overzicht en service pagina responsive gemaakt voor tablet en laptop/pc. Hiervoor heb ik gebruik gemaakt van de volgende media queries:

```css
@media screen and (min-width: 768px) and (max-width: 1023px) {}
@media screen and (min-width: 1024px) {}
```

Dit is het eindresultaat geworden:

<img width="600" alt="image" src="https://github.com/itsValyria/server-side-rendering-server-side-website/assets/76444716/cd146500-7b94-4574-a285-e11f21b440cc">

<img width="600" alt="image" src="https://github.com/itsValyria/server-side-rendering-server-side-website/assets/76444716/80f6ed07-55b3-467c-9dec-46abd08bebcd">

# 📅 13-03-2024 | Responsiveness Index

Vandaag heb ik de index responsive gemaakt, ik ben niet super tevreden met het resultaat en daarom wil ik de volgende sprint ook met een ander design komen.

<img width="600" alt="Screenshot 2024-03-13 at 10 24 34" src="https://github.com/itsValyria/server-side-rendering-server-side-website/assets/76444716/f775fe0b-e683-45b8-a756-0f255361f019">

# 📅 13-03-2024 | Render.com

Vandaag heb ik mijn website live gezet met behulp van [render.com](https://render.com). 

De site is nu te bekijken via [deze](https://server-side-rendering-server-side-website.onrender.com/) link! :)

<img width="1062" alt="image" src="https://github.com/itsValyria/server-side-rendering-server-side-website/assets/76444716/790077df-c0f2-463d-bc4d-75564c25b4ec">

# 📅 14-03-2024 | Sprint Review

Vandaag zijn we langs gegaan bij de Hallen voor de sprint review. We hebben eerst samen een rondleiding gehad en daarna een voor een onze website gepresenteerd.

### Ik heb de volgende feedback ontvangen:
* De navigatie moet uitgebreider
* De homepage moet uitgebreider
* Andere naam verzinnen dan de Buurtcampus
* Design ziet er goed uit

### Op basis van deze feedback heb ik de volgende vragen gesteld:
* Hoe moet de navigatie uitgebreid worden? Wat moet er in? --> We willen graag de FAQ erbij.
* Hoe moet de homepage uitgebreider? --> Maak hem langer, laat bijvoorbeeld al wat initiatieven zien.
* Wat voor naam moet het zijn en waarom? --> De Buurtcampus is niet geschikt omdat dit in de war geraakt kan worden met de HvA Buurtcampus.

Deze feedback neem ik mee naar sprint 9.