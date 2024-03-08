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