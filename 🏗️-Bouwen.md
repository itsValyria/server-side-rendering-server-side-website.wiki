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

# 📅 11-03-2024 | Responsiveness