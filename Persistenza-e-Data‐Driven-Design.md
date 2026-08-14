# Persistenza e Data-Driven Design

La persistenza di Evangelium è stata concepita come una componente separata dal nucleo di dominio, in linea con il principio di Inversione delle Dipendenze e con la volontà di mantenere il codice di gioco indipendente dalle tecnologie di I/O. L’applicazione utilizza un repository astratto per la memorizzazione dei salvataggi e un set di registri per la lettura delle risorse di contenuto. In questo modo, la logica del gioco interagisce esclusivamente con un’astrazione che espone un comportamento ben definito, ignorando i dettagli del file system.

## Persistenza dei salvataggi

I dati di partita vengono salvati in formato JSON nella directory utente `~/.evangelium/saves`. Questa scelta rende il sistema portabile e accessibile senza richiedere database esterni o dipendenze complesse. La classe `JsonGameRepository` implementa il contratto di `GameRepository` e si occupa della creazione della directory (nel caso non esista), della scrittura dei file, della lettura e della rimozione dei salvataggi.

Ogni partita è serializzata come un file con estensione `.json`, il cui nome coincide con il nome del salvataggio scelto dal giocatore. All'interno del file vengono salvati, in forma strutturata, tutti gli elementi essenziali del progresso: profilo del discepolo, inventario dei libri, punteggi per livello e numero totale di tentativi.

Salvare lo stato in JSON presenta un vantaggio pratico importante: i dati sono human-readable e facilmente ispezionabili. In caso di errore o file corrotto, è possibile rilevare in modo preciso l'anomalia. Il repository implementa rigorosi controlli di validazione e solleva eccezioni specifiche per file mancanti, salvataggi corrotti e directory non accessibili. La persistenza diventa così una componente robusta, osservabile e isolata.

## Struttura dei file JSON del progetto

Il progetto fa ampio uso di file JSON come rappresentazione canonica dei contenuti. Questa scelta conferisce al sistema una forte connotazione dichiarativa: il software non "hardcoda" il mondo di gioco, ma legge dati strutturati e li interpreta a runtime.

La struttura è organizzata per tipi di risorsa. I file principali definiscono rispettivamente:

- i libri disponibili nel negozio (`books.json`);
- i metadati dei livelli (`levels_metadata.json`);
- i contenuti narrativi degli scenari (`id-livello.json`);
- le risorse testuali usate nei dialoghi (`scriptures.json`).

### `books.json`

Struttura di un oggetto libro:

```JSON
{
    "id": "ID_LIBRO",
    "displayName": "Nome del libro",
    "price": {
      "faith": 100,
      "hope": 50,
      "love": 75
    }
  }
```

### `levels_metadata.json`

Struttura dei metadati di un livello:

```JSON
 {
    "id": "id_livello",
    "category": "CATEGORIA_LIVELLO",
    "title": "Titolo del livello",
    "description": "Descrizione del livello.",
    "maxRewards": {
      "faith": 100,
      "hope": 60,
      "love": 80
    },
    "requiredBookIds": ["ID_LIBRO_NECESSARIO"],
    "scenarioPath": "/data/scenarios/CATEGORIA_LIVELLO/id_livello.json"
  }
```

### File degli scenari

Gli scenari sono il cuore del gameplay e sono così modellati:

```JSON
{
  "npc": {
    "name": "Nome_npc",
    "imagePath": "/images/characters/blue-character.png",
    "problemType": "PROBLEMA_DA_RISOLVERE",
    "maxProblemValue": 1.0
  },
  "phases": [
    {
      "npcDialogue": "Primo dialogo.",
      "responses": [
        {
          "displayReference": "Lamentazioni 3:25-26",
          "scriptureId": "lamentazioni-3-25-26",
          "answerValue": "PERFECT",
          "requiredJob": "NONE"
        },
        {
          "displayReference": "Proverbi 1:28-29",
          "scriptureId": "proverbi-1-28-29",
          "answerValue": "BAD",
          "requiredJob": "NONE"
        },
        {
          "displayReference": "Santa Caterina da Siena",
          "scriptureId": "dom-p1",
          "answerValue": "GOOD",
          "requiredJob": "DOMINICAN"
        },
        {
          "displayReference": "San Francesco d'Assisi",
          "scriptureId": "fra-p1",
          "answerValue": "GOOD",
          "requiredJob": "FRANCISCAN"
        },
        {
          "displayReference": "San Giovanni della Croce",
          "scriptureId": "car-p1",
          "answerValue": "GOOD",
          "requiredJob": "CARMELITE"
        }
      ]
    },
    {
      "npcDialogue": "Secondo dialogo.",
      "responses": [
        {
          "displayReference": "Proverbi 3:5-6",
          "scriptureId": "proverbi-3-5-6",
          "answerValue": "GOOD",
          "requiredJob": "NONE"
        },
        {
          "displayReference": "Geremia 17:5-6",
          "scriptureId": "geremia-17-5-6",
          "answerValue": "BAD",
          "requiredJob": "NONE"
        },
        {
          "displayReference": "San Tommaso d'Aquino",
          "scriptureId": "dom-p2",
          "answerValue": "PERFECT",
          "requiredJob": "DOMINICAN"
        },
        {
          "displayReference": "San Francesco d'Assisi",
          "scriptureId": "fra-p2",
          "answerValue": "PERFECT",
          "requiredJob": "FRANCISCAN"
        },
        {
          "displayReference": "Santa Teresa d'Avila",
          "scriptureId": "car-p2",
          "answerValue": "PERFECT",
          "requiredJob": "CARMELITE"
        }
      ]
    },
    {
      "npcDialogue": "Terzo dialogo.",
      "responses": [
        {
          "displayReference": "Ecclesiaste 3:11",
          "scriptureId": "ecclesiaste-3-11",
          "answerValue": "PERFECT",
          "requiredJob": "NONE"
        },
        {
          "displayReference": "Salmi 14:1",
          "scriptureId": "salmi-14-1",
          "answerValue": "BAD",
          "requiredJob": "NONE"
        },
        {
          "displayReference": "San Tommaso d'Aquino",
          "scriptureId": "dom-p3",
          "answerValue": "GOOD",
          "requiredJob": "DOMINICAN"
        },
        {
          "displayReference": "San Francesco d'Assisi",
          "scriptureId": "fra-p3",
          "answerValue": "GOOD",
          "requiredJob": "FRANCISCAN"
        },
        {
          "displayReference": "San Giovanni della Croce",
          "scriptureId": "car-p3",
          "answerValue": "GOOD",
          "requiredJob": "CARMELITE"
        }
      ]
    }
  ]
}
```

Come è possibile vedere, ad ogni fase corrisponde una risposta PERFECT, una GOOD e una BAD. Inoltre, è presente un set di opzioni vincolate all'ordine religioso scelto (`requiredJob`); il discepolo visualizzerà solo la risposta pertinente alla propria Classe.

### `scriptures.json`

Un oggetto della Scrittura è così strutturato:

```JSON
 {
    "id": "id_versetto",
    "text": "Testo integrale."
  }
```

## Data-Driven Design

L'adozione di un modello Data-Driven è il pilastro della flessibilità di Evangelium. Non sono solo i salvataggi a essere esterni al codice: anche i libri, i metadati dei livelli, i requisiti di sblocco e gli scenari di conversazione risiedono in file JSON.

Questo approccio presenta un duplice vantaggio. In primo luogo, consente di modellare il contenuto in modo modulare. Il gioco non richiede una nuova build per aggiungere un livello o un testo: è sufficiente aggiornare il dataset e il sistema lo interpreta automaticamente. In secondo luogo, il codice applicativo opera su astrazioni (interfacce e registri) e non sul formato concreto dei dati, facilitando le procedure di testing e bilanciamento.
  
## Registri e risorse

Il progetto utilizza una struttura generica di registri per leggere e memorizzare le risorse. `ResourceRegistryImpl` carica le liste di oggetti JSON dal classpath, le deserializza e le mappa in memoria utilizzando chiavi univoche (ID).

Il vantaggio è che la logica di accesso è uniforme per tutte le entità: i libri, i livelli, le scritture e gli scenari sono gestiti tramite lo stesso contratto. Il sistema può richiedere istantaneamente una risorsa specifica invocandone l'identificatore, rendendo il recupero dei dati un processo fluido e trasparente.

## Gson come motore di serializzazione

La serializzazione e deserializzazione dei dati è affidata a Gson. Trattandosi di un sistema in cui il JSON funge da rappresentazione canonica, l'uso di questa libreria risulta il compromesso ideale tra prestazioni e semplicità. All'avvio, `InfrastructureFactory` configura un’istanza di `Gson` ottimizzata per il dominio, includendo speciali `TypeAdapter` necessari per la corretta deserializzazione di interfacce complesse (come `Inventory`).
