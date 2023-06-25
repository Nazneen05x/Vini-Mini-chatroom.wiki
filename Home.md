# WELCOME TO THE VINI-MINI 🥚-CHATROOM WIKI! 


> Je leert in deze deeltaak kleine aanpassingen maken aan een realtime webapp. Daarna leer je de huisstijl van een opdrachtgever toe te passen op deze webapp. Als je tijd over hebt zijn er een aantal uitdagingen, je voegt dan functionaliteit toe aan de chatroom die je als basis krijgt.

### Definitions of done ✅

*  De chatroom staat live en is opgemaakt naar de huisstijl van een opdrachtgever.✔️


## Vini Mini Chatroom 👩🏾‍💻

## Ontwerpen✒️

Ik ben begonnen met het schetsen van een simpele ontwerp. Het ontwerp bevat een logo, patronen en een simpele chatbot (box) met de kleur van de huisstijl van de opdrachtgever.

<img width="700" alt="" src="https://github.com/Nazneen05x/Vini-Mini-chatroom/assets/112861261/f43bddd7-abaf-49a8-a83e-07f4b40a5950">


## Bouwen 🖱️

### Gebruikersnaam 👥

## Html

         <form>


          <label class="gebruikersnaamtitle" for="Gebruikersnaam">Gebruikersnaam</label>
          <input id="Gebruikersnaam" class="Gebruikersnaamtekstvak" type="text" placeholder="type hier uw naam" autocomplete="off" required />


          <label class="gebruikersbericht" for="Bericht">Bericht</label>
          <input id="Bericht" type="text" name="tekst" placeholder="type hier..." autocomplete="off" />


          <!-- <input type="text" autocomplete="off" /> -->
          <button><span>Send</span></button>
        </form>

## Javascript      

let Gebruikersnaam = document.querySelector('#Gebruikersnaam')
let Bericht = document.querySelector('#Bericht')










// Luister naar het submit event
document.querySelector('form').addEventListener('submit', (event) => {
  event.preventDefault()


  // Als er überhaupt iets getypt is
  
if (input.value) {
    // Stuur het bericht naar de server
    // Roelie heeft mij geholpen om gebruiersnaam meesturen in de chat.

    ioServer.emit('message',{ 
      Gebruikersnaam: Gebruikersnaam.value,
      Bericht: Bericht.value
    })


    // Leeg het form field
    Bericht.value = ''
  }
})








// Luister naar berichten van de server

ioServer.on('message', (message) => {
  addMessage(`${message.Gebruikersnaam}: ${message.Bericht}`)


})





## Integreren ⚙️

Ik heb adaptable.io gebruikt om de chatroom live te zetten.

> Bekijk hier de chatroom: https://vini-mini-chatroom.adaptable.app/