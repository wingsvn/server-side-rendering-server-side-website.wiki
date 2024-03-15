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
```html
<% stories.forEach(story => { %>
  <p> <%= story.title %> </p>
<%}) %>
```

# 06.03.2024 custom properties + a start in EJS
Van TuMi mundo hebben we een styleguide meegekregen met de fonts en kleuren die zij gebruiken. Ik heb eerst al deze kleuren in de ```:root``` neergezet en de fonts gedownload uit Google fonts.

Vervolgens ben ik begonnen met de homepage, ik heb een opzet gemaakt met EJS. Daarna ben ik dit gaan stylen in CSS.

Om de nummering toe te voegen aan de <ol> heb ik ```list-counter``` toegevoegd.

```
ol {
    display: flex; 
    justify-content: center;
    flex-direction: row;
    width: 100%;
    margin-top: 1rem;
    overflow: hidden;
    counter-reset: list-counter;
    color: var(--text-color-white);
}
```

```
ol li::before {
    content: counter(list-counter) "."; /* insert the counter value as content  + add "." after the number */
    counter-increment: list-counter; /* increment the counter value */
}
```

# 07.03.2024 data loopen + verder coderen
Ik heb de rest van de routes aangemaakt voor het fetchen van data vanuit verschillende endpoints.
Hierna ben ik verder gaan coderen in EJS, data loopen en verder gestyled met css (deel 3). Ik heb voor de sectie 'all stories' EJS geschreven en de bijbehorende data geloopt. Vervolgens heb ik dit gestyled.

Om alleen de eerste 2 talen uit het endpoint voor talen op te halen, heb ik ```slice``` gebruikt.

```
<!--hier mee selecteer ik alleen de eerste 2 languages uit de directus API-->
<% languages.slice(0, 2).forEach(language => { %>
        <button class="languages">
            <img src="https://fdnd-agency.directus.app/assets/<%= language.flag %>">
            <h3> <%= language.language %> </h3>
        </button>
```

Om een van de buttons een andere kleur te geven dan de rest heb ik ```:first-child``` gebruikt.

```
button.languages:first-child {
    background-color: #998DB2;
}
```

Ik heb de layout van de stories gebouwd met css flex, om verschillende elementen naast elkaar te kunnen zetten, heb ik bepaalde elementen weer samen in een ```<div>``` geplaatst.


# 11.03.2024 verder coderen (html + styling: flex)

Vandaag ben ik verder gegaan met de playlisten die je op de website kunt vinden. Hier heb ik weer EJS voor geschreven en daarna gestyled met flex.

Om de laatste regel binnen de playlist overal op gelijke hoogte te krijgen heb ik ```margin-top: auto``` gebruikt.

```
ul li .playlist-links {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: auto; /* hiermee zorg ik ervoor dat de laatste regel onderaan wordt gepositioneerd */
}
```

# 12.03.2024 navigatie

Vandaag heb ik me bezig  gehouden met de navigatie/menu. Dit heb ik gecodeerd met css grid. Ik heb de grid-template-columns een waarde auto auto gegeven, de breedte wordt hierdoor aangepast op basis van de content/items.

```
nav ul {
    display: grid;
    grid-template-columns: auto auto;
    gap: 2.5rem;
}
```

Om de lijst in het midden te krijgen heb ik weer flex gebruikt.

```
nav {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: var(--menu-background);
    width: 100%;
    height: 100vh;
    z-index: 100;
    margin-top: -42rem; /* nav uit beeld */
}
```

Met javascript 3 stappenplan heb ik gezorgd voor de interactie van het menu. Ik heb nu een menu die tevoorschijn komt als er op het hamburger icon wordt geklikt. Ik kan nog wel scrollen naar de rest van de pagina als ik het menu open heb staan. Ook moet ik nog zorgen voor een sluit icon.

```
const hamburger = document.querySelector(".hamburger")

const nav = document.querySelector('nav')

hamburger.addEventListener("click", function() {
    nav.classList.toggle('active')
}) 
```

# 13.03.2024 background + navigatie

Ik had een background die zich meerder keren herhaalde op de achtergrond. Dit heb ik opgelost door ```height: 100vh``` weg te halen.

```
body {
    width: 100%;
    /* height: 100vh; */
    box-sizing: border-box;
    padding: 0.5rem;
    background: linear-gradient(var(--screen-color-method), var(--screen-color-method-dark));
}
```

Ik wilde nog graag de navigatie fixen, dus heb ik bij Joost om hulp gevraagd. Met een voorbeeld code van Krijn heb ik een in- en uitklapbare menu kunnen bouwen. Met de ```:target``` selector heb ik de nav geselecteerd en hiermee een verschuiving toegevoegd.

```
nav {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: var(--menu-background);
    width: 100%;
    height: 100vh;
    z-index: 100;
    margin-top: 0rem; /* nav uit beeld */
    position: fixed;
    inset: 0;
    right: 100%;
    transition: 0.5s ease-out;
    transform: translateY(-100%);
}

nav:target {
    transform: translateY(0);
}

```



