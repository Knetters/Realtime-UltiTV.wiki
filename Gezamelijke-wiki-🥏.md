## Analyseren
Wij hebben er voor gekozen om zelf een user story te maken aan de hand van real time data. Een commentator wil door middel van een melding zien door wie er een punt gemaakt is wanneer de score wordt ingevoerd. Hiervoor gebruik je socket.io en stuur je real time data naar een andere pagina. 

We hebben een Morphological chart gemaakt waarin we goed hebben nagedacht over de benodigdheden van onze toepassing.
<img width="863" alt="Screenshot 2023-06-02 at 10 16 05" src="https://github.com/Knetters/Realtime-UltiTV/assets/60781257/866adc9a-b6f1-4efb-9732-181d2a79e2b8">

We hebben gekeken welke states onze melding zou hebben. Daarbij moesten we ook weten wat er allemaal in de melding zou gaan komen. We willen graag de naam van de persoon die gescoord heeft, de assist, het aantal pases en het aantal turnover. We willen ook laten zien op welk moment van de wedstrijd het punt gemaakt is. Daarbij hoort ook een formulier waar je dat allemaal kan invullen. Dit allemaal moest eerst ontworpen worden.

Hier is te zien hoe we hebben nagedacht over de verschillende states binnen het project:

<img width="1040" alt="image" src="https://github.com/Knetters/Realtime-UltiTV/assets/60781257/fcbb958d-d8d1-48e0-95d1-498e29288b18">

## Ontwerpen
In de ontwerpfase heeft Milan zich bezig gehouden met het design van de realtime melding en Sanne heeft in Figma een opzet gemaakt voor de "stats" pagina. Uiteindelijk zijn we met deze opzet de bouwfase in gegaan. Omdat de huisstijl al was bepaald in de vorige sprint is er niet heel veel veranderd aan de stijl. Er zijn wat partials toegevoegd om de score te kunnen doorgeven aan de commentator: een passes field, score form en algemene stats van de twee teams. Hieronder de eerste opzet in Figma. 

<img width="932" alt="Scherm­afbeelding 2023-06-01 om 13 01 59" src="https://github.com/Knetters/Realtime-UltiTV/assets/112857444/a7645694-38e4-4191-8b9a-8cc94f5dc75b">



## Bouwen
### Week 2
Deze sprint was gefocused op het thema real time. Ik heb een socket.io connectie gemaakt aan de server kant. Hierin wordt er kekeken of er er gebruiker is die verbinding maakt en wanneer de verbinding weer verbroken wordt. Ook wordt de geschiedenis van de verstuurde elementen met de data daarin bewaard in een array zodat die niet verloren gaat. Hier is het stukje code aan de server kant:

```javascript
// Socket.IO logic
io.on("connection", (socket) => {
  console.log("User connected");

  // Send the score history to the newly connected client
  socket.emit("scoreHistory", scoreHistory);

  // Listen for the player score event
  socket.on("playerScore", (score) => {
    console.log("Player score data:", score); // Log the data being sent

    // Add the score to the score history array
    scoreHistory.push(score);

    // Emit the player score to all connected clients
    io.emit("scoreUpdate", score);
  });

  // Disconnect event
  socket.on("disconnect", () => {
    console.log("User disconnected");
  });
});
```

Op de website wordt er een formulier ingevuld wat doormiddel van client side JavaScript met een socketverbinding naar de server gestuurd kan worden. Tegelijkertijd wordt de data in een geformateerd element gezet wat terug gestuurd wordt naar de HTML. Zo wordt het form uitgelezen met io:

```javascript
function submitForm(event) {
  event.preventDefault();

  const teamScored = document.getElementById("teamScored").value;
  const playerScore = document.getElementById("playerScored").value;
  const playerAssist = document.getElementById("playerAssist").value;
  const playerPasses = document.getElementById("playerPasses").value;

  socket.emit("playerScore", { team: teamScored, score: playerScore, assist: playerAssist, passes: playerPasses });

  document.getElementById("teamScored").value = "";
  document.getElementById("playerScored").value = "";
  document.getElementById("playerAssist").value = "";
  document.getElementById("playerPasses").value = "";
}
```
Hier is te zien hoe de data in de server wordt ontvangen doormiddel van een socket connectie.

### Week 3
Alle data wordt ook naar de server gestuurd en in de geschiedenis bewaard. Hier is te zien hoe de data naar de server verstuurd wordt.
<img width="1040" alt="Screenshot 2023-05-31 at 10 42 25" src="https://github.com/Knetters/Realtime-UltiTV/assets/60781257/360bbaa8-508f-4c70-9be4-e1ac81e2f51b">

Op deze manier kan je uit een list aan de serverkant gegevens ophalen met socket.io en die in de geschiedenis zetten: 
```javascript
socket.on("scoreHistory", (history) => {
```

Doormiddel van het field kan je aanklikken waar de disc naartoe gegooid wordt en hoe veel passes er gegooid worden in een punt. In het ontwerp telde het veld met de gebruiker mee wanneer er op een onderdeel van het veld geklikt werd. Aan de client side is dit zo gemaakt:
```javascript
if (gridItems) {
  gridItems.forEach((gridItem, index) => {
    gridItem.addEventListener('click', () => {
      clickCount++;
      if (clickCount === 1) {
        gridItem.textContent = "start";
      } else {
        gridItem.textContent = clickCount - 1;
      }
    playerPassesInput.value = clickCount - 1;
    lastClickedIndex = index;
  });
});
```

## Testen
Op dinsdag 30-05 hebben we een kleine test gedaan. Ook al is het project niet volledig getest. Omdat we veel ultimate wedstrijden gespeeld hebben heb je als maker van een score systeem ook al een beter beeld. Zo moet er een betere turnover knop komen omdat die vaker voorkomen dan je denkt. Het veld waar je paast naar spelers moet visueel beter. En misschien ook anders. 

We kwamen er achter dat de positie van de spelers omwisselt wanneer er een punt gemaakt wordt dus je zou het veld ook moeten kunnen omdraaien als je twee kanten maakt. Er zijn issues gemaakt van alle onderdelen die we door middel van het testen gevonden hebben.

## Integreren
We hebben in één branch gewerkt. Omdat we meestal allemaal in een eigen partial werkte ging dit met weinig merge conflicten. GitHub zorgt er dus voor dat we onze code op één plek kunnen zetten. Doormiddel van railway kunnen we de server omgeving runnen samen met socket.io en kunnen we een live versie van ons project publiceren.