## Analyse
We wilde iets origineels doen met een real time functionaliteit. Score bijhouden was te voor de hand liggend dus gingen we nadenken wat er anders kon. We hadden besloten om een pop up scherm te maken. Dit krijgt de gebruiker van het dashboard te zien wanneer er een punt gemaakt is. Er wordt dan informatie van de speler die een punt maakt getoond maar ook de speler die een assist maakt, het aantal pasen en hoe veel turnovers er in een punt geweest zijn.

We besloten na te denken over alle verschillende states die de functionaliteit moest hebben. Dit hebben Sanne en ik vast gelegd in deze [tekening](https://user-images.githubusercontent.com/60781257/242213115-fcbb958d-d8d1-48e0-95d1-498e29288b18.png). Daarna heeft wilde Sanne een ontwerp pagina maken voor de gebruiker die de score gaat invullen. We hebben met z'n alle terug gekeken naar het huidige systeem en daaruit hebben we alle informatie kunnen halen.

## Ontwerpen
Ik heb visueel niet heel veel ontworpen. Vooral Sanne en Milan hebben in deze sprint veel gedaan aan de visuele kant. Ik heb wel de data structuur aan de server kant ontworpen. Ik stuur data naar de server en ik heb goed moeten nadenken hoe en waar ik dat zet zodat het later weer kan worden opgehaald.
![image](https://github.com/Knetters/Realtime-UltiTV/assets/60781257/53755d24-c5ca-4eca-8b75-e44fe91c88e2)


## Bouwen
Ik ben veel bezig geweest met het bouwen. Het client side JavaScript bestand is 325 regels lang geworden! Een groot deel daarvan is socket.io wat de real time functionaliteit laat werken. 

### Code voorbeelden
Er wordt doormiddel van JavaScript data uit een formulier gehaald. Hier is te zien hoe ik de data met JavaScript uit het formulier haal:
```javascript
// Submit the form and emit the "playerScore" event
function submitForm(event) {
  event.preventDefault();

  const teamScored = document.getElementById("teamScored").value;
  const playerScore = document.getElementById("playerScored").value;
  const playerAssist = document.getElementById("playerAssist").value;
  const playerPasses = document.getElementById("playerPasses").value;
  const turnover = document.getElementById("turnover").value;

  socket.emit("playerScore", { team: teamScored, score: playerScore, assist: playerAssist, passes: playerPasses, turnover: turnover});

  document.getElementById("teamScored").value = "";
  document.getElementById("playerScored").value = "";
  document.getElementById("playerAssist").value = "";
  document.getElementById("playerPasses").value = "";
  document.getElementById("turnover").value = "";
}
```

En hier is te zien hoe ik de data weer verstuur met socket.io
```javascript
// Connect to the Socket.IO server
const socket = io();

// Listen for the "scoreUpdate" event and update the UI
socket.on("scoreUpdate", (data) => {
  const team = data.team;
  const score = data.score;
  const assist = data.assist;
  const passes = data.passes;
  const turnover = data.turnover;
  const timeScored = document.getElementById("timer").innerHTML;

  const scoreMessageBlock = document.getElementById("score-message-block");

  if (scoreMessageBlock) {
    const newElement = document.createElement("div");
    newElement.id = "score-message-element";
    newElement.className = "score-message-element";
    newElement.innerHTML = `
    <div class="score-message-wrapper">
                <div class="goal-header-container">
                    <p class="goal-scored">Goal!!!</p>
                    <p class="goal-time">${timeScored}</p>
                </div>
                <div class="line goal-line"></div>

                <p class="team-name team-name-gsap">${team}</p>
                <div class="score-message-container">
                    <div class="left-side-message">
                        <div class="goals-scored">
                            <img class="goal-icon stats-icon" src="/static/img/icon-05.svg" alt="Goal icon">
                            <p>${score}</p>
                        </div>
                        <div class="goals-scored">
                            <img class="assist-icon stats-icon" src="/static/img/icon-04.svg" alt="Assist icon">
                            <p>${assist}</p>
                        </div>
                    </div>

                    <div class="right-side-message">
                        <div class="goals-scored">
                            <img class="passes-icon stats-icon" src="/static/img/icon-06.svg" alt="Passes icon">
                            <p>${passes}</p>
                        </div>
                        <div class="goals-scored">
                            <img class="turnover-icon stats-icon" src="/static/img/icon-07.svg" alt="turnover icon">
                            <p>${turnover}</p>
                        </div>
                    </div>
                </div>
            </div>
    `;

    // Insert the new element before the first child of scoreMessageBlock
    scoreMessageBlock.insertBefore(newElement, scoreMessageBlock.firstChild);
  } else {
    console.error("Score message block not found.");
  }
});
```

Om dit te laten werken heb je verbinding met de server nodig. Hier staat de server side code wat betreft socket.io. Je kan zien dat er een lijst gemaakt wordt met score geschiedenis. Zo kan de client de vorige score nog terug zien ook als de pagina ververst!
### Score geschiedenis
```javascript
// Define an array to store the score history
const scoreHistory = [];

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

## Testen
Op dinsdag 30-05 hebben we een kleine test gedaan. Ook al is het project niet volledig getest. Omdat we veel ultimate wedstrijden gespeeld hebben heb je als maker van een score systeem ook al een beter beeld. Zo moet er een betere turnover knop komen omdat die vaker voorkomen dan je denkt. Het veld waar je paast naar spelers moet visueel beter. En misschien ook anders. 

We kwamen er achter dat de positie van de spelers omwisselt wanneer er een punt gemaakt wordt dus je zou het veld ook moeten kunnen omdraaien als je twee kanten maakt. Er zijn issues gemaakt van alle onderdelen die we door middel van het testen gevonden hebben.

## Integreren
We hebben in één branch gewerkt. Omdat we meestal allemaal in een eigen partial werkte ging dit met weinig merge conflicten. GitHub zorgt er dus voor dat we onze code op één plek kunnen zetten. Doormiddel van railway kunnen we de server omgeving runnen samen met socket.io en kunnen we een live versie van ons project publiceren.