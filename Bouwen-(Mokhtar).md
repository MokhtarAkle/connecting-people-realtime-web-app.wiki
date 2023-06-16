## Opzet Project

We hebben ervoor gekozen om het bouwen van het project op te delen in server-side en client-side code. Ik ben bezig geweest met de server-side implementatie van het project. Ook heb ik de algemene setup gedaan voor het project gebaseerd op eerdere projecten en mijn ervaring met socket.io voor de chatroom opdracht. Het enige probleem waar ik tegen aanliep bij het opzetten was de opzet van de server.listen waarmee ik de site live zou kunnen bekijken. In vorige projecten bevond dit zich in de bin/www folder aangezien de express generator dit zo aanmaakte. Omdat ik hier nog geen vol begrip van had wilde ik dit veranderen naar een manier die ik zelf zou kunnen namaken. Ook was het nodig om dit op een bepaalde manier op te zetten zodat de host Adaptable later de website correct zou kunnen weergeven. De uiteindelijke afhandeling bestaat uit:

```
var port = process.env.PORT || 3000;

server.listen(port, () => {
    console.log('listening on http://localhost:' + port);
  
  });
```

## Session middleware & Implementatie Socket.io

De implementatie van de chatbot die wij gebruiken, maakt gebruik van session middleware om aparte sessies aan te maken die opgeslagen kunnen worden in cookies. Hiermee zou je aparte chatrooms kunnen aanmaken voor gebruikers van de applicatie waarin je later ook terug zou kunnen komen. Gelukkig komt Express met een session middleware manager dus de implementatie was redelijk simpel. De opties die meegegeven worden aan de sessionmiddleware bestaan vooral uit opties voor de cookies en een persoonlijke secret key, deze heb ik onze ENV geplaatst. 

```
const session = require("express-session");

const sessionMiddleware = session({
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: true,
    cookie: {
        secure: false,
        //set expiry time for session to 7 days
        maxAge: 1000 * 60 * 60 * 24 * 7,
    },
});

//using the session middleware
app.use(sessionMiddleware);
io.engine.use(sessionMiddleware);

const session = socket.request.session;
const sessionId = session.id;

  socket.join(sessionId);

```
De socket.io implementatie bestaat uit verschillende messages die worden verstuurd door een bot. De afhandeling van de verschillende stappen in de uiteindelijke applicatie komt door het gebruiken van een switch met verschillende cases. De hele implementatie neemt plaats zodra een gebruiker zich verbind met socket.io, in onze huidige applicatie is dat zodra je de site bezoekt. Vervolgens maak ik gebruik van een emit om een welkomsbericht te sturen waarna de gebruiker een bericht terug kan sturen om verder te gaan met de bot. Ik maak een random variabele aan waarmee ik de voortgang van de switch bijhoud waarna ik nog een bericht emit met de opties voor de gebruiker. Om te checken welke optie er wordt geselecteerd, maak ik gebruik van if en if else statements waarin ik het ontvangen bericht van de gebruiker vergelijk met de nummers die de opties representeren.

```
io.to(sessionId).emit("chat message", {sender: "bot", message: "Welcome to the Coding the curbs support app, say hello to the bot!"});
//a random variable to store the user's progress
let progress = 0
//listen for the chat message event from the client
socket.on("chat message", (message) => {
  let botresponse = "";

  //output the user message to the DOM by emitting the chat message event to the client
  io.to(sessionId).emit("chat message", {sender: "user", message});
   //logic to check the user's progress
  switch(progress){
    case 0:
      //if the user replies, increase the progress and send the default message
      io.to(sessionId).emit("chat message", {sender: "bot", message:`Press any of the following keys to interact with our bot and choose the most relevant topic to your issue: <br>
  1. Frequently asked questions <br>
  2. Contact support <br>
  3. Report an app error <br>
  4. Live support chat <br>`});
      progress = 1;
      break;
    case 1:
      //the user has selected an option, so we check which option they selected
      if(message === "1"){
        botresponse = "You selected option 1 <br> Frequently asked questions: <br> 1. How do I use the application? <br> 2. How do I control the map? <br> 3. Why is the site asking for my location? <br> 4. None of the above (Contact support) <br> Press any other key to return to previous screen";
        progress = 2;
      }else if(message === "2"){
        botresponse = 'You selected option 2 <br> Contact support: <br> You can contact our support team <a href="https:/www.codingthecurbs.com/contact">here</a> <br> Press any other key to return to previous screen';
        progress = 0;
      }
```

Om er zeker van te zijn dat het ontvangen bericht overeenkomt met 1 van de nummer opties maak ik gebruik van een else statement als het ontvangen bericht geen getal tussen 1-5 is. Deze geeft het initiele bericht opnieuw weer en geeft de progress variabele een waarde mee waardoor je terug naar het begin gaat.

```
else{
        //if the user enters an invalid option, we send the default message
        botresponse = "Invalid option <br> Press any of the following keys: <br> 1. Frequently asked questions: <br> 2. Contact support: <br> 3. Report an app error: <br> 4. Live support chat <br>";
//set the progess as 1 until the proper input is recieved
        progress = 1;
        io.to(sessionId).emit("chat message", {sender: "bot", message: botresponse});
        return
      }
```