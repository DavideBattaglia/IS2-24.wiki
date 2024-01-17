# IS2-24

## Welcome to the IS2-24 Wiki!

### Sezione Introduttiva

**Membri del Team:**
- [Mohammad Doghri](https://github.com/MohammadDoghri) 209221
- [Davide Battaglia](https://github.com/DavideBattaglia) 209563
- [Marco Bertolini](https://github.com/MarcoBertolini1998) 201543

**Project Idea:** 
Applicazione per visualizzare un catalogo di scarpe

**Links:**
- [Api docs](https://shoe-shop-is2.onrender.com/api-docs)
- [Render](https://shoe-shop-is2.onrender.com/login)

**Utente Comune:**
- Email: "a"
- Password: "a"

**Utente Admin:**
- Email: "admin"
- Password: "admin"


## Struttura del Progetto
```plaintext
IS2-24
|-- config                  # Configurazioni del progetto
|   |-- db.js               # Configurazioni del database
|   `-- popolaShoe.json     # Dati di popolamento per le scarpe

|-- middleware              # Middleware del server
|   |-- isAdmin.js          # Middleware per verificare se l'utente è un amministratore
|   `-- tokenChecker.js     # Middleware per verificare i token di autenticazione

|-- models                  # Definizioni dei modelli di dati
|   |-- cart.js             # Modello per il carrello dell'utente
|   |-- shoe.js             # Modello per le informazioni sulle scarpe
|   `-- user.js             # Modello per le informazioni degli utenti

|-- public                  # Risorse pubbliche
|   |-- css
|   |   `-- style.css       # Foglio di stile principale
|   `-- js
|       |-- admin.js        # Script per la pagina admin
|       |-- aggiungi.js      # Script per la pagina di aggiunta
|       |-- cart.js         # Script per la gestione del carrello
|       |-- home.js         # Script per la homepage
|       |-- index.js        # Script principale
|       |-- login.js        # Script per la pagina di login
|       |-- logout.js       # Script per la gestione del logout
|       |-- modifica.js     # Script per la modifica
|       `-- vetrina.js      # Script per la visualizzazione della vetrina

|-- routes                  # Definizioni delle route dell'applicazione
|   |-- addCartRoute.js     # Route per l'aggiunta di elementi al carrello
|   |-- addshoeRoute.js     # Route per l'aggiunta di nuove scarpe
|   |-- adminRoute.js       # Route per le operazioni amministrative
|   |-- cartRoute.js        # Route per la gestione del carrello
|   |-- deleteCartRoute.js  # Route per la rimozione di elementi dal carrello
|   |-- deleteShoeRoute.js  # Route per la rimozione di scarpe
|   |-- loginRoute.js       # Route per la gestione del login
|   |-- modificaRoute.js    # Route per la modifica di elementi
|   |-- protectedRoute.js   # Route protetta
|   |-- registerRoute.js    # Route per la registrazione degli utenti
|   |-- shoeRoute.js        # Route per la gestione delle scarpe
|   `-- updateShoeRoute.js  # Route per l'aggiornamento delle scarpe

|-- tests                   # Test dell'applicazione
|   |-- addCartRoute.test.js  # Test per la route di aggiunta al carrello
|   |-- addshoeRoute.test.js  # Test per la route di aggiunta di nuove scarpe
|   |-- adminRoute.test.js    # Test per le operazioni amministrative
|   |-- app.test.js           # Test dell'applicazione principale
|   |-- cartRoute.test.js     # Test per la route di gestione del carrello
|   |-- deleteShoeRoute.test.js  # Test per la route di rimozione di scarpe
|   |-- jest.setup.js         # Configurazione di Jest
|   |-- loginRoute.test.js    # Test per la route di login
|   |-- registerRoute.test.js # Test per la route di registrazione
|   |-- shoeRoute.test.js     # Test per la route di gestione delle scarpe
|   |-- testConfig.js         # Configurazione dei test
|   `-- updateShoeRoute.test.js  # Test per la route di aggiornamento delle scarpe

|-- views                   # Viste dell'applicazione
|   |-- adminpage.ejs       # Pagina amministrativa
|   |-- aggiungi.ejs        # Pagina di aggiunta
|   |-- carrello.ejs        # Pagina del carrello
|   |-- home.ejs            # Pagina principale
|   |-- index.ejs           # Pagina di indice
|   |-- login.ejs           # Pagina di login
|   |-- logout.ejs          # Pagina di logout
|   |-- modifica.ejs        # Pagina di modifica scarpe
|   |-- navbar.ejs          # Barra di navigazione
|   |-- protected.ejs       # Pagina protetta
|   |-- prova.ejs           # Pagina di prova
|   |-- register.ejs        # Pagina di registrazione
|   `-- vetrina.ejs         # Pagina della vetrina

## File Principali
|-- .gitattributes          # Configurazione Git.
|-- .gitignore              # File e cartelle esclusi dal tracciamento di Git.
|-- app.js                  # Server.
|-- jest.config.js          # Configurazione per Jest.
|-- package-lock.json       # Blocco delle versioni delle dipendenze npm.
|-- package.json            # Informazioni sul progetto e dipendenze.
|-- readme.md               # Questa pagina.
`-- swagger.json            # Documentazione della API Swagger.




• Strategia di Branching: useremo una featured based strategy

• Product backlog ([link a Milestone #4](https://docs.google.com/document/d/1zN3aJ3pH1-AsvFPPDM3nm8CGf08IA-Q-AOO8XE1huo8/edit?usp=sharing))

• Definizione di “Done” : Il codice è revisionato/testato da un altro membro del team la documentazione è scritta e revisionata Il codice è adeguatamente commentato Le richieste delle user stories devono essere soddisfatte almeno in modo essenziale Il codice deve essere condiviso su github 


Sezione Sprint #1

• Goal

L'obiettivo del primo sprint è creare un’applicazione web che renda possibile la visualizzazione delle scarpe presenti nel database.


• Sprint Planning 

Sfruttare al meglio le due settimane prima di Natale in modo da avere un’applicazione funzionante, anche se base, da poter mostrare al professore 


• ([Test cases](https://docs.google.com/spreadsheets/d/1OdiXouOZKA4-IRrfa8CWfM8-oEA7K-OH97G4SLoKAxE/edit?usp=sharing))
  (Inserire link allo spreadsheet dei test cases per lo sprint)

 
• Sprint review (Commentare aspetti rilevanti del meeting: demo e discussione successiva)

Ci siamo trovati un attimo in difficoltà a dedicare il giusto tempo alla programmazione. Questo perché Marco e Mohammad sono rispettivamente in servizio civile e in stage. Con questa constatazione abbiamo deciso di trovarci più volte del previsto in modo da essere più produttivi possibile in quei momenti.


• Product backlog refinement (Commentare aspetti rilevanti del meeting e variazioni al product backlog) 

• Sprint retrospective 

Siamo partiti troppo positivi, quindi per il prossimo sprint ridimensioniamo le nostre aspettative rendendole più realistiche con la nostra disponibilità di tempo
(Commentare conclusioni del meeting, cosa ha funzionato, cosa no, adozione di pratiche “agile”, dinamiche di gruppo, spunti per il prossimo sprint, etc.)


Sezione Sprint #2

 • Goal

Creare un livello admin per l’utente che abbia dei poteri maggiori dell’utente base. 
Creare una pagina carrello. 
Fare i test. 

• Sprint Planning 

Fondamentale sarà l’incontro con il professore per avere le idee un po’ più chiare

Inizio sprint 31/12 fine: 15/01

(Commentare aspetti rilevanti del meeting + inserire link allo Sprint Backlog con tabella e burndown chart) 

• ([Test cases](https://docs.google.com/spreadsheets/d/1OdiXouOZKA4-IRrfa8CWfM8-oEA7K-OH97G4SLoKAxE/edit?usp=sharing))
 (Inserire link allo spreadsheet dei test cases per lo sprint) 

• Sprint review 

Durante questo secondo sprint siamo riusciti ad organizzarci meglio distribuendo il carico di lavoro anche al di fuori dei meeting
(Commentare aspetti rilevanti del meeting: demo e discussione successiva) 

• Product backlog refinement (Commentare aspetti rilevanti del meeting e variazioni al product backlog) 

• Sprint retrospective (Commentare conclusioni del meeting, cosa ha funzionato, cosa no, adozione di pratiche “agile”, dinamiche di gruppo, spunti per il prossimo sprint, etc.) 


Sezione finale 
