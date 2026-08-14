# Struttura dei pacchetti, Funzionalità e Responsabilità

Questa pagina descrive la struttura logica del progetto Evangelium, con particolare attenzione alle funzionalità implementate e ai ruoli dei componenti principali. L’obiettivo è fornire una lettura chiara del sistema, senza scendere nel dettaglio di ogni singola classe, ma evidenziando la responsabilità di ciascun layer e il modo in cui essi cooperano per costruire l’applicazione.

## Panoramica funzionale

Evangelium è un RPG narrativo testuale in cui il giocatore interpreta un discepolo e accompagna altri personaggi attraverso crisi spirituali, dubbi morali e tensioni interiori. Il sistema è organizzato in quattro blocchi fondamentali:

- creazione del profilo del personaggio;
- navigazione tra schermate e menu;
- gestione del gameplay e dei livelli;
- persistenza dello stato di gioco e gestione dei contenuti.

L’architettura è costruita per separare:

- il dominio applicativo (modelli, servizi, sessioni);
- la vista (JavaFX, FXML e CSS);
- la persistenza (JSON e filesystem);
- la navigazione tra schermate.

Il risultato è un sistema modulare, leggibile e facilmente estendibile.

## Struttura dei pacchetti

### `it.unicam.cs.mpgc.rpg129852`
Questo è il package radice del progetto e contiene il punto di ingresso dell’applicazione.

- `Main`: classe principale dell’applicazione JavaFX. Avvia il sistema creando un `AppAssembler` e chiamando il metodo `assembleAndRun(primaryStage)`.

Responsabilità:
- avviare il runtime JavaFX;
- iniziare il bootstrapping dell’intera applicazione.

### `bootstrap`
Questo pacchetto contiene il punto di composizione del sistema, ovvero il luogo in cui vengono create e collegate tutte le dipendenze dell’applicazione.

- `AppAssembler`: vero Composition Root del progetto. Qui vengono creati i repository, i cataloghi, i session manager, i servizi e i controller, e viene inizializzata la prima scena.
- `ControllerFactory`: factory personalizzata per creare controller JavaFX con dipendenze esterne.
- `DomainFactory`: costruisce i service del dominio, come partita, livelli e gameplay.
- `InfrastructureFactory`: costruisce la configurazione di Gson, i repository e i registry delle risorse JSON.

Responsabilità:
- centralizzare la creazione delle dipendenze;
- ridurre l’accoppiamento tra i vari layer;
- migliorare la testabilità del sistema;
- garantire che l’applicazione sia costruita in un unico punto noto.

### `model`
Questo package raccoglie il dominio puro del gioco: entità e concetti di business non dipendenti da JavaFX.

Classi più importanti:

- `Game`: rappresenta una partita completa, con nome del salvataggio e stato attuale.
- `GameState` e `GameStateImpl`: definiscono lo stato della partita, inclusi inventario, punteggi dei livelli e virtù accumulate.
- `DiscipleData`: contiene nome, ordine religioso, aspetto e stato morale del personaggio.
- `Inventory` e `InventoryImpl`: rappresentano i libri e gli oggetti posseduti dal discepolo.
- `Job`: enum che rappresenta l’ordine religioso scelto.
- `Level`: modello di un livello, composto da metadati e scenario.
- `Score`: punteggio di completamento di un livello, con virtù e stato di riuscita.
- `Virtues`: record con i tre valori di Fede, Speranza e Carità.

Responsabilità:
- descrivere gli oggetti del dominio;
- modellare la logica di business del gioco;
- tenere il modello indipendente da UI e persistenza.

### `service`
Il package `service` contiene la logica applicativa in forma di casi d’uso. È il layer che coordina le operazioni del gioco.

Sotto-pacchetti principali:

#### `service.game`
- `GameStarter`: contratto per l’avvio di una nuova partita.
- `GameStarterImpl`: crea una partita, valida il nome di salvataggio e imposta il gioco come sessione attiva.
- `GameFactory`: factory per la costruzione del modello `Game`.
- `GameFactoryImpl`: implementazione concreta della creazione del gioco.

Responsabilità:
- inizializzare una nuova sessione di gioco;
- validare e risolvere il nome di salvataggio;
- collegare la partita al contesto attivo dell’applicazione.

#### `service.level.gameplay`
- `GameplayService`: contratto per gestire una sessione di gameplay attiva.
- `GameplayServiceImpl`: gestisce le fasi del livello, raccoglie le risposte e valuta il successo.
- `LevelEngine`: definisce il comportamento di avanzamento tra le fasi.
- `LevelEngineImpl`: itera attraverso le fasi di un livello.
- `LevelRewardsCalculator`: calcola la ricompensa finale.
- `LevelRewardsCalculatorImpl`: assegna ricompense massime, parziali o nulle in base alla qualità delle risposte.
- `LevelStarter`: contratto per avviare un livello.
- `LevelStarterImpl`: carica lo scenario e lo rende attivo.
- `LevelSaver`: salva il risultato di un livello.
- `LevelSaverImpl`: persiste il punteggio del livello nella partita.
- `ScriptureCatalog` e `ScriptureCatalogImpl`: catalogano le citazioni scritturali e i riferimenti disponibili.

Responsabilità:
- gestire il ciclo di un livello;
- valutare le scelte del giocatore;
- calcolare i risultati e il progresso di gioco.

#### `service.level.menu`
- `LevelBrowserService`: contratto per la navigazione e la selezione dei livelli.
- `LevelBrowserServiceImpl`: determina i livelli sbloccati e gestisce le informazioni del catalogo.
- `LevelCatalog`: catalogo dei livelli.
- `LevelCatalogImpl`: carica dal JSON i metadati dei livelli.

Responsabilità:
- rendere disponibili i livelli al menu del giocatore;
- controllare i requisiti di accesso e i prerequisiti di gioco.

#### `service.shop`
- `ShopService`: contratto per l’acquisto dei testi.
- `ShopServiceImpl`: verifica se il giocatore ha abbastanza virtù, controlla l’inventario e applica la transazione.

Responsabilità:
- gestire l’economia interna del gioco;
- consentire l’acquisto dei libri necessari per sbloccare contenuti e livelli.

#### `service.summary`
- `SummaryService`
- `SummaryServiceImpl`
- `StatsService`
- `StatsServiceImpl`

Responsabilità:
- costruire il riepilogo delle prestazioni del giocatore;
- calcolare statistiche e risultati globali.

#### `service.disciple`
- `DiscipleProfileService`
- `DiscipleProfileServiceImpl`

Responsabilità:
- fornire l’accesso ai dati del personaggio attivo;
- gestire il profilo del discepolo in sessione.

#### `service.save`
Contiene la logica per validare e risolvere il nome dei salvataggi.

Responsabilità:
- evitare collisioni tra file di salvataggio;
- validare la sintassi dei nomi;
- gestire casi di esistenza o overwrite.

### `context`
Questo package gestisce lo stato in memoria durante l’esecuzione del gioco.

- `GameProvider`: fornisce accesso in sola lettura al gioco attivo.
- `GameSessionManager`: estende `GameProvider` e aggiunge la capacità di impostare o svuotare la sessione.
- `GameContextImpl`: implementazione concreta del contesto di gioco.
- `LevelProvider`: fornisce accesso in sola lettura al livello attivo.
- `LevelSessionManager`: estende `LevelProvider` e consente di impostare il livello corrente.
- `LevelContextImpl`: implementazione concreta del contesto di livello.

Responsabilità:
- mantenere lo stato attivo del gioco e del livello;
- separare i dati in sessione da quelli persistiti;
- permettere ai servizi di lavorare sul contesto corrente in modo coerente.

### `controller`
Il package `controller` contiene i controller JavaFX. Essi coordinano la vista con il resto del sistema.

Sotto-pacchetti:

- `controller.menu`
  - `MainMenuController`
  - `DiscipleCreationController`
  - `LoadGameController`

- `controller.session`
  - `GameplayController`
  - `PlayerMenuController`
  - `ShopController`
  - `SummaryController`
  - `DiscipleHeaderController`

Responsabilità:
- gestire gli eventi della UI;
- invocare i service del dominio;
- aggiornare la scena e i componenti visivi;
- orchestrare il flusso del gioco senza contenere business logic.

In altre parole, i controller sono una semplice interfaccia di comunicazione tra la vista e la logica applicativa: ricevono input, delegano operazioni e mostrano i risultati.

### `navigation`
Questo package gestisce la navigazione tra le schermate.

- `ViewRoute`: enum con le rotte della UI.
- `ViewRouter`: interfaccia per il cambio scena.
- `SceneManager`: implementazione JavaFX della navigazione, che carica i file FXML tramite `FXMLLoader`.

Responsabilità:
- gestire il cambio di schermata;
- separare la logica di routing dalla logica di gioco;
- evitare che i controller conoscano direttamente i dettagli di JavaFX.

### `persistence`
Package dedicato alla persistenza e ai meccanismi di input/output.

- `ResourceRegistry`: contratto generico per leggere risorse da file JSON.
- `ResourceRegistryImpl`: implementazione concreta che carica e memorizza le risorse.
- `GameRepository`: contratto per persistire e recuperare le partite.
- `JsonGameRepository`: implementazione concreta basata su file JSON nel filesystem.
- `AvailableSavesProvider`: fornisce la lista dei salvataggi disponibili.
- `SaveCorruptedException`
- `GameStorageException`
- `SaveNotFoundException`

Responsabilità:
- serializzare e deserializzare i dati del gioco;
- salvare e recuperare i progressi del giocatore;
- leggere i contenuti narrativi e i dati di configurazione dal filesystem o dal classpath.

### `dto`
Il package `dto` contiene i Data Transfer Object usati per deserializzare i file JSON e rappresentare i dati in ingresso.

Classi principali:

- `Book`
- `DiscipleAsset`
- `LevelMetadata`
- `LevelScenario`
- `LevelPhase`
- `DiscipleResponse`
- `PhaseAnswer`
- `ScriptureResource`
- `Resource`

Responsabilità:
- modellare i dati provenienti da file esterni;
- consentire la lettura strutturata di contenuti come livelli, testi e scenari.

### `ui`
Package con componenti grafici riutilizzabili.

- `CategoryButtonComponent`
- `LevelCardNode`
- `LevelDetailsNode`
- `ScripturePopup`
- `SaveRowComponent`
- `BookRowComponent`
- `FeedbackAnimator`
- `AlertHelper`

Responsabilità:
- costruire widget JavaFX personalizzati;
- ridurre la duplicazione di codice nella UI;
- aumentare la leggibilità delle schermate complesse.

### `util`
Package di utility e supporto trasversale.

- `CircularListNavigator` e `CircularListNavigatorImpl`
- `ImageUtils`
- `SyntaxValidator`
- `SaveNameSyntaxValidator`
- `SaveNameResolver` e `SaveNameResolverImpl`
- `SaveNameFallbackProvider` e `SaveNameFallbackProviderImpl`

Responsabilità:
- supportare la validazione dei dati;
- gestire la navigazione ciclica;
- gestire nomi di salvataggio e utilità grafiche.

## Risorse e contenuti

La cartella `src/main/resources` contiene i contenuti del gioco, separati dal codice.

- `view/...`: file FXML delle schermate.
- `css/...`: fogli di stile JavaFX.
- `images/...`: immagini statiche.
- `data/books.json`: catalogo dei testi sacri.
- `data/levels_metadata.json`: metadati e requisiti dei livelli.
- `data/scripture.json`: citazioni e riferimenti sacri.
- `data/scenarios/...`: dialoghi e risposte degli NPC per ogni livello.

Responsabilità:
- separare il contenuto narrativo dalla logica applicativa;
- rendere il progetto facilmente estendibile tramite file di dati;
- favorire un design dichiarativo, in cui il contenuto è configurato a dati e non scritto direttamente nel codice.

## Funzionalità implementate

Il progetto implementa un insieme coerente di funzionalità:

- creazione del personaggio con nome, aspetto e ordine religioso;
- gestione di una partita, con salvataggio e caricamento dello stato;
- navigazione tra menu e schermate;
- gestione di livelli narrativi a più fasi;
- valutazione delle risposte e determinazione del successo o del fallimento del livello;
- assegnazione di ricompense in termini di Fede, Speranza e Carità;
- sistema di negozio per l’acquisto di testi sacri;
- sblocco dei livelli in base ai libri posseduti;
- calcolo di statistiche del giocatore e riepilogo della partita;
- persistenza strutturata dei dati in JSON.

## Conclusione

Evangelium è costruito secondo una logica chiara e coerente: il dominio è separato dalla UI, le funzionalità sono organizzate in servizi, i controller agiscono come tramite tra vista e sistema, e i contenuti sono trattati come dati esterni. La struttura dei pacchetti riflette proprio questa idea: responsabilità distinte, dipendenze controllate, buon livello di coesione e una forte separazione tra contenuto, logica di business e presentazione.

Questo approccio rende il codice leggibile, testabile e facilmente estendibile, e consente di aggiungere nuovo contenuto o nuove funzionalità senza smontare l’intera architettura del progetto.