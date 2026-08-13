# Persistenza e Data-Driven Design

La persistenza di Evangelium è stata concepita come una componente separata dal nucleo di dominio, in linea con il principio di inversione delle dipendenze e con la volontà di mantenere il codice di gioco indipendente dalle tecnologie di I/O. L’applicazione utilizza un repository astratto per la persistenza dei salvataggi e un set di registri per la lettura delle risorse di contenuto. In questo modo, la logica del gioco non conosce i dettagli della serializzazione né del filesystem, ma interagisce con un’astrazione che espone un comportamento ben definito.

## Persistenza dei salvataggi

I dati di partita vengono salvati in formato JSON nella directory utente `~/.evangelium/saves`. Questa scelta rende il sistema portabile e accessibile senza richiedere database esterni o dipendenze complesse. La classe `JsonGameRepository` implementa il contratto di `GameRepository` e si occupa della creazione della directory (nel caso non sia già stata creata), della scrittura dei file, della lettura e della rimozione dei salvataggi.

Ogni partita è serializzata come un file con estensione `.json`, il cui nome coincide con il nome del salvataggio scelto dal giocatore. All’interno del file vengono salvati, in forma strutturata, tutti gli elementi essenziali del progresso: profilo del discepolo, inventario dei libri, punteggi per livello e numero totale di tentativi. La struttura è volutamente semplice e coerente con il dominio del gioco: non esiste una rappresentazione disgiunta fra la logica del software e il contenuto persistito, ma un modello unico che il repository legge e riscrive in modo trasparente.

La scelta di salvare lo stato in JSON presenta anche un vantaggio pratico importante: i dati sono facilmente ispezionabili e, in caso di errore o file corrotto, è possibile rilevare in modo preciso il problema. La repository implementa controlli di validazione e solleva eccezioni specifiche per file mancanti, salvataggi corrotti e directory non accessibili. In questo modo, la persistenza non è solo un meccanismo di archiviazione, ma una componente robusta, osservabile e correttamente isolata rispetto al resto dell’applicazione.

## Struttura dei file JSON del progetto

Il progetto fa ampio uso di file JSON come rappresentazione canonica dei contenuti. Questa scelta conferisce al sistema una forte componente dichiarativa: il software non “scrive” il mondo di gioco a mano, ma legge dati già definiti e li interpreta in runtime. Il risultato è un modello di gioco facilmente modificabile, estendibile e coerente con il principio di data-driven design.

La struttura è organizzata per tipi di risorsa. I file principali definiscono rispettivamente:
- i libri disponibili nel negozio;
- i metadati dei livelli;
- i contenuti narrativi delle scenari;
- le risorse testuali usate nei dialoghi.

### File dei libri

Il file dei libri descrive ogni volume presente nel gioco in termini di identificatore, nome visualizzato e costo in virtù. Ogni record contiene quindi:
- un ID unico;
- un nome leggibile per l’interfaccia;
- un insieme di valori di Fede, Speranza e Carità che rappresenta il prezzo di accesso.

La logica di negozio non deve inventare la struttura di un libro: la legge direttamente dal dato. Questo rende il sistema estremamente flessibile: aggiungere un nuovo libro significa semplicemente inserire un nuovo record nel file, senza dover estendere o rifare il codice del negozio.

### File dei metadati dei livelli

I metadati dei livelli definiscono le caratteristiche di accesso e di progresso di ciascun scenario. Un livello è descritto per:
- ID del livello;
- categoria tematica;
- titolo;
- descrizione narrativa;
- ricompense massime;
- libri richiesti per lo sblocco;
- percorso dello scenario associato.

Questa struttura separa la definizione del contenuto narrativo da quella della sua logica di accesso. Un livello è quindi un dato, non un frammento di codice. L’applicazione, una volta letti i metadati, sa come esporre il livello nel menu del giocatore, come verificare i prerequisiti e come associarlo alla scena corretta.

### File degli scenari

Gli scenari sono il cuore del gameplay e sono modellati come dati strutturati. Ogni scenario contiene:
- il nome dell’NPC;
- il percorso dell’immagine del personaggio;
- il tipo di problema da affrontare;
- il valore massimo del problema da risolvere;
- la sequenza delle fasi di dialogo.

Ogni fase, a sua volta, contiene:
- il dialogo dell’NPC;
- la lista delle possibili risposte;
- per ciascuna risposta: il riferimento scritturale, il valore di guarigione, e il ruolo richiesto per sceglierla.

Questa struttura è fondamentale per il gameplay: la risposta non è libera da vincoli, ma dipende dal contesto narrativo e dall’ordine religioso del giocatore. In questo modo il codice del gioco non gestisce manualmente la logica di dialogo, ma si limita a interpretare i dati contenuti nel file.

### File delle scritture

Un altro esempio rilevante del data-driven design è rappresentato da `scripture.json`, il file che raccoglie le citazioni sacre e i testi di riferimento usati all’interno dei dialoghi. In questo caso, il contenuto non è codificato direttamente nei controller o nei servizi, ma è definito come un insieme di record con un identificatore univoco e un testo associato. In pratica, ogni citazione è descritta come:
- un id, univoco e facilmente referenziabile;
- un campo text, contenente il passo scritto o la citazione del santo.

Questo modello è fondamentale per il gameplay: quando una risposta di un NPC contiene un riferimento scritturale, il sistema non deve “sapere” a mano il testo corrispondente, ma semplicemente recupera la risorsa tramite il suo ID. La logica del gioco legge un dato, lo associa alla risposta e lo mostra all’utente senza introdurre dipendenze tra il codice applicativo e il contenuto narrativo.

## Data-Driven Design

Evangelium adotta un modello di data-driven design per gran parte dei contenuti del gioco. Non sono solo i salvataggi a essere esterni al codice: anche i libri, i metadati dei livelli, i requisiti di sblocco e le scenari di conversazione sono indipendenti dalla logica applicativa e risiedono in file JSON. La struttura è volutamente dichiarativa: i dati sono descritti in un formato leggibile e facilmente modificabile senza dover toccare la logica di business.

Questo approccio presenta diversi vantaggi. In primo luogo, consente di modellare il contenuto del gioco in modo modulare: livelli, scenari, libri e risorse sono definiti in file separati e poi caricati in registri dedicati. Il gioco non richiede una nuova build per aggiungere un nuovo livello o un nuovo testo: basta aggiornare il dataset correttamente e il sistema lo interpreta in modo standardizzato.

In secondo luogo, rende il progetto più facilmente espandibile e testabile. La catalogazione dei livelli e dei libri avviene tramite registri generici che mappano un identificatore univoco a un oggetto di dominio. Il codice applicativo opera quindi su astrazioni e non sul formato concreto dei dati. La modifica delle risorse non obbliga a rifare il codice del gameplay: basta aggiornare i file JSON e i registri si ricaricano di conseguenza.

In terzo luogo, garantisce coerenza tra contenuto narrativo e runtime. Le risposte dei dialoghi, i requisiti dei livelli, i prezzi dei libri e le ricompense massime sono tutti descritti come dati strutturati. Questa rappresentazione favorisce la trasparenza del design: la stessa informazione che il designer o lo scrittore vuole esprimere nel gioco è la stessa che il sistema usa in fase di esecuzione. La distinzione tra contenuto e comportamento è così netta che il sistema diventa una sorta di motore narrativo parametrizzato.

## Registri e risorse

Il progetto utilizza una struttura generica di registri per leggere e memorizzare le risorse. `ResourceRegistryImpl` carica una lista di oggetti JSON da un file presente nel classpath, li deserializza con Gson e li associa per chiavi univoche. Il vantaggio è che la logica di accesso ai contenuti è uniforme per tutte le risorse: i libri, i livelli, le scritture e le scenari sono tutti interpretati nello stesso modo. In questo senso, la persistenza non è un dettaglio tecnico dell’architettura, ma un principio strutturale dell’intero progetto.

L’uso della mappa per ID favorisce una navigazione efficiente e predicibile. Il sistema può richiedere un libro, un livello o uno scenario tramite identificatore immediatamente e senza avere a che fare con la loro rappresentazione semantica. La persistenza e la lettura dei dati diventano quindi una parte liscia e trasparente del ciclo di vita del gioco.

## Gson come motore di serializzazione

La serializzazione e deserializzazione dei dati è affidata a Gson. Questa scelta è adeguata al progetto perché il sistema usa principalmente JSON come rappresentazione canonica dei dati e non richiede complessità superiore, come ORM o database relazionale. Il configuratore di infrastrutture crea un’istanza di `Gson` adeguata agli oggetti del dominio, includendo adattamenti specifici per interfacce come `Inventory`, che richiedono una corretta deserializzazione.

In questa prospettiva, la persistenza si riduce a un semplice e controllato passaggio tra dati e oggetti Java, senza contaminare il modello del dominio con dettagli di I/O. È una soluzione minima, ma altamente adeguata alla scala e alla natura del progetto.

## Impegno verso un design dichiarativo

L’insieme di repository, registri e file JSON dimostra un orientamento dichiarativo del sistema: il contenuto è detto dai dati, non costruito a mano nel codice. Questo approccio si allinea perfettamente con la natura del progetto, che è un RPG narrativo basato su dialoghi, immagini, testi e risorse. I dati definiscono il mondo del gioco, i servizi ne coordinano il comportamento e l’interfaccia li presenta al giocatore.

La persistenza e il data-driven design, quindi, non sono semplici dettagli implementativi: rappresentano un principio architetturale del progetto, capace di rendere il contenuto esplicito, facilmente gestibile e coerente con la logica di gameplay. In un gioco come Evangelium, dove la narrazione, la selezione delle risposte e la progressione dipendono in modo diretto dalle risorse, questa scelta è non solo efficace ma essenziale.