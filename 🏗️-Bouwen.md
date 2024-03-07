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