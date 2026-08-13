# Architettura di Sistema

Evangelium è progettato secondo un'architettura che separa chiaramente le responsabilità, mantenendo la logica applicativa indipendente dall'interfaccia grafica. La scelta di fondo è un una struttura MVC con un Composition Root esplicito: la parte di dominio è scritta in Java puro, senza dipendenze grafiche, mentre la vista è realizzata con JavaFX, FXML e CSS. Questo approccio rende il sistema più leggibile, più testabile e più facilmente estendibile, senza che le componenti di presentazione contaminino il modello di business.

## Pattern MVC e separazione delle responsabilità

Il pattern MVC è applicato in modo sostanziale all'interno dell'applicazione, ma con una lettura moderna del principio: il Model non è solo un insieme di entità, bensì l'intero nucleo applicativo costituito da modelli di dominio, contesti di sessione, servizi e repository. Questa parte non dipende in alcun modo da JavaFX: gli oggetti di dominio, i servizi di gameplay, gli starter di partita, i cataloghi e i componenti di persistenza sono costruiti come classi standard Java, concepite per essere eseguite e validate senza alcuna interazione con il runtime grafico.

La View, invece, è definita dai file FXML e dai fogli di stile CSS presenti nella cartella delle risorse dell'applicazione. Gli elementi visivi sono descritti in termini di layout, controlli e stili, senza contenere logica applicativa. I file FXML definiscono la struttura della schermata e la relazione tra widget e controller, mentre i fogli di stile CSS governano il tema visivo, la tipografia, i colori e le animazioni legate all'esperienza utente. Sono anche utilizzate delle classi Java per la costruzione di componenti grafici dinamici; queste classi sono contenute nella cartella `ui`.

Il punto di raccordo tra i due mondi è rappresentato dai Controller. Essi non implementano la logica del gioco, ma ricevono gli eventi generati dalla vista, interpretano l'input dell'utente e delegano l'esecuzione alle componenti del dominio. In altre parole, il Controller è un ponte di comunicazione: osserva l'interfaccia, richiama i servizi appropriati e aggiorna gli elementi visuali in base allo stato dei modelli.

## Il Controller come ponte di comunicazione

Nei controller di Evangelium, la responsabilità principale è la coordinazione tra interfaccia grafica e applicazione. Un esempio emblematico è il `MainMenuController`: la sua funzione non è costruire regole di gioco, ma rispondere ai click dell'utente, impostare la navigazione tra scene e reinizializzare il contesto di sessione quando necessario. Lo stesso principio vale per i controller delle schermate di gameplay, negozio, caricamento e riepilogo: essi raccolgono eventi, richiamano i servizi del dominio e trasformano i risultati in aggiornamenti della vista.

Questa scelta progettuale è fondamentale. I controller non contengono business logic, non gestiscono logica di validazione complessa, non manipolano direttamente il database o i dati di gioco e non decidono la strategia del sistema. Il loro compito è esclusivamente orchestrare le azioni e presentare lo stato applicativo in forma idonea alla UI. Questa limitazione rende i controller più semplici da testare e riduce significativamente il rischio di accoppiamenti stretti tra la logica e la presentazione.

## Composition Root e Dependency Injection

Il punto di ingresso dell'applicazione è la classe `Main`, che estende `Application` di JavaFX e avvia il bootstrapping tramite `AppAssembler`. È proprio qui che si realizza il Composition Root: un punto centrale in cui vengono create e combinate tutte le dipendenze dell'applicazione.

Nel metodo di avvio, `AppAssembler` crea i componenti infrastrutturali e di dominio:
- il serializer JSON per la persistenza,
- i repository per i salvataggi,
- i manager di sessione per gioco e livello,
- i registry per risorse e metadati,
- i servizi applicativi,
- i navigatori e le componenti di routing.

Successivamente registra i controller nella `ControllerFactory`, cioè in un contenitore minimale di dipendenze che usa un `Callback<Class<?>, Object>` per costruire le istanze richieste da JavaFX. Quando il sistema deve caricare una nuova FXML, il `SceneManager` imposta il `ControllerFactory` su `FXMLLoader`, così il framework crea automaticamente il controller con le dipendenze già pronte. In questo modo, la creazione degli oggetti non è dispersa nella UI, ma centralizzata nel Composition Root.

Questa architettura favorisce la testabilità per almeno tre motivi:
- i servizi sono costruiti in modo esplicito e passati per costruttore;
- i controller non dipendono da dettagli di implementazione grafica;
- la logica applicativa può essere testata indipendentemente dall'interfaccia, sostituendo repository, session manager o servizi con stub o mock.

In pratica, il Composition Root garantisce che il sistema sia configurato una sola volta, in un punto noto, evitando la creazione ad hoc di oggetti all'interno dei controller o della vista.

### Trade-off della scelta adottata

La scelta di implementare un Composition Root personalizzato, anziché utilizzare un framework di Dependency Injection come Spring o una soluzione più ampia, è stata guidata dalla dimensione e dalla natura del progetto. Evangelium è un’applicazione desktop JavaFX con una struttura chiara, ma non richiede il peso architetturale di un container DI completo: l’obiettivo è mantenere il sistema semplice, trasparente e facilmente leggibile. Un custom factory elimina dipendenze esterne, riduce la complessità di configurazione e rende la costruzione delle dipendenze visibile, centralizzata e facilmente verificabile.

Il costo di questa scelta è però evidente: non si ottiene un sistema DI generico, potente e altamente automatizzato; non ci sono funzioni avanzate come auto-wiring, scope complessi, lifecycle management o plugin di integrazione. Inoltre, la creazione di nuove dipendenze richiede sempre una modifica esplicita nel Composition Root. In altre parole, il progetto paga in flessibilità generica, ma guadagna in leggibilità, controllo e semplicità. Per un’applicazione di queste dimensioni, questo compromesso è ragionevole e coerente con l’architettura complessiva.

## Struttura dei pacchetti

La struttura del progetto riflette chiaramente la separazione delle responsabilità:

- `bootstrap`
  - contiene il bootstrapping dell'applicazione e i factory di creazione delle dipendenze (`AppAssembler`, `ControllerFactory`, `DomainFactory`, `InfrastructureFactory`).

- `controller`
  - raccoglie i controller JavaFX, suddivisi per area funzionale:
    - `controller.menu`: menu principale, creazione del discepolo, caricamento partita;
    - `controller.session`: gameplay, negozio, riepilogo, menu del giocatore.

- `model`
  - rappresenta il dominio applicativo: entità come `Game`, `DiscipleData`, `Level`, `Inventory`, `Job`, `Score` e le relative enumerazioni.

- `service`
  - implementa i casi d'uso e la logica applicativa:
    - `game`: avvio e creazione di partite;
    - `level`: caricamento, gameplay, ricompense e salvataggio;
    - `shop`: gestione dell'acquisto di risorse;
    - `summary`: statistiche e sintesi;
    - `disciple`: profilo del discepolo;
    - `save`: gestione dei nomi e dei salvataggi.

- `context`
  - gestisce lo stato attivo della sessione di gioco e del livello in corso (`GameSessionManager`, `LevelSessionManager` e implementazioni concrete).

- `persistence`
  - contiene repository e meccanismi di serializzazione e lettura dei dati persistenti, inclusi i file JSON di salvataggio e di risorse.

- `dto`
  - rappresenta i dati trasferiti tra layer e gli oggetti usati per la deserializzazione dei file JSON, come `LevelMetadata`, `Book`, `DiscipleAsset`, `ScriptureResource`.

- `navigation`
  - definisce la navigazione tra scene e le rotte dell'interfaccia (`ViewRoute`, `ViewRouter`, `SceneManager`).

- `ui`
  - contiene componenti JavaFX riutilizzabili e widget specifici dell'interfaccia, come carte di livello, righe di negozio o componenti personalizzati per l'utente.

- `util`
  - raccoglie classi di supporto generico, come navigatori ciclici, validatori e utility di elaborazione.

- `resources`
  - separa la vista dal codice:
    - `view/`: file FXML per ogni schermata;
    - `css/`: fogli di stile;
    - `data/`: dataset JSON usati per definire personaggi, livelli e testi.

In sintesi, Evangelium adotta una progettazione orientata alla responsabilità e all'accoppiamento debole: il dominio è indipendente dalla UI, i controller sono semplici orchestratori, la vista è dichiarativa e la costruzione delle dipendenze è centralizzata nel Composition Root. Questa combinazione garantisce una struttura pulita, una forte separazione dei problemi e un'ottima base per ulteriori evoluzioni del progetto.