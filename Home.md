### Team Members
| Name               | Matricola | Github profile                               |
| ------------------ | --------- | -------------------------------------------- |
| Leonardo Baldin    | `209653`  | [Link](https://github.com/Baldomo)           |
| Pauline Caldonazzo | `209201`  | [Link](https://github.com/paulinecaldonazzo) |
| Juri Micheli       | `202144`  | [Link](https://github.com/JuriMicheli)       |

### Project Idea
Bakeka è una web app nata con l’intenzione di facilitare gli utenti nella ricerca di diverse tipologie di bacheche presenti sul territorio.
Le bacheche saranno presentate sotto forma di POI all’interno di una mappa, catalogate in tipologie di appartenenza e in base a diversi attributi delle stesse.
Attraverso la legenda e il colore associato ad ogni tipologia sarà possibile identificare la categoria di ogni POI e cliccando su di esso si aprirà un pannello laterale con le informazioni riguardanti la bacheca selezionata.
Nella visualizzazione della mappa verranno mostrate tutte le bacheche nella zona impostata dall’utente, tramite ricerca o trascinamento. Attivando la geolocalizzazione del dispositivo in uso sarà possibile impostare automaticamente la visualizzazione della mappa nella posizione dello stesso.
Tramite un pulsante sarà possibile applicare filtri alla visualizzazione mappa, che permetteranno di rimuovere bacheche in base a requisiti specifici.
Inizialmente l’inserimento di queste sarà effettuato attraverso la scansione di un QR-Code identificativo univoco pregenerato in-house, con la successiva intenzione di aprire questo processo anche agli utenti. I dati di ogni bacheca verranno inseriti e confermati attraverso la scansione dei suddetti QR-Code, sfruttando il geoposizionamento del dispositivo scansionatore per impostare in automatico la posizione della bacheca (richiedendo l’attivazione gps nel caso in cui non sia già abilitata) e accompagnando l’utente attraverso un rapido sondaggio fine a reperire le informazioni essenziali su di essa, quali: lo scopo di quella bacheca, materiale di cui è fatta, la sua accessibilità e l’area di influenza. Durante la compilazione sarà sempre possibile tornare alle domande precedenti e cambiare scelta. Spostarsi alla domanda successiva necessiterà della semplice selezione di una risposta. Conclusa la compilazione e confermando il tutto, la bacheca verrà aggiunta al sistema (o aggiornata se già esistente) e infine visualizzata sulla mappa.
Infine, sarà possibile aggiungere una bacheca anche senza la scannerizzazione del QR-Code, previa registrazione al servizio e autenticazione effettuata, ma sarà comunque necessario trovarsi nei pressi della bacheca, poiché la posizione del dispositivo verrà associata ad essa.

### Links
* Github repository:
  * Frontend: https://github.com/Bakeka/frontend
  * Backend: https://github.com/Bakeka/backend

* Apiary:

### Organizzazione repository
* I repository sono divisi in fronted e backend, entrambi pubblici con licenza AGPL-3.0;
* Il branch Master è il principale, mentre lo sviluppo avviene sul canale dev.

### Strategia di branching
* "Feature branching" è stata la strategia scelta per aggiungere funzionalità al software;
* Ogni task o user story, se limitata, viene assegnata ad un membro del gruppo e avrà un suo branch che confluirà poi nel branch dev;
* Ogni fine sprint viene effettuato il merge del branch dev in Master, dopo aver effettuato il testing, per fornire una demo funzionante al cliente;
* Branch database per tutta la parte relativa a mongodb e mongoose.

### Product backlog: 
* https://docs.google.com/document/d/1vhAerEAUshKSPwWXPdFabuaBJue64MRFivzyLB_ACuw/edit?usp=sharing

### Definizione di "Done"
* l'utente finale verifica e conferma la correttezza delle user story;
* il codice viene revisionato in modo reciproco da ogni membro del gruppo;
* standard qualitativi e tecnologici competitivi;
* design full-responsive che permetta la fruizione da qualsiasi dispositivo;
* documentazione del sw completa e revisionata;
* il codice è commentato adeguatamente ed eventuali bug ben documentati;

### Goal Sprint #1
Product Owner:
* demo funzionante in cui è possibile navigare la mappa e filtrare i POI
* visualizzazione e navigazione della mappa
* possibilità di inserimento di una bacheca dopo aver scannerizzato il qr code

Development Team: 
* predisposizione di un database prepopolato
* pre-inserimento di bacheche per rendere la demo untilizzabile
* soddisfare i bisogni del cliente
* costruire backend monolitico
* finalizzare l’estetica del front end dello sprint 1

### Sprint Planning: 
* https://docs.google.com/spreadsheets/d/1U7aMqChTj2nxwNji1Uhi6JJWXTXWT_i5FyyrhzUkZQA/edit?usp=sharing
Aspetti rilevanti dei meeting:
* asdasda

### Test cases
* https://docs.google.com/spreadsheets/d/1BnPiTuAjhoXw3ZZU5BuAV1GB7V8IC18BSAqKpiSUjUU/edit?usp=sharing

### Sprint review
// Commentare aspetti rilevanti del meeting: demo e discussione successiva
* 

### Product backlog refinement
//Commentare aspetti rilevanti del meeting e variazioni al product backlog

### Sprint retrospecting
//Commentare conclusioni del meeting, cosa ha funzionato, cosa no, adozione di pratiche “agile”, dinamiche di gruppo, spunti per il prossimo sprint, etc.
* 



