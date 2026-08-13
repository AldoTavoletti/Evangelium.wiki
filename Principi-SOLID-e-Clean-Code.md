## Principi SOLID

### 1. Single Responsibility Principle (SRP)
Ogni componente del sistema ha una responsabilità ben definita e non accumula molteplici motivi di cambiamento. I controller, ad esempio, gestiscono la navigazione e l’interazione con la vista, ma non decidono la logica di business; i servizi sono specializzati in funzioni precise come l’avvio di una partita o l’elaborazione della ricompensa di un livello; i repository si occupano esclusivamente della persistenza. Anche i modelli di dominio sono coerenti con questa idea: `DiscipleData` descrive il profilo del personaggio, `GameState` rappresenta lo stato di progressione, `Virtues` formalizza il sistema di punti. Un cambiamento della UI non dovrebbe influenzare il modello; un cambiamento del sistema di salvataggio non dovrebbe obbligare a modificare la logica di gameplay.

### 2. Open/Closed Principle (OCP)
Il sistema è aperto all’estensione e chiuso alla modifica. In pratica, è possibile aggiungere nuovi servizi, nuovi cataloghi o nuovi tipi di risorsa senza dover rifare l’intero sistema. L’uso di interfacce come `GameStarter`, `LevelStarter`, `BookCatalog`, `GameRepository` e `ViewRouter` permette di introdurre implementazioni specifiche senza cambiare il contratto già definito. Ad esempio, il sistema di navigazione tra scene è astratto e implementato da `SceneManager`, ma l’applicazione può facilmente estendere le route o cambiare il comportamento di rendering senza alterare il resto dell’architettura. Lo stesso vale per i modelli di livello e i servizi di calcolo: il comportamento del gioco può essere esteso senza toccare il codice cliente che lo usa.

### 3. Liskov Substitution Principle (LSP)
I sottotipi del sistema sostituiscono correttamente i tipi base senza compromettere la correttezza del programma. Le implementazioni concrete dei servizi e dei repository sono progettate per rispettare esattamente il contratto delle interfacce. Una `GameStarterImpl` non aggiunge precondizioni arbitrarie o vincoli incompatibili rispetto all’interfaccia generale; una `SceneManager` implementa il router senza alterare la semantica dell’astrazione sottostante. In un sistema così costruito, è possibile sostituire un’implementazione con un’altra senza alterare il comportamento atteso. Questo è cruciale soprattutto nel layer di persistenza e nella navigazione, dove la flessibilità del sistema dipende dalla piena compatibilità delle implementazioni.

### 4. Interface Segregation Principle (ISP)
L’architettura evita interfacce gigantesche e poco specializzate: i contratti sono progettati per rappresentare un comportamento specifico e minimale. Non esiste un’interfaccia monolitica che riunisca tutte le possibili responsabilità del gioco; invece, le diverse componenti espongono solo ciò di cui hanno bisogno. `GameState` si occupa del progresso del gioco e dell’inventario; `LevelProvider` fornisce il livello attivo; `GameProvider` fornisce il contesto di sessione attuale; `BookCatalog` espone solo l’accesso ai libri. Questa scelta riduce il carico cognitivo dei client e previene dipendenze inutili. In breve, le classi non sono costrette a implementare metodi che non usano.

### 5. Dependency Inversion Principle (DIP)
Il principio di inversione delle dipendenze è forse il più evidente nell’architettura di Evangelium. Il dominio non dipende dalla UI, ma da astrazioni. I controller si appoggiano a servizi e session manager, non a implementazioni concrete di filesystem o di JavaFX. I servizi fanno riferimento a interfacce di repository e provider, e il Composition Root decide quali implementazioni concretizzare. In questo modo, la logica applicativa è indipendente dalla tecnologia di presentazione e dalla strategia di persistenza. È quindi possibile testare il dominio in isolamento o sostituire una implementazione concreta senza toccare il codice del comportamento applicativo.

## Clean Code

Il progetto Evangelium è costruito con attenzione a quelle pratiche di scrittura del codice che Robert C. Martin ha reso centrali nel suo pensiero su “Clean Code”: leggibilità, coesione, discipline di naming, riduzione della complessità e responsabilità ben definite. L’obiettivo non è soltanto far sì che il software compili, ma che sia comprensibile, manutenibile e resistente all’evoluzione del prodotto.

### Nomi chiari e coerenti

Uno degli aspetti più evidenti è la scelta di nomi espliciti e coerenti per classi, interfacce, metodi e variabili. I nomi non sono mai generici o ambigui, ma descrivono il ruolo della componente in modo immediato. Ad esempio, classi come `GameStarterImpl`, `SceneManager`, `ShopServiceImpl`, `LevelRewardsCalculatorImpl` e `ResourceRegistryImpl` comunicano in modo diretto la responsabilità dell’oggetto, senza necessità di commenti esplicativi prolissi. Lo stesso vale per i metodi: `startNewGame`, `switchScene`, `recordLevelScore`, `loadResources`, `canAfford` descrivono il comportamento in modo leggibile e senza ambiguità.

La consapevolezza del naming è fondamentale in un progetto che combina modelli del dominio, servizio di applicazione, persistenza e interfaccia grafica. Un buon nome riduce il costo cognitivo: il lettore non deve indovinare il significato della classe, ma lo comprende direttamente dal codice.

### Funzioni piccole e testuali

Un altro principio cardine del Clean Code è la dimensione delle funzioni: piccole, specializzate e con un solo scopo chiaro. Lo sviluppo del progetto evita metodi troppo lunghi e densi di responsabilità. Le operazioni sono divise in passi logici, ciascuno facente parte di un’astrazione più ampia. Ad esempio, la logica di setup della partita, il caricamento di un livello, il calcolo delle ricompense o la gestione dello shop sono distribuiti tra servizi dedicati, piuttosto che accumulati in un’unica classe centralizzata.

Questa scelta non è solo estetica: rende il codice più facile da provare, da correggere e da estendere. Quando una funzione svolge un solo compito, è più semplice verificare il suo comportamento singolarmente e introdurre modifiche senza rischi di regressione.

### Coesione e responsabilità unica

Il principio della responsabilità unica è stato seguito in modo rigoroso. Le classi non cercano di occuparsi di tutto contemporaneamente. La persistenza, la navigazione, i controller, i servizi di dominio e i modelli del gioco sono separati in layer distinti e ciascuno presenta un insieme di responsabilità omogeneo.

In questo modo, una modifica al sistema di salvataggio non impatta automaticamente sulla UI; una variazione del gameplay non richiede di toccare la struttura di navigazione; una modifica del modello di dialoghi non richiede la riscrittura del controller. Il codice è quindi robusto all’evoluzione del prodotto e più coerente dal punto di vista architetturale.

### Commenti mirati e documentazione utile

Il progetto evita l’uso eccessivo di commenti. I commenti non sostituiscono la chiarezza del codice, ma lo supportano solo quando necessario per chiarire un punto di design o un vincolo tecnico. La documentazione è dunque più spesso implicita nel nome delle classi e dei metodi, e non dispersa in descrizioni ripetitive. Questa è una scelta coerente con il Clean Code: un buon codice tende a essere autoesplicativo, mentre i commenti sono riservati a casi particolari, come adattamenti di librerie o regole non banali.

### Gestione dei null e validazioni esplicite

Un’altra tecnica adottata è la validazione esplicita degli input. Il codice usa controlli null e condizioni di guardia quasi sempre in modo chiaro e immediato, evitando stati inconsistenti e errori difficili da rintracciare. Questo tipo di programmazione difensiva è essenziale in un sistema con molte dipendenze: ogni componente verifica precondizioni, e la responsabilità di costruzione delle entità avviene in modo controllato.

Questo riduce la probabilità di errori runtime e rende il codice più affidabile, soprattutto in presenza di componenti instanziati tramite dependency injection o caricati dinamicamente da file JSON.

### Leggibilità e struttura

La leggibilità del codice è ottenuta anche da scelte come il rispetto di una struttura costante, una gerarchia chiara dei package e una distribuzione ordinata dei concetti. Il codice è scritto in modo lineare, senza artifici eccessivi, e gli interfacce sono organizzate in modo funzionale. Il lettore è guidato dal contesto e dal nome delle componenti, senza dover decifrare livelli eccessivi di astrazione.

In definitiva, Evangelium riflette gli insegnamenti di Robert C. Martin: un codice pulito è scritto per essere letto, compreso e modificato, non solo per essere eseguito. La cura nella scelta dei nomi, la suddivisione delle responsabilità, la validazione delle precondizioni e la leggibilità complessiva trasformano il progetto in un esempio di software ben progettato, in cui la forma del codice è coerente con la forma del pensiero architetturale.