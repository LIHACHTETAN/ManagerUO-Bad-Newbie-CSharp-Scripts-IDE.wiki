[Українська](API-UO-AutoBuy) · [Русский](RU-API-UO-AutoBuy) · [English](EN-API-UO-AutoBuy) · [Deutsch](DE-API-UO-AutoBuy) · [Français](FR-API-UO-AutoBuy) · [Italiano](IT-API-UO-AutoBuy) · [Español](ES-API-UO-AutoBuy) · [繁體中文](ZH-TW-API-UO-AutoBuy) · [日本語](JA-API-UO-AutoBuy) · [한국어](KO-API-UO-AutoBuy)

# UO.AutoBuy

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.AutoBuy(object? arg0, object? arg1, object? arg2);
```

Crea, aggiorna o elimina una regola di acquisto automatico nell'elenco predefinito principale dell'attuale profilo Bad Newbie. Il comando configura l'elaborazione futura dell'offerta del venditore NPC; non dice compra/vendi, non apre un negozio e non conferma la transazione. Procedura completa: [elenchi dei negozi](IT-Shop-Lists).

## Parametri

- `ItemType` - Prodotto grafico 0..65535: ad esempio 0x0F7A - Black Pearl, 0x0F51 - pugnale. Questo non è il serial del venditore/oggetto e non il body del personaggio. Un numero negativo o un numero maggiore di 65535 viene rifiutato. Qui 0xFFFF è uno specifico graphic, non una maschera di tutti i beni.
- `ItemColor` — Tonalità prodotto: numero negativo o 0xFFFF — qualsiasi; 0 - solo articoli non verniciati. Per un hue preciso utilizzare 0..65534. Non utilizzare colori al di fuori di questo intervallo: un valore positivo viene convertito in ushort. Necessario.
- `Quantity` — Il numero di UNITÀ di merce per offerta di negozio ricevuta, non il numero di pile e non il saldo desiderato nello zaino. Il positivo è limitato a 65535. 0/negative rimuove la regola di corrispondenza type+color da Default; non è “l’intera quantità”. Necessario.

## Valore restituito

void - nessun valore. Chiamata su una linea separata, senza risultato var = e senza se. La fine della chiamata significa la fine della configurazione, non una transazione riuscita. Se non è presente alcun profilo o non è valido graphic la regola non viene creata; Non esiste un risultato numerico dell'errore. Controlla la transazione effettiva in base al contenuto dello zaino, dell'oro e della risposta del server.

## Comportamento

- Tutti gli argomenti 3 sono obbligatori. Questa è un'impostazione di regole, non una funzione di attesa.
- La chiave della regola è graphic e la maschera hue in Default. La chiamata ripetuta sostituisce la quantità e gli altri campi di questa regola; non aggiunge un altro limite al precedente. Senza prezzo/nome, le precedenti restrizioni su questi campi vengono rimosse.
- Regola nuova/aggiornata Abilitata=true. Il cambio generale di acquisto/vendita viene impostato in base alla presenza di regole e il profilo viene salvato. La stessa lista Default disabilitata non viene abilitata automaticamente: sia la modalità generale che la lista devono essere abilitate nelle impostazioni. Gli altri elenchi nominati non vengono modificati.
- La lavorazione inizia quando arriva una lista di merci. Il limite viene speso in totale tra le righe corrispondenti a una regola. Per ciascuna posizione viene utilizzata la prima regola corrispondente abilitata. La riapertura del negozio dà una nuova offerta e un nuovo limite mentre la regola è attiva.
- Funziona al massimo con Bad Newbie; in Classic questa automazione è disabilitata. Non sostituire nei parametri il nome NPC o il nome della lista salvata. [AutoBuyEx](IT-API-UO-AutoBuyEx) aggiunge filtri prezzo/nome al momento dell'acquisto; [ClearShopList](IT-API-UO-ClearShopList) resetta completamente entrambe le automazioni.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Preparare l'acquisto di una unità di reagente - script diretto

**Parametri e flusso di esecuzione:**

- 0x0F7A - Reagente graphic, non ID NPC. Quantità - 1; colore: qualsiasi. Non è specificato alcun tetto massimo di prezzo in questo modulo. Lo script in sé non dice nulla e non apre il negozio. La regola continua ad applicarsi per le frasi successive finché non la modifichi/disattivi.

```csharp
UO.AutoBuy(0x0F7A, -1, 1);
```

### 2. Imposta una fornitura di reagenti per un'offerta del negozio - funzione script

**Parametri e flusso di esecuzione:**

- 20 - al massimo una risposta del negozio, e non “portare la quantità a 20”. AutoBuy non ha argomenti di prezzo e nome. Se sono necessari, utilizzare AutoBuyEx; il suo esempio completo è disponibile al link sottostante. La mancanza di beni, denaro e regole del server determinano il risultato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoBuy(0x0F7A, 0, 20);
    return null;
}
```

### 3. Rimuovi le regole selezionate senza reimpostare altri elenchi - classe script

**Parametri e flusso di esecuzione:**

- L'assistente accetta graphic. Vengono cancellate solo le regole predefinite con AnyHue; le singole regole hue=0 vengono mantenute. Ciò non annulla un accordo già inviato al server. Per rimuovere un colore esatto passare lo stesso hue con cui è stata creata la regola.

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
        DisableReagentRule(0x0F7A);
        DisableReagentRule(0x0F84);
        return null;
    }

    void DisableReagentRule(dynamic itemType)
    {
        UO.AutoBuy(itemType, -1, 0);
    }
}
```
