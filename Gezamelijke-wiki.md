## Bouwen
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
