# Progetto Analytics - Dashboard Sala Taglio

## Descrizione del Progetto

**Analytics** è una dashboard per il monitoraggio e l'analisi delle metriche di produzione di una sala taglio presso un'azienda manifatturiera tessile.

La dashboard fornisce una visualizzazione chiara e sintetica delle performance produttive, permettendo di analizzare l'andamento della produzione e dell'efficienza operativa.

## Contesto Operativo

### Reparto Monitorato

- **Tipo di reparto**: Sala taglio tessuti
- **Configurazione**: 1 macchina di taglio tessuti
- **Settore**: Produzione manifatturiera tessile

### Dati Raccolti

Il sistema raccoglie e analizza i seguenti dati giornalieri:

1. **Data**: giorno del mese e giorno della settimana
2. **Metri tagliati**: volume di produzione espresso in metri lineari (m)
3. **Efficienza taglio**: performance della macchina espressa in percentuale (%)

## Struttura dei Dati

I dati sono organizzati in formato tabellare con la seguente struttura:

```
data | metri tagliati (m) | efficienza taglio (%)
```

### Esempio

```
1 wed | 2460 | 32
2 thu | 2569 | 36
3 fri | 2015 | 36
```

## File di Dati

- **File**: `dati.txt`
- **Formato**: Tabella con separatore pipe (|)
- **Periodo**: Dati mensili
- **Frequenza**: Giornaliera (con possibili giorni non lavorativi)

## Obiettivi della Dashboard

La dashboard Analytics ha lo scopo di:

1. Visualizzare le metriche di produzione giornaliere
2. Analizzare l'andamento dell'efficienza nel tempo
3. Identificare trend e pattern produttivi
4. Supportare le decisioni operative e di pianificazione

## Metriche Chiave

### Metri Tagliati

- Misura il volume di produzione giornaliero
- Unità di misura: metri lineari (m)
- Indicatore della capacità produttiva

### Efficienza Taglio

- Misura la performance della macchina
- Unità di misura: percentuale (%)
- Indicatore dell'utilizzo ottimale delle risorse e del tempo macchina
