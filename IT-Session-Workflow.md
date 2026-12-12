[Українська](Session-Workflow) · [Русский](RU-Session-Workflow) · [English](EN-Session-Workflow) · [Deutsch](DE-Session-Workflow) · [Français](FR-Session-Workflow) · [Italiano](IT-Session-Workflow) · [Español](ES-Session-Workflow) · [繁體中文](ZH-TW-Session-Workflow) · [日本語](JA-Session-Workflow) · [한국어](KO-Session-Workflow)

# Lavorare con una sessione di Manager

V70.0.2 Rev 10

In Manager puoi avviare lo script selezionato prima di connetterti. Le azioni nel mondo richiedono una connessione. `UO.Connect()` avvia una connessione asincrona con le impostazioni salvate del profilo. Controlla `UO.Connected()` prima di agire.

La finestra di gioco usa un processo separato. Se viene chiusa o smette di rispondere, la connessione e gli script restano nella sessione. La nuova finestra riceve lo stato attuale del mondo e dei contenitori. Potrebbe essere necessario riaprire le finestre del server.

Se cade la connessione, `UO.SetPauseScriptOnDisconnectStatus(1)` sospende l’esecuzione in un punto controllato e permette di riprenderla dopo la riconnessione. Terminare la sessione in Manager arresta anche i suoi script.

Il catalogo dei profili, le impostazioni e gli elenchi di script sono normalmente in `Game Manager`, accanto al programma. Le impostazioni grafiche e i profili gestiti usano `Data/Client` e `Data/Profiles`. Salva separatamente una copia dei tuoi script.

<!-- MANAGER-WORKFLOW-REV10 -->

## Istanze di ManagerUO e durata delle sessioni

Ogni istanza aperta di ManagerUO ha un proprio SessionHost per i profili che avvia. Le istanze con la stessa cartella dati condividono il catalogo dei profili e le impostazioni salvate. Le connessioni, i mondi di gioco e gli script in esecuzione appartengono all’istanza che li ha avviati. Chiudendo la finestra di gioco la sessione rimane attiva. Arrestando il profilo si chiudono la sessione e i suoi script.

## Connessione del gruppo e riconnessione

Il comando per connettere l’intero gruppo include anche i profili nascosti dal filtro. ManagerUO salta i profili già attivi, connette gli altri e mostra il riepilogo del gruppo. Un errore su un profilo lascia proseguire le altre richieste.

Attivare la riconnessione automatica per ogni profilo interessato. Il ritardo va da 1 a 3600 secondi. Il server può imporre un’attesa maggiore. Le interruzioni e gli errori temporanei consentono un nuovo tentativo. Correggere gli errori di account o di protocollo prima di connettersi di nuovo. Il comando di disconnessione annulla un tentativo in attesa.

La connessione e la pausa dello script si controllano separatamente. `UO.SetPauseScriptOnDisconnectStatus(1)` mette in pausa l’esecuzione corrente a un punto di controllo fino al ripristino della connessione. Se la pausa è disattivata, il lavoro offline può proseguire. Verificare `UO.Connected()` prima delle azioni nel mondo di gioco.

[Impostazioni e profili](IT-Settings-and-Profiles) · [Risoluzione dei problemi dell’IDE](IT-Troubleshooting)

[Errors](IT-Errors) · [API](IT-Runtime-API-Manual)
