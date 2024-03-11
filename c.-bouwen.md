# 05.04.2024 set-up + data fetchen
Ik heb node geïnstalleerd in de leertaak en data gefetcht in de server (node.js). Tijdens het installeren van node.js kreeg ik een error 

<img width="648" alt="image" src="https://github.com/wingsvn/server-side-rendering-server-side-website/assets/144009709/b45f9ce0-17db-4cd8-99a3-0efba59c0d5b">

Dit heb ik opgelost met:

<img width="738" alt="Scherm­afbeelding 2024-03-05 om 23 12 08" src="https://github.com/wingsvn/server-side-rendering-server-side-website/assets/144009709/a901bb72-9cce-457a-8708-77d661b5b51e">

```
app.get('/', function(request, response) {
    // Haal alle stories uit de directus API op
    fetchJson('https://fdnd-agency.directus.app/items/tm_story').then((storyData) => {
```

Om te controleren of alles ook werkt, heb ik een loop geschreven om gegevens uit de directs API op te halen.
```
<% stories.forEach(story => { %>
  <p> <%= story.title %> </p>
<%}) %>
```

# 06.03.2024 custom properties + a start in EJS
Van TuMi mundo hebben we een styleguide meegekregen met de fonts en kleuren die zij gebruiken. Ik heb eerst al deze kleuren in de ```:root``` neergezet en de fonts gedownload uit Google fonts.

Vervolgens ben ik begonnen met de homepage, ik heb een opzet gemaakt met EJS van deel 1. Daarna ben ik dit gaan stylen in CSS.


# 07.03.2024 data loopen + verder coderen
Ik heb de rest van de routes aangemaakt voor het fetchen van data vanuit verschillende endpoints.
Hierna heb ik nog een deel in opgezet in EJS, data loopen en verder gestyled met css (deel 3).

# 11.03.2024 verder coderen (html + styling: flex)





