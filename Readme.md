# 📊 Anomaly Detection — Real-Time Data Stream Analysis

Sistema di rilevamento di anomalie per l'analisi di flussi di dati provenienti da sensori in tempo reale, sviluppato per individuare deviazioni significative rispetto ai comportamenti attesi.

**Autori:** Elisa Locchi, Anastasiia Baranovska, Diego Spaziani

---

## 🏗️ Architettura del sistema

Il sistema è articolato in tre componenti principali comunicanti tramite **Redis** e **PostgreSQL**:

- **Test Generator:** legge i flussi di dati da file CSV (`timestamp, sensorID, value`), esegue la pulizia dei dati e li pubblica su **Redis**.
- **System Under Design (SUD):** suddivide i dati in finestre temporali di dimensione $W$, calcola media e covarianza dei sensori, rileva eventuali anomalie e salva i risultati su **PostgreSQL**.
- **Monitors:** verificano in tempo reale il rispetto dei requisiti funzionali (correttezza del rilevamento su media, covarianza e dati mancanti) e non funzionali (tempi massimi di calcolo e risposta).

---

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

---

## 📄 Documentazione

Per l'analisi completa dei requisiti (User & System Requirements), i diagrammi UML, l'architettura, lo schema del database e i risultati sperimentali, consulta la relazione del progetto:

👉 **[Relazione di progetto — Anomaly Detection (PDF)](https://drive.google.com/file/d/1SRdfDvWb2awZOi_CsMRn0WuHA-Ps5RAA/view?usp=sharing)**
