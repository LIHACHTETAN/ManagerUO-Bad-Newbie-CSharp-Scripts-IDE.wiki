[Українська](API-UO-GetShopList) · [Русский](RU-API-UO-GetShopList) · [English](EN-API-UO-GetShopList) · [Deutsch](DE-API-UO-GetShopList) · [Français](FR-API-UO-GetShopList) · [Italiano](IT-API-UO-GetShopList) · [Español](ES-API-UO-GetShopList) · [繁體中文](ZH-TW-API-UO-GetShopList) · [日本語](JA-API-UO-GetShopList) · [한국어](KO-API-UO-GetShopList)

# UO.GetShopList

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetShopList();
```

Legge i prodotti dell'ultima offerta attiva del venditore NPC. Ti consente di controllare il tipo, la quantità e il prezzo prima di acquistare o vendere.

## Parametri

Non ci sono parametri.

## Valore restituito

Array of string — array di stringhe, indici da 0. Ogni riga: serial|graphic|hue|importo|prezzo|nome. Seriale - ID posizione specifica, graphic - tipo, hue - colore; i primi tre campi sono scritti in formato 0x. Importo: unità disponibili meno la bozza nella finestra, prezzo: prezzo di una unità, nome: nome. Questo non è un elenco serial e nemmeno un elenco bool. Se non è presente alcuna offerta, l'array è vuoto. Il nome può contenere |: i primi cinque delimitatori definiscono i campi, il resto è il nome.

## Comportamento

- Innanzitutto, come normale azione di gioco, apri un acquisto o una vendita dal NPC desiderato e attendi che il server offra. Queste squadre stesse non cercano un venditore, non aprono scambi, non stabiliscono un prezzo per un venditore personale e non trasferiscono oggetti tra i forzieri. Non viene passato come parametro il ID del venditore: in caso di più offerte viene utilizzata l'ultima.
- Nel manager l'offerta viene memorizzata nella sessione di gioco. Chiudendo il client grafico si salva la proposta e la bozza, aprendolo si ripristina la finestra. Chiudendo il negozio stesso, rispondendo, chiudendo il server o disconnettendo la connessione si rimuove l'offerta. Autobuy/autosell Bad Newbie può elaborarlo prima dello script.
- La lettura non invia richieste al server. Questa è un'istantanea della fornitura già ricevuta, non una garanzia dello stock attuale di NPC. Il campo quantità riflette le unità, non il numero di righe/pile. ArrayLength(righe) conta le posizioni. I prezzi qui sono GetShopList; SendShopReply non accetta il prezzo.
- L'elenco esplicito sostituisce la bozza e non viene aggiunto ad essa. Ripetendo uno serial si somma la quantità; il totale è limitato dalla quantità totale dell'articolo nell'offerta. Sconosciuto serial, quantità errata o non positiva rifiuta l'intera risposta prima di inviarla, salvando l'offerta. Se non è presente alcuna frase, SendShopReply segnala un errore. La riga "0" non è un comando di annullamento; utilizzo "".

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Analizza la prima posizione: script diretto

**Parametri e flusso di esecuzione:**

- GetWord utilizza l'indice di 0: 0 - serial, 1 - graphic, 2 - hue, 3 - quantità, 4 - prezzo. Prima di righe[0] viene controllata la lunghezza dell'array.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var serial = ReadField(rows[0], 0, "|");
var itemType = ReadField(rows[0], 1, "|");
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
var price = Convert.ToDouble(ReadField(rows[0], 4, "|"));
UO.Print(serial + " / " + itemType + " / " + Convert.ToString(amount) + " / " + Convert.ToString(price));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

### 2. Acquista fino a dieci bende ad un prezzo limitato - funzione script

**Parametri e flusso di esecuzione:**

- Solo per l'offerta ACQUISTA pre-apertura. 0x0E21 — bende, 5 — prezzo unitario massimo, 10 — quantità richiesta. Viene assunta la prima posizione idonea; esatto serial viene letto dalla frase. Il codice non avvia l'acquisto stesso.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= 5) && Truth(amount > 0))
            {
                if (Truth(amount > 10))
                {
                    amount = 10;
                }

                UO.SendShopReply(ReadField(row, 0, "|") + ":" + Convert.ToString(amount));
                return null;
            }
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

### 3. Calcola lo stock disponibile del tipo selezionato - classe di scenario

**Parametri e flusso di esecuzione:**

- La funzione ausiliaria è riportata per intero: somma il campo importo di tutte le posizioni del tipo specificato. Se la clausola è vuota, restituisce 0; questo è il numero di unità disponibili, non il numero di animali o oggetti sul personaggio.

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
        var available = CountOfferedType("0x0E21");
        if (Truth(available < 10))
        {
            UO.Print("Bandage stock below 10: " + Convert.ToString(available));
        }

        return null;
    }

    dynamic CountOfferedType(dynamic itemType)
    {
        var total = 0;
        var rows = UO.GetShopList();
        for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
        {
            if (Truth(ReadField(rows[i], 1, "|") == itemType))
            {
                total = total + Convert.ToInt32(ReadField(rows[i], 3, "|"));
            }
        }

        return total;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReadField(object? row, int index, string separator)
    {
        string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
        return index >= 0 && index < fields.Length ? fields[index] : "";
    }
}
```
