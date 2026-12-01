## ⚙️ Configurazione e avvio

### Compilazione ed esecuzione
Posizionati nella cartella `src` (dove si trova il `Makefile`) ed esegui da terminale:

- **`make all`** — compila il progetto.
- **`make run`** — avvia l'esecuzione.

---

### Parametri configurabili (Header)
I principali parametri del sistema sono definiti nei rispettivi file header:

* **Generatore di test (`TestGenerator/src`)**
  * Percorso del file CSV
  * Numero di sensori
  * `sampleTime` da analizzare
* **SUD — Media e covarianza (`SUD/AverageAndCovariance/src`)**
  * Dimensione della finestra temporale
* **SUD — Presenza anomalia sulla media (`SUD/AverageAnomalyPresence`)**
  * Soglia di anomalia
* **SUD — Presenza anomalia sulla covarianza (`SUD/CovarianceAnomalyPresence`)**
  * Soglia di anomalia
* **Monitor non funzionale — Tempo anomalia media (`Monitors/NonFunctional/AverageAnomalyTime`)**
  * Tempo massimo di calcolo dell'anomalia
* **Monitor non funzionale — Tempo anomalia covarianza (`Monitors/NonFunctional/CovarianceAnomalyTime`)**
  * Tempo massimo di calcolo dell'anomalia
* **Monitor funzionale — Dati nulli (`Monitors/Functional/NullDataAnomal`)**
  * Numero massimo di valori `NULL` consecutivi
