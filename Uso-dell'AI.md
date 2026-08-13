# Uso dell'Intelligenza Artificiale

L'intervento dell'intelligenza artificiale si è concentrato su aree specifiche dello sviluppo, fungendo da supporto tecnico per l'implementazione.

### 1. Valutazione Architetturale e Design Pattern

Uno degli impieghi più proficui è stato il confronto sulle scelte architetturali. In fase di progettazione, l'AI è stata utilizzata per analizzare i trade-off tra diverse soluzioni. Ad esempio, la scelta di implementare un Composition Root personalizzato e un factory per i Controller JavaFX è scaturita da un dialogo tecnico sui pro e i contro dei framework di Dependency Injection (come Spring) rispetto a soluzioni più essenziali. L'AI ha aiutato a delineare chiaramente i vantaggi di un disaccoppiamento totale (MVC puro) evidenziando le best practice per isolare la logica di dominio dall'interfaccia grafica.

### 2. Revisione del Codice e rispetto dei Principi SOLID

L'intelligenza artificiale ha operato come revisore del codice. Sottoponendo specifiche classi o interfacce all'analisi dell'AI, è stato possibile individuare potenziali violazioni dei principi SOLID (in particolare il Single Responsibility Principle e il Dependency Inversion Principle). L'AI ha suggerito refactoring mirati, aiutando a estrarre logiche complesse in servizi dedicati e migliorando la coesione del codice. Inoltre, ha fornito un prezioso supporto per standardizzare la nomenclatura di metodi e variabili, allineando il progetto alle convenzioni del Clean Code e supportando la stesura della documentazione Javadoc.

### 3. Generazione dei Contenuti e Strutturazione Dati (JSON)

Evangelium possiede una forte componente narrativa basata su complessi alberi di dialogo teologici. L'AI ha fornito un contributo fondamentale in questo ambito:

- **Stesura creativa:** ha supportato l'adattamento di concetti teologici, citazioni bibliche e scritti dei Santi nel formato di "botta e risposta" tipico degli RPG testuali.    
- **Formattazione dati:** ha agevolato la trascrizione di questi complessi alberi di conversazione all'interno dei file JSON, garantendo la corretta nidificazione degli oggetti (livelli, incontri, opzioni di dialogo e conseguenze) e riducendo drasticamente gli errori di sintassi durante la fase di data-entry.

### 4. Risoluzione di Errori e Stile dell'Interfaccia (JavaFX/CSS)

In fase di debugging, l'AI è stata interrogata per analizzare stack trace complessi o comportamenti anomali di Gradle e JavaFX (come discusso nella sezione Troubleshooting). Sul fronte visivo, l'AI ha fornito consulenza sulla stesura dei fogli di stile CSS associati ai layout FXML, suggerendo proprietà e selettori ottimali per gestire in modo reattivo componenti come ScrollPane, liste e layout dinamici.

5. Redazione della Documentazione
L'intelligenza artificiale è stata impiegata come strumento di supporto anche per la stesura della documentazione di progetto, inclusi il file README e le pagine di questa Wiki. L'AI ha generato le bozze testuali iniziali a partire dalle direttive fornite e dall'analisi del codice sorgente. Tuttavia, ogni testo prodotto è stato accuratamente revisionato, corretto e riadattato personalmente ove necessario, per garantire la massima fedeltà alle scelte progettuali reali.

## Il Confine tra Automazione e Autorialità

Nonostante il vasto perimetro di utilizzo, il rapporto con l'intelligenza artificiale è stato strettamente governato da un principio di subordinazione alla ragione e alla logica umana. L'AI ha ricoperto esclusivamente un ruolo consultivo, operando entro i seguenti confini:

- **Ideazione e Architettura Originale:** L'ideazione del gioco, la meccanica di conversione della teologia in metriche RPG (Fede, Speranza, Carità come statistiche), la definizione dei requisiti e la progettazione dei pacchetti sono frutto esclusivo del lavoro personale.
- **Analisi Critica delle Proposte:** Nessuna riga di codice o configurazione suggerita dall'AI è stata integrata acriticamente. Ogni blocco di codice è stato esaminato, compreso e spesso riadattato o riscritto per aderire perfettamente all'ecosistema di Evangelium.
- **Responsabilità Ingegneristica:** Nei casi in cui l'AI ha presentato molteplici vie per risolvere un problema, la decisione finale ha sempre richiesto un atto di discernimento personale.
