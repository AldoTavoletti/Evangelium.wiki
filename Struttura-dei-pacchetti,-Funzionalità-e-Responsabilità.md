# Struttura dei pacchetti, Funzionalità e Responsabilità

Questa pagina descrive la struttura logica del progetto Evangelium, con particolare attenzione alle funzionalità implementate e alle responsabilità dei componenti principali. L’obiettivo è fornire una lettura chiara del sistema, senza scendere nei dettagli inutili di ogni singola classe, ma evidenziando i ruoli che ciascun layer svolge all’interno dell’applicazione. È anche possibile consultare i javadocs all'interno del codice.

## Struttura dei pacchetti

* `Main`: classe principale dell’applicazione JavaFX; avvia il sistema chiamando `AppAssembler`.

### `bootstrap`

Questo pacchetto ospita il punto di ingresso dell’applicazione e la costruzione del grafo delle dipendenze.

* `AppAssembler`: assemblatore principale, funge da Composition Root. Qui si costruiscono repository, service, cataloghi, session manager, controller factory e router.
* `DomainFactory`: crea i servizi del dominio, come partite, livelli e gameplay.
* `InfrastructureFactory`: crea la configurazione di Gson, i repository e i registry per le risorse JSON.
* `ControllerFactory`: factory personalizzata per creare i controller JavaFX con dipendenze esterne.

Responsabilità: centralizzare la configurazione del sistema per garantire che tutte le dipendenze siano istanziate in un punto unico, migliorando la testabilità e riducendo l’accoppiamento.

### `model`

Costituisce il nucleo del dominio applicativo. Questo pacchetto ospita le entità di gioco e i concetti fondamentali della logica di business.

Classi principali:

* `Game`: rappresenta una partita completa, includendo il `saveName` e il `GameState`.
* `GameState` e `GameStateImpl`: gestiscono lo stato della partita, includendo l'inventario, i punteggi dei livelli e il profilo del discepolo.
* `DiscipleData`: rappresenta il profilo del discepolo: nome, ordine religioso, aspetto e virtù.
* `Inventory` e `InventoryImpl`: modellano il bagaglio del giocatore, ovvero i testi sacri posseduti.
* `Job`: enumerazione che rappresenta l’ordine religioso scelto dal discepolo.
* `Level`: rappresenta un livello completo, composto dai metadati e dallo scenario narrativo.
* `Score`: punteggio ottenuto in un livello, che racchiude le `Virtues` e lo stato di completamento.
* `Virtues`: record che incapsula i punti di Fede, Speranza e Carità.

Responsabilità:

* rappresentare lo stato del sistema;
* definire le regole di dominio del gioco;
* isolare il codice applicativo da JavaFX e dal file system.

### `service`

Pacchetto delle operazioni applicative: qui risiedono i servizi che orchestrano i casi d’uso.

Sotto-pacchetti principali:

* `service.game`
* `GameStarter`: interfaccia per l’inizio di una nuova partita.
* `GameStarterImpl`: crea la partita, valida il nome di salvataggio e imposta il gioco corrente.
* `GameFactory`: crea l’oggetto `Game` iniziale.
* `GameFactoryImpl`: implementa la creazione concreta del gioco.


* `service.level.gameplay`
* `GameplayService`: definisce il contratto del gameplay attivo nel livello.
* `GameplayServiceImpl`: gestisce il ciclo di una partita in corso, memorizza le risposte e valuta la riuscita del livello.
* `LevelEngine`: gestisce l’iterazione tra le fasi di un livello.
* `LevelEngineImpl`: itera sequenzialmente le fasi di un livello.
* `LevelRewardsCalculator`: calcola i punti ottenuti in base alle risposte.
* `LevelRewardsCalculatorImpl`: assegna ricompense (massime, parziali o nulle) in base alla qualità delle scelte del giocatore.
* `LevelStarter`: avvia un livello.
* `LevelStarterImpl`: carica lo scenario e imposta il livello corrente.
* `LevelSaver`: salva il risultato di un livello.
* `LevelSaverImpl`: salva il punteggio di un livello all'interno della partita corrente.
* `ScriptureCatalog` e `ScriptureCatalogImpl`: catalogano le citazioni sacre e i riferimenti scritturali.


* `service.level.menu`
* `LevelBrowserService`: espone i livelli disponibili e il loro stato (es. sbloccato/bloccato).
* `LevelBrowserServiceImpl`: permette di sfogliare i livelli e visualizzarne i dettagli.
* `LevelCatalog`: catalogo dei livelli.
* `LevelCatalogImpl`: carica i metadati dei livelli dai file JSON.


* `service.shop`
* `ShopService`: contratto per l’acquisto dei libri.
* `ShopServiceImpl`: verifica i testi già posseduti, detrae il costo in virtù e aggiorna l’inventario.


* `service.summary`
* `SummaryService` e `SummaryServiceImpl`: costruiscono il riepilogo da mostrare al termine di tutti i livelli.
* `StatsService` e `StatsServiceImpl`: calcolano le statistiche globali e i risultati dei livelli.


* `service.disciple`
* `DiscipleProfileService`: interfaccia di accesso ai dati del personaggio corrente.
* `DiscipleProfileServiceImpl`: recupera e gestisce il profilo del discepolo.


* `service.save`
* componenti dedicati alla validazione e alla risoluzione dei nomi dei salvataggi.



Responsabilità:

* implementare i casi d’uso dell’applicazione;
* mantenere il dominio pulito e indipendente dai dettagli della UI e della persistenza;
* coordinare i servizi, i cataloghi e i manager di sessione.

### `context`

Pacchetto che gestisce lo stato del gioco in memoria durante l'esecuzione.

* `GameProvider`: interfaccia di sola lettura per il gioco corrente.
* `GameSessionManager`: interfaccia di scrittura per il gioco corrente.
* `GameContextImpl`: implementazione concreta del contesto di gioco.
* `LevelProvider`: interfaccia di sola lettura per il livello corrente.
* `LevelSessionManager`: interfaccia di scrittura per il livello corrente.
* `LevelContextImpl`: implementazione concreta del contesto di livello.

Responsabilità:

* gestire il contesto attivo durante una sessione;
* centralizzare l'accesso allo stato del gioco e del livello;
* consentire ai servizi di operare sullo stato corrente evitando il passaggio continuo di oggetti tra i vari layer.

### `controller`

Pacchetto dedicato ai controller delle schermate JavaFX.

Sotto-pacchetti:

* `controller.menu`
* `MainMenuController`
* `DiscipleCreationController`
* `LoadGameController`


* `controller.session`
* `GameplayController`
* `PlayerMenuController`
* `ShopController`
* `SummaryController`
* `DiscipleHeaderController`



Responsabilità:

* reagire agli eventi generati dall'interfaccia utente;
* interrogare lo stato dei servizi e dei manager di sessione;
* delegare l'esecuzione della logica di business ai servizi competenti;
* aggiornare la vista senza mai inglobare logica applicativa.

I controller fungono esclusivamente da intermediari: ricevono gli input dell'utente, orchestrano le chiamate al dominio e riflettono i mutamenti di stato sui componenti visivi.

### `navigation`

Pacchetto dedicato al routing e alla gestione delle schermate.

* `ViewRoute`: enumerazione delle rotte (schermate) dell'interfaccia utente.
* `ViewRouter`: interfaccia per il cambio scena.
* `SceneManager`: implementazione JavaFX del router. Carica i file FXML e imposta il controller tramite `FXMLLoader`.

Responsabilità:

* gestire la navigazione tra le schermate;
* evitare che i controller conoscano i dettagli implementativi di JavaFX e le logiche di caricamento delle viste.

### `persistence`

Pacchetto dedicato alla persistenza e all'I/O dei dati.

* `ResourceRegistry`: contratto generico per la lettura delle risorse dai file JSON.
* `ResourceRegistryImpl`: implementazione concreta che carica e memorizza in cache le risorse.
* `GameRepository`: interfaccia per il salvataggio e il caricamento delle partite.
* `JsonGameRepository`: implementazione concreta basata su file JSON memorizzati nel file system.
* `AvailableSavesProvider`: interfaccia per il recupero della lista dei salvataggi disponibili.
* `SaveCorruptedException`, `GameStorageException`, `SaveNotFoundException`: eccezioni di dominio specifiche per la persistenza.

Responsabilità:

* serializzare e deserializzare i dati;
* gestire la memorizzazione e il recupero dei file di salvataggio;
* leggere i dati di gioco e i contenuti narrativi dalle risorse locali o dal classpath.

### `dto`

Pacchetto dei dati trasferiti tra i layer e dei record utilizzati per la deserializzazione dei JSON.

Classi principali:

* `Book`
* `DiscipleAsset`
* `LevelMetadata`
* `LevelScenario`
* `LevelPhase`
* `DiscipleResponse`
* `PhaseAnswer`
* `ScriptureResource`
* `Resource`

Responsabilità:

* modellare i dati letti dai file strutturati in JSON;
* rappresentare i Data Transfer Object (DTO) che verranno successivamente mappati negli oggetti della logica applicativa.

### `ui`

Pacchetto contenente i componenti visivi personalizzati per JavaFX.

* `CategoryButtonComponent`
* `LevelCardNode`
* `LevelDetailsNode`
* `ScripturePopup`
* `SaveRowComponent`
* `BookRowComponent`
* `FeedbackAnimator`
* `AlertHelper`

Responsabilità:

* costruire widget e controlli riutilizzabili per l'interfaccia utente;
* ridurre la duplicazione del codice nel layer grafico;
* aumentare la leggibilità e la modularità del codice JavaFX.

### `util`

Pacchetto di classi di supporto e utilità generiche.

* `CircularListNavigator` e `CircularListNavigatorImpl`
* `ImageUtils`
* `SyntaxValidator`
* `SaveNameSyntaxValidator`
* `SaveNameResolver`, `SaveNameResolverImpl`
* `SaveNameFallbackProvider`, `SaveNameFallbackProviderImpl`

Responsabilità:

* supportare funzionalità trasversali, tra cui la validazione degli input, la navigazione ciclica, il calcolo dei nomi di salvataggio e la gestione ottimizzata delle immagini.

### `resources` e Data-Driven Design

La cartella `src/main/resources` non contiene codice eseguibile, ma ospita il nucleo dei contenuti narrativi e visivi, concretizzando un approccio architetturale Data-Driven.

Struttura principale:

* `view/...`: contiene i file fxml.
* `images/...`: contiene le immagini png.
* `gif/...`: contiene le gif.
* `fonts/...`: contiene i font dell'applicazione.
* `css/...`: contiene i fogli di stile.
* `data/books.json`: definisce il catalogo dei testi sacri sbloccabili.
* `data/levels_metadata.json`: stabilisce l'elenco dei livelli, i requisiti di accesso e le ricompense previste.
* `data/scripture.json`: funge da database per le citazioni sacre e i riferimenti scritturali.
* `data/scenarios/...`: cartella contenente i file JSON che delineano i complessi alberi di dialogo e le risposte degli NPC per ogni specifico incontro.

Responsabilità:

* separare nettamente il contenuto narrativo dalla logica di programmazione;
* consentire l'espansione del gioco (aggiunta di nuovi livelli, dialoghi o libri) modificando esclusivamente i file di testo, senza alcuna necessità di ricompilare il codice sorgente.

## Funzionalità implementate

Il sistema, attraverso la sinergia dei pacchetti appena descritti, implementa le seguenti macro-funzionalità:

**Gestione Partita e Profilazione**

* Creazione di un nuovo discepolo, con personalizzazione del nome, dell'aspetto visivo e dell'ordine religioso di appartenenza (Classe).
* Gestione completa del ciclo di vita di una sessione di gioco, supportata da un robusto sistema di salvataggio e caricamento dello stato in formato JSON.

**Core Gameplay e Dialoghi**

* Caricamento dinamico di livelli e scenari narrativi basati su dati testuali esterni.
* Gestione del gameplay suddiviso in fasi, in cui l'utente interagisce con gli NPC selezionando le risposte teologiche e scritturali più pertinenti.
* Sistema di navigazione fluido tra le diverse schermate JavaFX, rigorosamente isolato dalla logica di dominio.

**Economia e Progressione**

* Valutazione delle risposte e conseguente assegnazione di ricompense basate sulle tre virtù teologali (Fede, Speranza e Carità).
* Sistema di progressione che traccia il completamento dei livelli e calcola le statistiche globali del giocatore.
* Implementazione di un Negozio virtuale (Shop) in cui investire i punti virtù accumulati per sbloccare nuovi testi sacri e accedere ai livelli avanzati.