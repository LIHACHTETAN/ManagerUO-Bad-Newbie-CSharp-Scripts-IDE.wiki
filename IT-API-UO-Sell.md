[Українська](API-UO-Sell) · [Русский](RU-API-UO-Sell) · [English](EN-API-UO-Sell) · [Deutsch](DE-API-UO-Sell) · [Français](FR-API-UO-Sell) · [Italiano](IT-API-UO-Sell) · [Español](ES-API-UO-Sell) · [繁體中文](ZH-TW-API-UO-Sell) · [日本語](JA-API-UO-Sell) · [한국어](KO-API-UO-Sell)

# UO.Sell

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.Sell(object? arg0);
void UO.Sell(object? arg0, object? arg1);
void UO.Sell(object? arg0, object? arg1, object? arg2);
```

Crea, aggiorna o elimina una regola di vendita automatica nell'elenco predefinito principale dell'attuale profilo Bad Newbie. Il comando configura l'elaborazione futura dell'offerta del venditore NPC; non dice compra/vendi, non apre un negozio e non conferma la transazione. Procedura completa: [elenchi dei negozi](IT-Shop-Lists).

## Parametri

- `type` - Prodotto grafico 0..65535: ad esempio 0x0F7A - Black Pearl, 0x0F51 - pugnale. Questo non è il serial del venditore/oggetto e non il body del personaggio. Un numero negativo o un numero maggiore di 65535 viene rifiutato. Qui 0xFFFF è uno specifico graphic, non una maschera di tutti i beni.
- `color` — Tonalità prodotto: numero negativo o 0xFFFF — qualsiasi; 0 - solo articoli non verniciati. Per un hue preciso utilizzare 0..65534. Non utilizzare colori al di fuori di questo intervallo: un valore positivo viene convertito in ushort. L'impostazione predefinita è 1.
- `quantity` — Il numero di UNITÀ di merce per offerta di negozio ricevuta, non il numero di pile e non il saldo desiderato nello zaino. Il positivo è limitato a 65535. 0/negative rimuove la regola di corrispondenza type+color da Default; non è “l’intera quantità”. L'impostazione predefinita è 1.

## Valore restituito

void - nessun valore. Chiamata su una linea separata, senza risultato var = e senza se. La fine della chiamata significa la fine della configurazione, non una transazione riuscita. Se non è presente alcun profilo o non è valido graphic la regola non viene creata; Non esiste un risultato numerico dell'errore. Controlla la transazione effettiva in base al contenuto dello zaino, dell'oro e della risposta del server.

## Comportamento

- Sell accetta argomenti da 1 a 3; manca a destra colore=-1, quantità=1.
- La chiave della regola è graphic e la maschera hue in Default. La chiamata ripetuta sostituisce la quantità e gli altri campi di questa regola; non aggiunge un altro limite al precedente. Senza prezzo/nome, le precedenti restrizioni su questi campi vengono rimosse.
- Regola nuova/aggiornata Abilitata=true. Il cambio generale di acquisto/vendita viene impostato in base alla presenza di regole e il profilo viene salvato. La stessa lista Default disabilitata non viene abilitata automaticamente: sia la modalità generale che la lista devono essere abilitate nelle impostazioni. Gli altri elenchi nominati non vengono modificati.
- La lavorazione inizia quando arriva una lista di merci. Il limite viene speso in totale tra le righe corrispondenti a una regola. Per ciascuna posizione viene utilizzata la prima regola corrispondente abilitata. La riapertura del negozio dà una nuova offerta e un nuovo limite mentre la regola è attiva.
- Funziona al massimo con Bad Newbie; in Classic questa automazione è disabilitata. Non sostituire nei parametri il nome NPC o il nome della lista salvata. [AutoBuyEx](IT-API-UO-AutoBuyEx) aggiunge filtri prezzo/nome al momento dell'acquisto; [ClearShopList](IT-API-UO-ClearShopList) resetta completamente entrambe le automazioni.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Consenti la vendita di un pugnale - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- 0x0F51 - graphic pugnale, qualsiasi hue, 1 - uno per frase. Il team non seleziona un serial specifico e non verifica l'utilità/valore dell'oggetto. Seleziona l'esatto type/colore del tuo articolo.

```csharp
UO.Sell(0x0F51);
```

### 2. Vendere solo una veste di un certo colore è una funzione del copione

**Parametri e flusso di esecuzione:**

- 0x1F03 è un esempio di una veste standard graphic, 0x0044 è un esempio di hue. Sostituiscili entrambi con il tuo prodotto. 5 — unità, non prezzo; i parametri prezzo minimo e nome Sell/AutoSell non sono accettati. Il server deve includere l'articolo nell'offerta di vendita.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Sell(0x1F03, 0x0044, 5);
    return null;
}
```

### 3. Disabilita due tipi di vendite prima di andare a NPC - classe di script

**Parametri e flusso di esecuzione:**

- Il nome della procedura è arbitrario; itemType e hue sono i suoi parametri. Vengono mantenute altre regole, acquisti ed elenchi con nomi personalizzati. Se anche un'altra lista abilitata vende questi articoli, disabilita la regola corrispondente in essa tramite le impostazioni.

## Elenchi Shop / Elenchi di acquisto e vendita

[Shop liste / Liste di acquisto e vendita](IT-Shop-Lists)

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        RemoveSaleRule(0x0F51, -1);
        RemoveSaleRule(0x1F03, 0x0044);
        return null;
    }

    void RemoveSaleRule(dynamic itemType, dynamic hue)
    {
        UO.Sell(itemType, hue, 0);
    }
}
```
