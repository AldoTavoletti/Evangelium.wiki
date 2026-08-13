## Warning in fase di esecuzione (Gradle e JavaFX)
Avviando il progetto tramite il task standard di Gradle, eseguendo da terminale il comando `./gradlew run`, viene stampato il seguente messaggio di deprecazione:

```Plaintext
Invocation of Task.extensions at execution time has been deprecated.
```
### Analisi della causa
Questo avviso non deriva da un errore nel codice sorgente di Evangelium né da un'errata stesura del file `build.gradle.kts`. Si tratta, invece, di un'incompatibilità nota tra le rigide policy delle versioni più recenti di Gradle (9.6.x) e l'attuale implementazione del plugin ufficiale di JavaFX (org.openjfx.javafxplugin versione 0.1.0).


Il sistema di build Gradle divide il suo ciclo di vita in due fasi distinte:

**Configuration Phase**: il momento in cui viene analizzato lo script di build e costruito il grafo dei task.

**Execution Phase**: il momento in cui i task vengono effettivamente eseguiti.

Al fine di ottimizzare i tempi di compilazione attraverso strumenti come la Configuration Cache, le versioni recenti di Gradle impongono che le estensioni e lo stato globale del progetto vengano letti esclusivamente durante la fase di configurazione. L'attuale plugin di JavaFX, tuttavia, intercetta il task run e tenta di leggere l'estensione javafx (per definire i moduli necessari, come javafx.controls e javafx.fxml) a tempo di esecuzione. Questa violazione architetturale interna al plugin viene intercettata da Gradle, che genera l'avviso di deprecazione.

L'avviso è di natura puramente informativa ed è rivolto ai manutentori del plugin OpenJFX e non compromette in alcun modo la corretta esecuzione di Evangelium.