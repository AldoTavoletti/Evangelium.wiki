# `it.unicam.cs.mpgc.rpg129852`

- `Main`: fa partire l'applicazione invocando il Composition Root.

## `bootstrap`

Fornisce un punto unico di istanziazione delle classi concrete e dei servizi: un Composition Root. Queste classi vengono poi passate, utilizzando le relative interfacce, ai controller che le necessitano. Costruisce un vero e proprio Dependency Injection artigianale.

- `AppAssembler`: funge da Composition Root dell'applicazione.
- `DomainFactory`: fornisce metodi statici per la creazione di servizi di dominio complessi.
- `InfrastructureFactory`: fornisce metodi statici per la creazione di servizi che operano a livello di infrastruttura (repository, Gson, registries).
- `ControllerFactory`: permette di istanziare i controller passandogli delle dipendenze; senza di esso si potrebbero invocare solo i costruttori no-argument dei controller.

## `context`

Si occupa di mantenere il contesto attuale della sessione, sia per il `Game` in generale, che per il singolo `Level` in esecuzione.

### `context.game`

- `GameProvider`: interfaccia che fornisce accesso di sola lettura al `Game` corrente.
- `GameSessionManager`: interfaccia che fornisce accesso di lettura e scrittura al `Game` corrente (estende `GameProvider`).
- `GameContextImpl`: classe concreta che gestisce lo stato del `Game` corrente.

### `context.level`

- `LevelProvider`: interfaccia che fornisce accesso di sola lettura al `Level` corrente.
- `LevelSessionManager`: interfaccia che fornisce accesso di lettura e scrittura al `Level` corrente (estende `LevelProvider`).
- `LevelContextImpl`: classe concreta che gestisce lo stato del `Level` corrente.

## `controller`

### `controller.menu`

- `MainMenuController`
- `DiscipleCreationController`
- `LoadGameController`

### `controller.session`

- `PlayerMenuController
- `GameplayController`
- `ShopController`
- `SummaryController`
- `DiscipleHeaderController`

## `dto`

- `Resource`: interfaccia che deve essere estesa da ogni DTO che viene recuperato dai registry. Impone di avere un ID.

### `dto.book`

- `Book`: DTO per recuperare i libri da `books.json`.

### `dto.disciple`

- `DiscipleAsset`: DTO per recuperare gli asset del discepolo da `characters_assets.json`.

### `dto.game`

- `NewGameRequest`: record per il passaggio più sicuro dei parametri nella creazione e lo start di un nuovo `Game`.

### `dto.level`

- `LevelMetadata`: DTO per i metadati di un livello.
- `LevelScenario`: DTO per lo scenario di un livello.
- `Npc`: record dell'NPC di uno scenario.
- `LevelPhase`: record di una singola fase di uno scenario.
- `DiscipleResponse`: record di una singola possibile risposta in una fase.
- `ScriptureResource`: DTO per il testo della Scrittura a cui si riferisce una risposta.
- `PhaseAnswer`: enum della valutazione della risposta fornita in una fase. Mappa il "voto" fornito ad una risposta con il relativo `healValue`.

## `model`

### `model.disciple`

- `DiscipleData`: rappresenta il profilo del discepolo e le virtù acquisite.
- `Inventory` e `InventoryImpl`: gestisce l'inventario del discepolo, contenente i libri da lui acquistati.
- `Job`: enum per classificare il lavoro (l'ordine di appartenenza) del discepolo, mappandolo con una stringa descrittiva leggibile.

### `model.game`

- `GameState` e `GameStateImpl`: gestisce lo stato della partita/salvataggio, tenendo traccia del profilo del discepolo, del suo inventario, dei punteggi acquisiti nei livelli e del numero totale di tentativi effettuati. È questa la classe che viene effettivamente salvata in memoria.
- `Game`: record che rappresenta una sessione di gioco completa, associando il `GameState` al corrispondente nome del file di salvataggio.

### `model.level`

- `Level`: record che rappresenta un livello completo giocabile nel gioco, associando i suoi metadati al relativo scenario.
- `Score`: record che rappresenta il risultato ottenuto nel giocare un livello. Associa le virtù acquisite allo stato di completamento del livello.
- `LevelCompletionState`: enum che rappresenta i vari possibili stati di completamento di un livello (NONE, FAILED, GOOD, PERFECT).
- `LevelCategory`: enum per distinguere le diverse categorie di livelli (Fede, Speranza e Carità).
- `ProblemType`: enum che distingue i problemi da affrontare nei vari livelli.

### `model.virtues`

- `Virtues`: record che raggruppa insieme i punti ottenuti in Fede, Speranza e Carità.

## `navigation`

`ViewRouter` e `SceneManager`: permette il caricamento dei file FXML e la transizione tra scene, iniettando le dipendenze nei controller tramite la `ControllerFactory`.

- `ViewRoute`: enum che distingue i vari paths delle view.

## `persistence`

- `ResourceRegistry` e `ResourceRegistryImpl`: carica le risorse dal classpath dell'applicazione e le deserializza utilizzando Gson.

### `persistence.game`

- `AvailableSavesProvider`: interfaccia che fornisce accesso di sola lettura alla lista di salvataggi disponibili.
- `GameRepository` e `JsonGameRepository`: permette di salvare, caricare ed eliminare le partite, e anche di recuperare i salvataggi disponibili. 

### `persistence.level`

- `ScenarioLoader` e `ScenarioLoaderImpl`: utilizza Gson per recuperare gli scenari dei livelli, filtrando le risposte disponibili in base al `Job` del discepolo.

## `service`

### `service.book`

- `BookCatalog` e `BookCatalogImpl`: permette l'accesso ai libri disponibili in `books.json`.

### `service.disciple`

- `DiscipleProfileService` e `DiscipleProfileServiceImpl`: permette di ottenere i dati del discepolo corrente e di recuperare il suo GIF path.

### `service.game`

- `GameFactory` e `GameFactoryImpl`: permette di creare un nuovo `Game` utilizzando i dati scelti dall'utente nella creazione del discepolo. Viene utilizzata per creare nuove partite, non per istanziare partite caricate dalla memoria.
- `GameStarter` e `GameStarterImpl`: permette di far partire una nuova partita, salvandola con un nome valido e impostandola come partita corrente.

### `service.level`

#### `service.level.gameplay`

- `GameplayService` e `GameplayServiceImpl`: funge da orchestratore del gameplay di un livello, delegando a componenti specifici (iniettati tramite DI) i compiti.
- `LevelEngine` e `LevelEngineImpl`: gestisce l'iterazione sequenziale delle fasi di un livello.
- `LevelRewardsCalculator` e `LevelRewardsCalculatorImpl`: gestisce l'assegnamento dei punti virtù acquisiti dal livello, in base allo stato di completamento raggiunto.
- `LevelSaver` e `LevelSaverImpl`: salva lo `Score` ottenuto del livello appena giocato.
- `LevelStarter` e `LevelStarterImpl`: fa partire un livello recuperando lo scenario (compito delegato al `ScenarioLoader`) e aggiornando il contesto del livello corrente (compito delegato al `LevelSessionManager`).
- `ScriptureCatalog` e `ScriptureCatalogImpl`: permette l'accesso ai testi della Scrittura presenti in `scripture.json`, da mostrare nelle risposte.

#### `service.level.menu`

- `LevelBrowserService` e `LevelBrowserServiceImpl`: fornisce i dati necessari a sfogliare i livelli nel Player Menu.
- `LevelCatalog` e `LevelCatalogImpl`: permette di accedere ai metadati dei livelli presenti in `levels_metadata.json`

### `service.save`

- `SaveNameFallbackProvider` e `SaveNameFallbackProviderImpl`: fornisce un meccanismo di fallback per la generazione di nomi di salvataggio validi quando l'utente non ha specificato nessun nome.
- `SaveNameResolver` e `SaveNameResolverImpl`: orchestra il processo di determinazione di un nome di salvataggio valido.
- `SaveNameSyntaxValidator`: si occupa di verificare se un certo nome di salvataggio sia valido sintatticamente.

### `service.shop`

- `ShopService` e `ShopServiceImpl`: gestisce il servizio di negozio di libri. 

### `service.summary`

- `StatsService` e `StatsServiceImpl`: aggrega i dati della partita corrente e del catalogo dei livelli per fornire le statistiche di gioco.
- `SummaryService` e `SummaryServiceImpl`: verifica se tutti i livelli sono stati vinti per capire se deve essere mostrato il summary finale. Utilizza una variabile di stato per verificare se il summary è già stato mostrato in questa sessione di gioco.

## `ui`

### `ui.common`

- `AlertHelper`: classe di utilità offre metodi statici per mostrare alerts di errore o di conferma.
- `FeedbackAnimator`: anima l'etichetta di feedback che appare dopo che l'utente sceglie una risposta.

### `ui.level`

- `LevelCardNode`: un componente UI personalizzato per rappresentare una level card selezionabile.
- `LevelDetailsNode`: un componente UI personalizzato per mostrare informazioni dettagliate rispetto a uno specifico livello selezionato.
- `ScripturePopup`: un componente UI personalizzato per mostrare l'intero verso della Scrittura corrispondente a una risposta disponibile in una fase di un livello.

### `ui.playermenu`

- `CategoryButtonComponent`: un componente UI personalizzato per rappresentare il bottone di una specifica categoria di livelli da mostrare nella Toolbar.

### `ui.save`

- `SaveRowComponent`: un componente UI personalizzato per rappresentare un singolo salvataggio nella schermata di caricamento di una partita memorizzata.

### `ui.shop`

- `BookRowComponent`: un componente UI personalizzato per rappresentare un libro disponibile nello shop.

## `util`

- `CircularListNavigator` e `CircularListNavigatorImpl`: permette di navigare una lista di elementi in maniera circolare.
- `ImageUtils`: classe di utilità per caricare un immagine.
- `SyntaxValidator`: interfaccia per la validazione di una stringa.

### `resources` e Data-Driven Design

La cartella `src/main/resources` non contiene codice eseguibile, ma ospita il nucleo dei contenuti narrativi e visivi, concretizzando un approccio architetturale Data-Driven.

- `view/...`: contiene i file FXML.
- `images/...`: contiene le immagini PNG.
- `gif/...`: contiene le GIF.
- `fonts/...`: contiene i font dell'applicazione.
- `css/...`: contiene i fogli di stile.
- `data/books.json`: definisce il catalogo dei testi sacri acquistabili.
- `data/levels_metadata.json`: elenco dei livelli con i relativi metadati.
- `data/scripture.json`: funge da database per i testi della Scrittura selezionabili nelle risposte.
- `data/scenarios/...`: cartella contenente gli scenari dei livelli.