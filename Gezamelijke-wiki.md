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
![image](https://github.com/Knetters/Realtime-UltiTV/assets/60781257/a5d48129-2ab3-4042-98cf-0ebbdc0919ab)
