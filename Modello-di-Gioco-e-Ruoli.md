Ecco una versione rielaborata, asciutta e diretta. Ho rimosso le divagazioni sul game design (il "perché" funziona) e le giustificazioni filosofiche, concentrando il testo esclusivamente sulle meccaniche: come si gioca, come funziona la progressione e come interagiscono le variabili di gioco.

# Modello di Gioco e Ruoli

Evangelium è un RPG narrativo basato su alberi di dialogo. Il giocatore interpreta un discepolo incaricato di curare le crisi spirituali degli NPC attraverso scelte conversazionali. La progressione si basa interamente sulla corretta selezione delle risposte e sulla gestione delle risorse accumulate.

## Creazione del Personaggio e Ordini Religiosi

All’avvio della partita, il giocatore definisce il proprio discepolo scegliendo nome, aspetto e ordine religioso (Domenicano, Francescano o Carmelitano).

La scelta dell'ordine funge da vera e propria "Classe" RPG: determina l'insieme di risposte a disposizione del giocatore durante il gameplay. In ogni fase di dialogo, il sistema filtra le opzioni in base al ruolo (`requiredJob`), mostrando le risposte generiche affiancate da opzioni esclusive legate alla tradizione spirituale scelta. Di conseguenza, l'approccio alla risoluzione dei livelli cambia in modo tangibile a seconda dell'ordine di appartenenza.

## Dinamiche di Livello (Il "Combattimento")

I livelli sono strutturati come incontri sequenziali divisi in fasi di dialogo. Lo scontro avviene sul piano della conversazione.

Ogni NPC possiede un "valore di problema" massimo. Il giocatore deve ridurre questo valore a zero selezionando le risposte più adatte al contesto.

Le opzioni di dialogo sono classificate in tre gradi di efficacia nascosti al giocatore:

* **PERFECT:** applica la massima riduzione del problema.
* **GOOD:** applica una riduzione parziale.
* **BAD:** non ha alcun effetto curativo.

## Condizioni di Vittoria e Sconfitta

Il superamento del livello dipende esclusivamente dal punteggio cumulativo delle risposte fornite.

* **Vittoria:** si ottiene se, al termine dell'albero di dialogo, il "valore di problema" dell'NPC è stato ridotto a zero (o portato sotto la soglia di tolleranza).
* **Sconfitta:** si verifica se le risposte fornite non sono state sufficienti a risolvere la crisi dell'NPC entro la fine della conversazione.

Il sistema calcola le ricompense di fine livello in base alle prestazioni: se non è stata selezionata nessuna risposta BAD, garantisce il premio massimo, mentre l'inserimento di risposte BAD riduce il premio finale. Se invece c'è stata una vera e propria sconfitta, allora il discepolo non riceverà nessuna ricompensa.

## Economia di Gioco e Progressione (Lo Shop)

Superando i livelli, il discepolo viene ricompensato con punti distribuiti su tre statistiche, che fungono da valuta di gioco: **Fede, Speranza e Carità**.

Il giocatore può spendere queste risorse all'interno dello Shop per acquistare specifici Libri. I testi acquistati non sono elementi estetici, ma fungono da prerequisiti meccanici: i livelli più avanzati del gioco richiedono il possesso di determinati libri per essere sbloccati, sicché utilizzano versetti appartenenti ad essi.

Il ciclo di gameplay base si chiude quindi in questo modo:

1. Completamento dei livelli accessibili tramite scelte di dialogo corrette.
2. Accumulo di punti Fede, Speranza e Carità.
3. Acquisto di Libri nello Shop tramite i punti accumulati.
4. Sblocco di nuovi livelli e progressione nella campagna.

Al completamento di tutti i livelli, il giocatore ottiene l'accesso a una schermata di riepilogo contenente le statistiche globali della partita. L'esperienza di gioco rimane comunque aperta: è possibile rigiocare liberamente gli scenari già affrontati per esplorare opzioni di dialogo alternative o per ottenere una valutazione perfetta nei livelli superati solo parzialmente.