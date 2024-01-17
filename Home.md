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
- User: "professore"
- Password: "professore"

**Utente Admin:**
- User: "admin"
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

``````

## Dettagli del Progetto

• **Strategia di Branching:** Useremo una strategia basata sulle feature.

• **Product Backlog:** [Link a Milestone #4](https://docs.google.com/document/d/1zN3aJ3pH1-AsvFPPDM3nm8CGf08IA-Q-AOO8XE1huo8/edit?usp=sharing)

• **Definizione di “Done”:**
  - Il codice è revisionato/testato da un altro membro del team.
  - La documentazione è scritta e revisionata.
  - Il codice è adeguatamente commentato.
  - Le richieste delle user stories devono essere soddisfatte almeno in modo essenziale.
  - Il codice è condiviso su GitHub.
## Sprint #1

• **Goal:**
  L'obiettivo del primo sprint è creare un'applicazione web che renda possibile la visualizzazione delle scarpe presenti nel database.

• **Sprint Planning:** [Sprint Backlog](https://docs.google.com/spreadsheets/d/1R4Fi4ZvWzyJrJm5Y0_Onkxh6DAVF-Q-ndCr8gOTycqU/edit?usp=sharing)
  Sfruttare al meglio le due settimane prima di Natale per avere un'applicazione funzionante, anche se di base, da poter mostrare al professore.

• **Test Cases:** [Link allo Spreadsheet dei Test Cases](https://docs.google.com/spreadsheets/d/1OdiXouOZKA4-IRrfa8CWfM8-oEA7K-OH97G4SLoKAxE/edit?usp=sharing)

• **Sprint Review:**
  Ci siamo trovati in difficoltà a dedicare il giusto tempo alla programmazione a causa degli impegni lavorativi di alcuni membri del team. Abbiamo deciso di aumentare il numero di incontri per essere più produttivi.

• **Product Backlog Refinement:**
  Aggiornamento del backlog in base agli sviluppi durante lo sprint.

• **Sprint Retrospective:**
  Siamo partiti troppo positivi, quindi per il prossimo sprint ridimensioneremo le nostre aspettative rendendole più realistiche in base alla nostra disponibilità di tempo.

## Sprint #2

• **Goal:**
  - Creare un livello admin per l'utente con maggiori poteri rispetto all'utente base.
  - Creare una pagina carrello.
  - Eseguire i test.

• **Sprint Planning:** [Sprint Backlog](https://docs.google.com/spreadsheets/d/1R4Fi4ZvWzyJrJm5Y0_Onkxh6DAVF-Q-ndCr8gOTycqU/edit?usp=sharing)
  Fondamentale sarà l'incontro con il professore per avere idee più chiare.

• **Test Cases:** [Link allo Spreadsheet dei Test Cases](https://docs.google.com/spreadsheets/d/1OdiXouOZKA4-IRrfa8CWfM8-oEA7K-OH97G4SLoKAxE/edit?usp=sharing)

• **Sprint Review:**
  Durante questo secondo sprint ci siamo organizzati meglio distribuendo il carico di lavoro anche al di fuori degli incontri.

• **Product Backlog Refinement:**
  Aggiornamento del backlog in base agli sviluppi durante lo sprint.

• **Sprint Retrospective:**
  Abbiamo migliorato la distribuzione del lavoro, aumentando l'efficienza anche al di fuori degli incontri.

## Sezione Finale
• ** stack tecnologico utilizzato**
> Jest per fare i test
> MongoDB come database
> Render per il deploy
> Bcrypt per la codifica della password 
> jsonwebtoken per l'autenticazione del token

• **Conclusioni**

> Sian soddisfatti del nostro progetto nonostante non siamo riusciti a completare tutte le user story. Questo perché come spiegato precedentemente eravamo partiti molto ottimisti e poi abbiamo compreso quanto fossimo limitati dai rispettivi lavori.

