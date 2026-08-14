# Design Pattern, SOLID e Clean Code

Il progetto Evangelium è stato ingegnerizzato seguendo rigorosamente i principi architetturali orientati agli oggetti e le metriche di qualità del software note come Clean Code. L’obiettivo è garantire un sistema comprensibile, manutenibile e resistente all’evoluzione del prodotto.

## Principi SOLID

L'architettura del sistema è stata guidata dall'applicazione dei cinque principi fondamentali della programmazione a oggetti:

**1. Single Responsibility Principle (SRP)**
Ogni componente del sistema possiede una singola responsabilità ben definita e, di conseguenza, ha un solo motivo per cambiare. Questa netta separazione è evidente in classi come `LevelSaver`, `LevelStarter` o `LevelRewardsCalculator`. Nei casi in cui è necessaria una logica più complessa, intervengono classi come `GameplayService`: quest'ultima non implementa logiche di calcolo o salvataggio, ma funge esclusivamente da orchestratore, delegando il lavoro ai servizi di competenza ricevuti come dipendenza.

**2. Open/Closed Principle (OCP)**
Il sistema è aperto all’estensione ma chiuso alla modifica. È possibile introdurre nuove funzionalità senza alterare il codice esistente. L’uso di interfacce come `GameStarter`, `LevelStarter`, `LevelCatalog` e `ViewRouter` garantisce che l'aggiunta di una nuova meccanica richieda semplicemente la creazione di una nuova classe concreta, senza invalidare i contratti già definiti. Ad esempio, il routing dell'interfaccia è astratto e implementato da `SceneManager`: è possibile aggiungere nuove schermate o cambiare le animazioni di transizione senza dover modificare i controller che ne fanno richiesta.

**3. Liskov Substitution Principle (LSP)**
I sottotipi del sistema possono sostituire i tipi base senza compromettere la correttezza del programma. Le implementazioni concrete sono progettate per rispettare fedelmente la semantica delle interfacce. L'implementazione `GameStarterImpl` non aggiunge precondizioni arbitrarie rispetto a quelle previste da `GameStarter`. Questo principio si rivela cruciale soprattutto nel layer di persistenza (`JsonGameRepository` in relazione a `GameRepository`), garantendo che eventuali futuri sistemi di salvataggio (es. su database) possano essere integrati in totale sicurezza.

**4. Interface Segregation Principle (ISP)**
L’architettura evita interfacce monolitiche e dispersive: i contratti espongono un comportamento specifico e minimale. Non esiste un’unica interfaccia globale che gestisca l'intero stato del gioco. Al contrario, `GameState` gestisce il progresso, `LevelProvider` espone unicamente il livello attivo, `GameProvider` incapsula il contesto di sessione e `ShopService` maschera la complessità dell'acquisto di risorse. In questo modo, le classi client non sono mai costrette a dipendere da metodi che non utilizzano, riducendo il carico cognitivo e i rischi di accoppiamento.

**5. Dependency Inversion Principle (DIP)**
Il principio di inversione delle dipendenze è il pilastro fondante di Evangelium. Il dominio non dipende mai dalla UI o dal file system, ma solo da astrazioni. I controller comunicano con interfacce di servizio, non con le loro implementazioni. È compito esclusivo del *Composition Root* decidere quali implementazioni concrete iniettare al momento dell'avvio. Questa netta inversione garantisce l'isolamento della logica applicativa, consentendo di testare il dominio in totale autonomia.

## Clean Code e Qualità del Software

Oltre ai principi strutturali, il codice sorgente rispetta le best practice di scrittura pulita e leggibile:

**Nomenclatura esplicita e coerente**
La scelta dei nomi per classi, metodi e variabili riflette in modo diretto il ruolo del componente, rendendo superflui i commenti esplicativi. Classi come `SceneManager`, `ShopServiceImpl` o `ResourceRegistryImpl` dichiarano immediatamente la propria natura. Lo stesso rigore è applicato ai metodi: azioni come `startNewGame`, `switchScene`, `recordLevelScore` o `canAfford` descrivono il comportamento in modo semantico e privo di ambiguità.

**Funzioni brevi e focalizzate**
Le operazioni sono suddivise in passi logici e circoscritti. La logica di setup della partita, il caricamento di un livello o la gestione del negozio non sono ammassati in metodi chilometrici, ma distribuiti in funzioni brevi e specializzate. Questo approccio favorisce enormemente il debugging e abbassa drasticamente il rischio di introdurre regressioni durante lo sviluppo.

**Gestione dei null e programmazione difensiva**
Il codice adotta una rigorosa validazione esplicita degli input. L'utilizzo di controlli null e condizioni di guardia (*guard clauses*) all'inizio dei metodi previene l'insorgere di stati inconsistenti. Questa programmazione difensiva è essenziale in un sistema basato sulla Dependency Injection e sul caricamento dinamico di file JSON, poiché garantisce che eventuali errori vengano intercettati immediatamente alla radice, senza propagarsi in logiche profonde del dominio.

**Documentazione implicita e commenti mirati**
Seguendo la filosofia del Clean Code, il progetto limita l'uso dei commenti. Un codice ben strutturato tende a essere autoesplicativo grazie ai nomi scelti e all'isolamento delle logiche. I commenti testuali e la Javadoc sono stati riservati esclusivamente per descrivere i contratti delle interfacce pubbliche, spiegare vincoli tecnici non banali o documentare il formato atteso delle risorse esterne.