[Українська](AutoLoad-and-Macros) · [Русский](RU-AutoLoad-and-Macros) · [English](EN-AutoLoad-and-Macros) · [Deutsch](DE-AutoLoad-and-Macros) · [Français](FR-AutoLoad-and-Macros) · [Italiano](IT-AutoLoad-and-Macros) · [Español](ES-AutoLoad-and-Macros) · [繁體中文](ZH-TW-AutoLoad-and-Macros) · [日本語](JA-AutoLoad-and-Macros) · [한국어](KO-AutoLoad-and-Macros)

# AutoLoad e direttore

Gli script di lavoro hanno l'estensione `.csx`.

```text
Full_Client/
  Autoload/
    Autoload.csx
    Scripts/
      Hello.csx
      Position.csx
```

Nel client completo autonomo, il AutoLoad selezionato viene salvato nel profilo del personaggio. Nel gestore, l'elenco degli Script è memorizzato in un profilo specifico. L'aggiunta di un file all'editor non lo scrive di per sé nel set di esecuzione successivo.

Lo script viene eseguito nella sessione a cui appartiene il profilo. Chiudendo la visualizzazione del gioco o IDE non dovresti confondere lo stato dei diversi personaggi.

<a name="autoload-launch-rules"></a>
## Regole di avvio di AutoLoad

L’esecuzione normale e AutoLoad possono riutilizzare uno script compilato e verificato se il codice e le dipendenze sono invariati. Salva il file dopo le modifiche per usare il nuovo codice al prossimo avvio da disco.

Le tre caselle nel profilo di Manager e nelle opzioni di C# Scripts IDE del client Full controllano gli avvii di AutoLoad per il personaggio selezionato. Gli avvii ordinari dal pannello degli script o dal pulsante Run dell’editor usano le proprie impostazioni di esecuzione.

- **Una sola procedura AutoLoad alla volta.** Durante la preparazione, l’esecuzione, la pausa o l’arresto di una procedura AutoLoad del personaggio, i nuovi avvii di AutoLoad vengono ignorati.
- **Una sola procedura AutoLoad denominata per file.** Durante la preparazione, l’esecuzione, la pausa o l’arresto di una procedura con nome, un altro avvio AutoLoad con nome dallo stesso file viene ignorato. Se la prima casella è deselezionata, le procedure di file diversi possono essere eseguite insieme.
- **Ignora i nuovi avvii della stessa procedura.** La casella è selezionata per impostazione predefinita. Durante la preparazione vengono ignorate le richieste ripetute per lo stesso file e la stessa procedura. Un secondo avvio contemporaneo di una procedura in esecuzione, in pausa o in arresto viene ignorato in entrambi gli stati della casella.

Con le prime due caselle deselezionate, procedure con nome diverse nello stesso file possono essere eseguite insieme. Una richiesta ignorata viene scartata subito. Premi di nuovo il tasto o il pulsante quando la procedura o il file è libero. Per arrestare una procedura, usa Stop o [`UO.Terminate`](IT-UO-Commands-24#entry-api-uo-terminate).

## Esempio AutoLoad

```csharp
UO.Print("AutoLoad started");
await WaitAsync(100);
```

Lo script termina dopo l'ultima istruzione. Per salvare l'esecuzione in background, scrivere un ciclo con condizioni di attesa e terminazione. Arrestare un profilo e Stop ne annullano l'esecuzione.

## Salvataggio e ricaricamento

Il salvataggio non riavvia uno script attivo. Il successivo avvio del file da Manager e i comandi dell’AutoLoad selezionato leggono il codice salvato su disco. Run nell’editor usa il testo attuale del documento.

Reload arresta solo le esecuzioni precedenti dell’AutoLoad selezionato e attende la pulizia. La finestra di gioco e Manager restano reattivi. Un altro clic segnala che l’operazione è in corso. Gli altri file e profili continuano.

Se il codice precedente non termina entro 15 secondi, un errore sostituisce Loading. Passa Cancellation alle attese asincrone, lascia terminare la pulizia e riprova Reload. La nuova esecuzione non si sovrappone alla precedente. Gli errori di compilazione includono la diagnostica; dopo la correzione salva e riprova Reload.

```csharp
await Task.Delay(100, Cancellation);
```
