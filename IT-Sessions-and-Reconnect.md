[Українська](Sessions-and-Reconnect) · [Русский](RU-Sessions-and-Reconnect) · [English](EN-Sessions-and-Reconnect) · [Deutsch](DE-Sessions-and-Reconnect) · [Français](FR-Sessions-and-Reconnect) · [Italiano](IT-Sessions-and-Reconnect) · [Español](ES-Sessions-and-Reconnect) · [繁體中文](ZH-TW-Sessions-and-Reconnect) · [日本語](JA-Sessions-and-Reconnect) · [한국어](KO-Sessions-and-Reconnect)

# Sessioni di gioco e riconnessione

Novità di V65.0.3.

## Play offline

Seleziona un profilo con C# abilitato e carica il file nella relativa lista di script. Premi **Play** nella riga del file. Il codice iniziale può essere eseguito offline. Per le operazioni che richiedono il mondo attivo, connetti il profilo oppure chiama `UO.Connect()` nello script. La connessione è asincrona. Controlla `UO.Connected()` prima delle azioni in gioco.

## Finestra di gioco

**Apri client di gioco** mostra il mondo attuale del personaggio connesso in un processo grafico separato. La chiusura o il blocco della finestra lascia connessione e script nella sessione. Alla riapertura viene usato lo stato corrente, senza conservare una cronologia di riproduzione. Alcune finestre di dialogo del server possono richiedere una nuova apertura.

## Perdita della connessione

Se è attiva la riconnessione automatica, si applica il ritardo del profilo. L’esecuzione esistente viene mantenuta. Uno script con `UO.SetPauseScriptOnDisconnectStatus(1)` attende il ripristino della connessione e poi riprende. La disconnessione manuale dal server lascia la sessione offline e ferma i tentativi automatici. **Termina sessione** arresta sessione e script.

## Scegliere o creare un personaggio

Durante l’accesso manuale seleziona il personaggio in Manager. Se il server consente la creazione, **Crea personaggio** mostra le opzioni disponibili. Manager attende la conferma del server.

## Numeri degli errori

Cerca il numero visualizzato nella guida agli errori. L’ID diagnostico identifica l’evento specifico nel rapporto locale.

## Dove sono salvati i dati

Il catalogo dei profili, le impostazioni e gli elenchi di script sono normalmente in `Game Manager`, accanto al programma. Le impostazioni grafiche e i profili gestiti usano `Data/Client` e `Data/Profiles`. Salva separatamente una copia dei tuoi script.

[Numeri degli errori e risoluzione dei problemi](IT-Errors)
