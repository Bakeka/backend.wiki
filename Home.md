# SEZIONE INTRODUTTIVA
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

Inizialmente l’inserimento di queste sarà effettuato attraverso la scansione di un QR-Code identificativo univoco pregenerato in-house, con la successiva intenzione di aprire questo processo anche agli utenti. I dati di ogni bacheca verranno inseriti e confermati attraverso la scansione dei suddetti QR-Code, sfruttando il geoposizionamento del dispositivo scansionatore per impostare in automatico la posizione della bacheca (richiedendo l’attivazione gps nel caso in cui non sia già abilitata) e accompagnando l’utente attraverso un rapido sondaggio fine a reperire le informazioni essenziali su di essa, quali: lo scopo di quella bacheca, materiale di cui è fatta, la sua accessibilità e l’area di influenza. 

Durante la compilazione sarà sempre possibile tornare alle domande precedenti e cambiare scelta. Spostarsi alla domanda successiva necessiterà della semplice selezione di una risposta. Conclusa la compilazione e confermando il tutto, la bacheca verrà aggiunta al sistema (o aggiornata se già esistente) e infine visualizzata sulla mappa.
Infine, sarà possibile aggiungere una bacheca anche senza la scannerizzazione del QR-Code, previa registrazione al servizio e autenticazione effettuata, ma sarà comunque necessario trovarsi nei pressi della bacheca, poiché la posizione del dispositivo verrà associata ad essa.

### Links
* Github repository:
  * Frontend: https://github.com/Bakeka/frontend
  * Backend: https://github.com/Bakeka/backend

* Documentazione API: [bakeka.leonardobaldin.me/docs](https://bakeka.leonardobaldin.me/docs)

### Organizzazione repository
* I repository sono divisi in fronted e backend, entrambi pubblici con licenza AGPL-3.0. La scelta di dividere i due repository è stata effettuata  per comodità di branching e per evitare possibili interferenze tra tecnologie che, per quanto entrambe basate su node.js, sono differenti;
* Il branch Master è il principale, mentre lo sviluppo avviene sul canale dev.

```shell
📂 src                  # Codice sorgente
  📂 api                # Inizializzazione endpoint e controller
  📂 entities           # Entità e tipi Enum
⚙️ bakeka.config.json   # Configurazione del backend
📄 Dockerfile           # Container di build ed esecuzione del backend
📄 docker-compose.yml   # Creazione dello stack di servizi
📄 package.json         # Dipendeze, metadati e script di sviluppo

```

### Strategia di branching
* "Feature branching" è stata la strategia scelta per aggiungere funzionalità al software;
* Ogni task o user story, se limitata, viene assegnata ad un membro del gruppo e avrà un suo branch che confluirà poi nel branch dev;
* Ogni fine sprint viene effettuato il merge del branch dev in Master, dopo aver effettuato il testing, per fornire una demo funzionante al cliente;
* Branch database per tutta la parte relativa a mongodb e mongoose.

### Product backlog
> [Shared document - backlog](https://docs.google.com/document/d/1vhAerEAUshKSPwWXPdFabuaBJue64MRFivzyLB_ACuw/edit?usp=sharing)

### Definizione di "Done"
* l'utente finale verifica e conferma la correttezza delle user story;
* il codice viene revisionato in modo reciproco da ogni membro del gruppo;
* standard qualitativi e tecnologici competitivi;
* design full-responsive che permetta la fruizione da qualsiasi dispositivo;
* documentazione del sw completa e revisionata;
* il codice è commentato adeguatamente ed eventuali bug ben documentati;

# Sprint #1
### Goals
Product Owner:
* demo funzionante in cui è possibile navigare la mappa e filtrare i POI
* visualizzazione e navigazione della mappa
* possibilità di inserimento di una bacheca dopo aver scannerizzato il qr code

Development Team: 
* predisposizione di un database prepopolato
* pre-inserimento di bacheche per rendere la demo utilizzabile
* soddisfare i bisogni del cliente
* costruire backend monolitico
* finalizzare l’estetica del front end dello sprint 1

### Sprint Planning
> [Shared document - planning](https://docs.google.com/spreadsheets/d/1U7aMqChTj2nxwNji1Uhi6JJWXTXWT_i5FyyrhzUkZQA/edit?usp=sharing)

Aspetti rilevanti del meeting:
* scelta delle tecnologie da utilizzare: Preact TS, WindiCSS, Vite, Express, Leaflet (OSM), Node 18+, yarn
* essendo in periodo pre-esami e avendo componenti del gruppo lavoratori si è deciso di non effettuare i meeting giornalmente, ma ogni tre giorni, mantenendo comunque un continuo dialogo tramite telegram;
* suddivisione dello sprint in 3 giorni, intesi non come singole giornate, ma come giornate lavorative spalmate sulla durata dello sprint;
* scelta di telegram come strumento coordinativo e comunicativo in quanto rapido, funzionale e con feature utili allo scopo;
* calcolo del tempo disponibile per ogni componente del gruppo, quantificazione e suddivisione delle user story in task e assegnazione di massima delle task tra i membri del gruppo e negli sprint;

### Test cases
> [Shared document - test cases](https://docs.google.com/spreadsheets/d/1BnPiTuAjhoXw3ZZU5BuAV1GB7V8IC18BSAqKpiSUjUU/edit?usp=sharing)

### Sprint review
Aspetti rilevanti del meeting:
Purtroppo lo sprint non si è concluso secondo le aspettative, e per quanto possibile è stata fatta una review basata sul solo frontend e sul backend, prevendo le future modifiche. Il resoconto del meeting riporta che la direzione è quella corretta. 

### Product backlog refinement
Aspetti rilevanti del meeting:
* il PB non ha subito variazioni durante lo sprint, anche questo ha portato ad avere una demo non funzionante in quanto le user story non sono state portate a termine;

### Sprint retrospecting
Aspetti rilevanti del meeting:
* L'utilizzo di tecnologie nuove per il gruppo ha compromesso le stime effettuate, in quanto ci si è trovati ad affrontare molte più problematiche di quelle preventivate;
* La comunicazione era repentina e veloce grazie a telegram, che ha facilitato lo sbloccarsi di alcune fasi;
* Le disponibilità di tempo dei membri del team non sempre potevano essere simultanee, e questo ha portato ad un prolungarsi delle tempistiche del progetto;
* Particolarmente complesso è stato il primo approccio con tutta la documentazione richiesta, in quanto ha occupato molto del tempo che si pensava di dedicare allo sviluppo del codice, soprattutto per un progetto di ridotte dimensioni come questo;

# Sprint #2
### Goals
Product Owner:
* demo funzionante in cui è possibile navigare la mappa e filtrare i POI
* possibilità di inserimento di una bacheca dopo aver scannerizzato il qr code e aggiornamento della stessa
* pagina di inserimento bacheca responsive 

Development Team: 
* concludere user stories rimaste in sospeso dallo sprint precedente
* focalizzazione sul rendere la demo funzionante e performante
* rendere la UI gradevole all'utente
* raggiungibilità del sito da telefono ed aggiornamento bacheca

### Sprint Planning
> [Shared document - planning](https://docs.google.com/spreadsheets/d/1I4PfeRItQ9vRpmIAvYX5M3lXGrVg0IVrBl5BgGMmIvU/edit?usp=sharing)

Aspetti rilevanti del meeting:
* scelta e rivalutazione delle user stories da sviluppare nello sprint 2
* calcolo del tempo disponibile per ogni componente del gruppo, quantificazione e suddivisione delle user story in task e integrazione delle task precedenti

### Test cases
> [Shared document - test cases](https://docs.google.com/spreadsheets/d/1BnPiTuAjhoXw3ZZU5BuAV1GB7V8IC18BSAqKpiSUjUU/edit?usp=sharing)

Il testing è stato implementato attraverso la metodologia del "Human testing": Ogni componente del gruppo, a turno, ha revisionato il codice degli altri, referendo eventuali modifiche e/o migliorie al proprietario della task. Successivamente, utilizzando la stessa metodologia, è stata testata la demo del software, segnalando i bug trovati agli altri componenti del gruppo.

### Sprint review
Aspetti rilevanti del meeting:
* la demo è funzionante e piacevole all'utente
* la demo presenta ancora dei bug che, in base alla priorità, si è deciso di risolvere negli sprint successivi

### Product backlog refinement
Aspetti rilevanti del meeting:
* il product backlog è stato aggiornato modificando le stime per le user story ancora da implementare 

### Sprint retrospecting
Aspetti rilevanti del meeting:
* le performance del gruppo sono migliorate in questo secondo sprint, soprattutto anche alla miglior conoscenza dei linguaggi, che comunque è stata la maggior difficoltà
* altra difficoltà è stato il reperimento di tempo, avvicinandosi al periodo di esame e mantenendo gli impegni extra-universitari, i componenti del gruppo hanno potuto allocare meno spazio al progetto rispetto allo sprint 1
* date le varie difficoltà, di cui le precedenti sono rilevanti esempi, si è parzialmente riusciti a terminare le task rimaste dallo sprint 1, ma non ad implementare tutte quelle inizialmente previste
* la gestione degli utenti è stata spostata ai prossimi sprint, successivamente all'aver fixato e reso stabile l'attuale demo

# Sezione finale

### Stack tecnologico
* Typescript -> 4.7.3
* Node.js -> 18+
* Preact TS -> 10.7.3
* Vite -> 2.9.10
* WindiCSS -> 3.5.4
* leaflet (OpenStreetMaps) -> 1.8.0
* MongoDB
* yarn & pnpm

### Diagramma in
![diagram](https://user-images.githubusercontent.com/58253734/172490510-d3a706fe-f67b-42b9-8271-c6acde60409f.png)
frastrutturale


### CI/CD
Non abbiamo ritenuto necessario implementare i test da collegare poi con Heroku poichè eseguiamo il deploy su server dedicato tramite Docker compose e Ansible.

### Conclusioni
Il progetto è stato più complesso e articolato di quanto ci aspettassimo inizialmente, utilizzando molto più tempo e risorse di quanto preventivato. Per quanto buona parte di questi rallentamenti dipendano dalla scelta delle tecnologie utilizzate non possiamo rinnegarla; infatti sfruttare questo progetto per imparare tutta una serie di nuove tecnologie è stata un'occasione formativa utile ed interessante, anche se avrebbe necessitato di più tempo. Imparare a conoscersi e coordinarsi è stata un'altra parte decisamente time-consuming, che in un ambiente lavorativo normale avrebbe occupato ben più di due settimane.
Nel complesso riconosciamo che il progetto sarebbe potuto, idealmente, andare meglio, ma ci riteniamo soddisfatti del prototipo proposto e degli obiettivi raggiunti, soprattutto alla luce dell'effort personale richiesto.