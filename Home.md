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
//commentare cartelle principali repo
* 

### Strategia di branching
* master per cliente finale in cui provare la demo ogni fine sprint, dev per mantenere il branch di development da cui derivare i branch per ogni task. Branch database per tutta la parte relativa a mongodb e mongoose

### Product backlog: 
* https://docs.google.com/document/d/1vhAerEAUshKSPwWXPdFabuaBJue64MRFivzyLB_ACuw/edit?usp=sharing

### Definizione di "Done"
* l'utente finale ha accettato le user story
* Code reviewed
* Acceptance criteria met
* Functional tests passed
* Non-Functional requirements met
* 

Integrated into a clean build
Promoted to higher level environment
Automated regression tests pass
Feature level functional tests passed
Meets compliance requirements
Functionality documented in necessary user user documentation
Copertura Unit Test minimo 85%
Code review da parte di un altro sviluppatore
Codice integrato frequentemente
Test di accettazione eseguiti senza errori
Documentazione tecnica e funzionale per il manuale utente

### Goal
* Product Owner: demo funzionante in cui è possibile navigare la mappa e filtrare i poi, visualizzazione e navigazione della mappa e voglio poter inserire una bacheca dopo aver scanerizzato il qr code (?)
* Development Team: predisporre un database prepopolato, inserimento punti di bacheche di default per dare un’idea all’utente, voglio soddisfare i bisogni del cliente, costruire backend monolitico -> specificare meglio, finalizzare l’estetica del front end dello sprint 1 e consegnare prodotto funzionante

### Sprint Planning: 
//commentare aspetti rilevanti del meeting
* https://docs.google.com/spreadsheets/d/1U7aMqChTj2nxwNji1Uhi6JJWXTXWT_i5FyyrhzUkZQA/edit?usp=sharing

### Test cases
* https://docs.google.com/spreadsheets/d/1BnPiTuAjhoXw3ZZU5BuAV1GB7V8IC18BSAqKpiSUjUU/edit?usp=sharing

### Sprint review
// commentare aspetti rilevanti del meeting e discussione successiva
* 

### Product backlog refinement
//commentare aspetti rilevanti del meeting e varazione al product backlog
* 

### Sprint retrospecting
//commentare conclusioni del meeting, cosa ha funzionato e cosa no
* 





