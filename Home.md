Welcome to the the-web-is-for-everyone-interactive-functionality wiki!


# Analyseren

Ik ben bij de OBA gebleven als opdrachtgever. En koos ik de USER STORY #20: Als OBA lid wil ik na het zoeken details van een boek kunnen bekijken, om te beoordelen of ik het boek wil lezen. 

Ik ga verder met de server side rendering opdracht.

Dit is het miro bord met alle user storys:

<img width="678" alt="image" src="https://user-images.githubusercontent.com/34092733/229354770-8dc59baf-c241-42e9-9e9c-501a5bb38849.png">


Ik heb in de DOD gekeken om te kijken wat ik allemaal af moest hebben om klaar te zijn.

Dit zijn de punten waar je dus op moet letten bij het maken van deze opdracht:

 - Je hebt interactieve functionaliteit ontworpen en gemaakt met Node, Express en EJS en een REST API en client-side JS, CSS en HTML
 - Jouw gebruikers kunnen iets achterlaten op jouw website (user generated content)
 - Je website is online gepubliceerd
 - Je hebt gewerkt volgens de verschillende fases van de development-lifecycle en je hebt je proces bijgehouden in de Wiki
 - Je hebt je werk getest in verschillende browsers en devices en de test gedocumenteerd in je wiki
 - Je hebt comments in je Node-code waarmee de server-side code is uitgelegd
 - Je hebt in de Readme bij 'Kenmerken' uitgelegd wat Progressive Enhancement is en hoe je dit hebt toegepast


# Ontwerpen

Tijdens de briefing werd er door de opdrachtgever verteld dat Netflix had gewonnen met hun design, dus koos ik ervoor om een slider te maken van mijn boeken. Ook wil ik de boeken klikbaar maken om zo meer informatie te kunnen zien over het boek en wellicht activiteiten die er bij horen.

Ik ben toen begonnen met schetsen en dit is mijn design uiteindelijk geworden:

Dit is de homepagina met boeken waar je kan zoeken op boeken:

<img width="523" alt="image" src="https://user-images.githubusercontent.com/34092733/224320166-22252353-69e8-436e-ae8c-911a5d21dbbc.png">

Je gaat naar deze pagina wanneer er op een boek wordt geklikt:

<img width="485" alt="image" src="https://user-images.githubusercontent.com/34092733/224320250-7b2236a4-ed40-44a1-85b7-c0373fe709e8.png">


Ook wil ik activiteiten laten zien die horen bij het boek waar je op hebt geklikt, alleen moet ik nog even kijken waar ik die activiteiten ga laten zien.



# Bouwen

Het is mij gelukt om 1 boek te laten zien met alle data van de boek die je aanklikt. Dit deed ik door het goed opstellen van de URL en de OBA ID mee te geven:

```ejs
<% results.forEach(result => { %>
   <a href="/detail?id=<%= result.id %>">
    <article class="boek">
        
        <img class="imageAnimatie" src="<%= result.coverimages %>" alt="boek">

       <h2> <%= result.titles[0] %></h2>
    </article>
    </a>

   <% }) %>
```

Hieronder zie je hoe ik de URL opmaak naar waar de data gestuurd moet worden als je een bepaalde boek reserveerd:

```js
//Hiermee reserveer ik en stuur ik data naar de API
app.post('/reserveer', (request, response) => {
  //De gestuurde data gaat naar de volgende URL:
  const postUrl = 'https://api.oba.fdnd.nl/api/v1/'
  const url = `${postUrl}reserveringen`
```

Hieronder zie je hoe ik de Json post en de URL  en data meegeef. Ook wordt er een check gedaan voor als er wel of geen ID is. Als er geen ID is dan wordt de data niet gepost en kom je op een errorpagina:

```js
 postJson(url, request.body).then((data) => {
    let newReservering = { ... request.body }

    //In de data zit een data.id Hiermee check ik of er een ID aanwezig is voor een boek dat nog niet geresereerd is.
    if (data.data.id) {
      console.log("bliep");
      response.redirect('/') 
    } else {
      //Als het boek al gereserveerd is dan heeft data.data.id geen id meer en krijg je dus een error message.
      console.log("errorrrs")
        const errormessage = `${data.message}: Mogelijk komt dit door het id die al bestaat.`;
        const newData = {
          error: errormessage,
          values: newReservering,
        };
        //hiermee stuur ik de gebruiker daar de error pagina.
        response.render("error", newData);
      }
      console.log(JSON.stringify(data.id));
  })
```



# Testen
Ik heb een met Lighthouse een test uitgevoerd op accesibility en performance. Dit is uit de test gekomen:

<img width="500" alt="image" src="https://user-images.githubusercontent.com/34092733/229355522-f780e29c-774a-450c-aeef-11fbfc6f9b8e.png">


## performance
Dit zijn de statistieken die ik terug kreeg van de performance van mijn website:

<img width="558" alt="image" src="https://user-images.githubusercontent.com/34092733/229355615-cbc612a6-1273-4f99-9ed2-96ef5d4e3bee.png">


## accesibility
Dit is wat ik terug kreeg over de accesibility van mijn website:

<img width="560" alt="image" src="https://user-images.githubusercontent.com/34092733/229355681-e770444f-e5b2-44d0-9ee0-7b83ef744cd4.png">

Ook heb ik mijn website getest op verschillende devices. Zoals een oude telefoon en een tablet. Andere klasgenoten heb ik ook mijn website laten testen om te kijken of zij nog feedback hadden.

<img width="482" alt="image" src="https://user-images.githubusercontent.com/34092733/229078290-c3bf7c35-6c25-4df2-b77d-f70e6861267a.png">



