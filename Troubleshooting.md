## Warning in fase di esecuzione (Gradle e JavaFX)
Avviando il progetto tramite il task standard di Gradle, eseguendo da terminale il comando `./gradlew run`, viene stampato il seguente messaggio di deprecazione:

```Plaintext
Invocation of Task.extensions at execution time has been deprecated.
```
### Analisi della causa
Questo avviso non deriva da un errore nel codice sorgente di Evangelium né da un'errata stesura del file `build.gradle.kts`. Si tratta, invece, di un'incompatibilità nota tra le rigide policy delle versioni più recenti di Gradle (9.6.x) e l'attuale implementazione del plugin ufficiale di JavaFX (org.openjfx.javafxplugin versione 0.1.0).

L'avviso è di natura puramente informativa ed è rivolto ai manutentori del plugin OpenJFX e non compromette in alcun modo la corretta esecuzione di Evangelium.