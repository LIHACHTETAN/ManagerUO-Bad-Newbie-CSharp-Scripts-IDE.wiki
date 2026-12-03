[Українська](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/Runtime-Helpers-EnhancedMap) · [English](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/EN-Runtime-Helpers-EnhancedMap) · [Deutsch](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/DE-Runtime-Helpers-EnhancedMap) · [Français](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/FR-Runtime-Helpers-EnhancedMap) · [Italiano](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/IT-Runtime-Helpers-EnhancedMap) · [Español](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/ES-Runtime-Helpers-EnhancedMap) · [繁體中文](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/ZH-TW-Runtime-Helpers-EnhancedMap) · [日本語](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/JA-Runtime-Helpers-EnhancedMap) · [한국어](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/KO-Runtime-Helpers-EnhancedMap) · [Русский](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/RU-Runtime-Helpers-EnhancedMap)

# Routine interne di Manager ed EnhancedMap

Queste routine vengono eseguite in Manager, Full Client e nel servizio mappa locale. Negli script .csx usate i comandi UO pubblici. Durante il debug controllate azione, argomenti e risultato a ogni livello della catena di chiamate.

Nel manuale offline, `Runtime-Call-Flow.md` descrive la catena di chiamate e `Settings-Enhanced-Map.md` descrive le impostazioni della mappa.

[Come leggere la catena di chiamate](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/IT-Runtime-Call-Flow)

<a id="map-profile-save"></a>

## `MapRelayProfileStore.SaveAsync`

**Scopo.** Salva i profili EnhancedMap, la selezione del personaggio e la password modificata con un’unica scrittura delle impostazioni.

**Argomenti.** `owner` identifica il profilo del personaggio, `expectedRevision` è la revisione aperta, `profiles` è l’elenco, `selected` il profilo scelto, `editedPassword` la nuova password o `null` e `token` controlla l’annullamento.

**Risultato.** `Task<MapRelayProfilesSnapshot>` restituisce revisione, selezione e profili senza la password. Dati non validi, una revisione superata o un annullamento prima della scrittura lasciano accessibili il profilo e la password precedenti.

**Chiamate interne.** `Validate` ed `EnhancedMapRelayProtocol.Login` controllano i dati. `LockAsync` e `Read` verificano la revisione. L’archivio credenziali prepara la nuova password, `CommitAsync` sostituisce il file e `DeleteUnneededCredential` rimuove la password precedente dopo la scrittura.

<a id="map-request"></a>

## `ManagerForm.HandleMapRelayAsync`

**Scopo.** Riceve un’azione dal pannello EnhancedMap e la inoltra alla sessione del personaggio o al servizio locale.

**Argomenti.** `payload` contiene l’azione e i relativi campi, `requestedBy` identifica la finestra Manager e `focusTimestamp` indica quando la finestra ha ricevuto il focus.

**Risultato.** Una richiesta di stato restituisce la revisione dei profili e lo stato della mappa. Se `knownProfilesRevision` coincide, l’elenco dei profili può essere `null` e il pannello riusa quello corrente.

**Chiamate interne.** `RelayProfiles.LoadForDisplay` legge i profili per la visualizzazione. `SaveAsync` salva le modifiche. `SendRelayAsync` o `OfflineRelay(owner).Handle` inoltra l’azione, mentre `AssembleRelayAsync` riunisce le pagine della risposta.

<a id="map-state"></a>

## `MapRelaySession.Observe`

**Scopo.** Fissa lo stato della mappa per consentire la lettura delle pagine in sequenza.

**Argomenti.** `request` contiene un `ObservationId` facoltativo e posizioni indipendenti per partecipanti, indicatori, messaggi e avvisi. La prima pagina parte da 0 per ogni posizione.

**Risultato.** `SessionMapRelayReply` restituisce la pagina, l’identificativo dell’osservazione e le quantità totali. Le richieste successive usano lo stesso identificativo per leggere la stessa istantanea.

**Chiamate interne.** `sharedProxy.Snapshot` o `BrokerSnapshot` fornisce lo stato iniziale. `Skip` e `Take` estraggono le quattro sezioni della pagina dalle rispettive posizioni.

<a id="map-broker"></a>

## `SharedMapRelayBroker.RunAsync`

**Scopo.** Mantiene la connessione EnhancedMap condivisa dalle istanze locali di Manager e Full Client.

**Argomenti.** `pipeName` è il nome del canale locale, `stopping` annulla il servizio, `idleTimeout` regola l’attesa senza client e `vaultFactory` fornisce l’archivio delle credenziali.

**Risultato.** Il `Task` termina all’arresto del servizio. La prima risposta su un nuovo canale contiene lo stato completo. Con `AcceptUnchangedState`, una richiesta successiva priva di comando può ricevere `State = null` se lo stato precedente del canale è uguale.

**Chiamate interne.** `ReadAsync<Request>` legge la richiesta, `MapRelaySession.Handle` inoltra un comando, `BrokerSnapshot` acquisisce lo stato e `WriteAsync<Response>` invia la risposta.

<a id="map-frame"></a>

## `MapRelayReplyBudget.Fit`

**Scopo.** Fa rientrare una pagina EnhancedMap nel limite IPC e mantiene le posizioni da cui riprendere la lettura.

**Argomenti.** `reply` contiene lo stato EnhancedMap e, per la lettura a pagine, `MapRelayPage`.

**Risultato.** Restituisce un `SessionReply` con un contenuto codificato entro 512 KiB. Riduce le sezioni quando serve. Se anche la pagina minima supera il limite, genera `InvalidDataException` e le posizioni restano ferme.

**Chiamate interne.** `SessionProtocol.PrepareMapReply` serializza la risposta e controlla la dimensione. `MeasureFrameSize` aiuta a scegliere la sezione da ridurre. `WriteFrameAsync` può riusare i byte preparati per la risposta diretta o per l’involucro di trasporto.
