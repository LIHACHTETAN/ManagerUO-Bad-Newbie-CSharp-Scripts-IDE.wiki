[Українська](API-UO-GetStaticArt) · [Русский](RU-API-UO-GetStaticArt) · [English](EN-API-UO-GetStaticArt) · [Deutsch](DE-API-UO-GetStaticArt) · [Français](FR-API-UO-GetStaticArt) · [Italiano](IT-API-UO-GetStaticArt) · [Español](ES-API-UO-GetStaticArt) · [繁體中文](ZH-TW-API-UO-GetStaticArt) · [日本語](JA-API-UO-GetStaticArt) · [한국어](KO-API-UO-GetStaticArt)

# UO.GetStaticArt

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetStaticArt(object? arg0, object? arg1);
```

Ottiene una singola immagine grafica dai file grafici di Ultima Online installati e la restituisce in memoria nel formato BMP. Utile per controllare le risorse di gioco, le dimensioni delle icone, leggere il colore dei pixel e confrontare le versioni colorate di un oggetto. Il comando in sé non apre una finestra, salva un file o cerca elementi nel mondo.

## Parametri

- `ObjType` — Grafico obbligatorio/type dalla sezione grafica statica: numero intero 0..65535, una stringa con quel numero o un nome memorizzato AddType. Ad esempio, 0x0EED è un'arte per una pila d'oro. Questo non è il serial dell'oggetto, le coordinate della mappa/riquadro o il numero dell'animazione del corpo. Per ottenere la grafica di un oggetto caricato, passa UO.GetType(item), dove oggetto è il suo serial. Quando il numero type è fuori intervallo, il risultato è un array vuoto; un nome di stringa sconosciuto provoca un errore di conversione.
- `Hue` — Mandatory integer color value: 0 — original colors of the art; a positive value is hue from the client files. Numeric strings are acceptable, including the result UO.GetColor(item). The value is limited to the range 0..65535: negative becomes 0, too large becomes 65535. Qui -1 NON significa alcun colore. La grafica della bandiera PartialHue utilizza una colorazione parziale; per gli altri: completo. The result of a particular hue depends on the loaded color table.

## Valore restituito

L'array è un array unidimensionale int, ogni elemento 0..255 rappresenta un byte del file BMP completo, a partire dall'intestazione. Indicizzazione con 0. Non è bool, non ID, non un percorso, non un oggetto bitmap e non una matrice di colori RGB. Un array vuoto significa che il numero type non è valido, manca la grafica o i file di gioco richiesti non sono caricati. Prima di leggere il titolo, controlla ArrayLength; l'array vuoto non è uguale al numero 0.

## Comportamento

- Sono richiesti esattamente due argomenti. La lettura viene eseguita dalle risorse locali del client, senza richiesta al server. Non è richiesta l'esistenza di un oggetto nel mondo. Per mobile, un numero da GetType significa body; qui lo stesso numero indirizza una sezione di risorse diversa e non fornisce un'immagine dell'animazione del personaggio.
- Formato risultato: 24-bit BMP non compresso. Byte [0]=66 e [1]=77 - BM; [2..5] - dimensione dell'intero file; [10..13] - l'inizio dei pixel, ora 54; [14..17] - dimensione dell'intestazione DIB, ora 40; [18..21] - larghezza; [22..25] - altezza positiva; [26..27] - 1 aereo; [28..29] - 24 bit. I numeri multibyte sono scritti in little-endian.
- Ogni pixel occupa tre byte nell'ordine B, G, R. Le linee vanno dal basso verso l'alto e sono riempite con zero byte fino a un multiplo di 4. Lunghezza stringa = Int((larghezza * 3 + 3) / 4) * 4. Per le coordinate x,y dall'angolo in alto a sinistra, offset = 54 + (altezza - 1 - y) * passo + x * 3. Controllare i limiti e le dimensioni dell'array prima di accedere.
- La trasparenza della grafica originale non è preservata: BMP non contiene alfa qui. Lo sfondo trasparente diventa nero ed è impossibile distinguerlo dal pixel nero originale. Lo screenshot, il ridimensionamento della finestra di gioco, la luce, il raggio di visibilità e le coordinate degli oggetti non sono coinvolti.
- Per ogni chiamata viene generato un array di immagini. Se hai bisogno di grafica più volte, salva il risultato in una variabile ed elaboralo di nuovo. Non chiamare il caricamento/colorazione per ogni pixel all'interno del ciclo. Gli stessi parametri e i file invariati danno lo stesso risultato; non è necessario che diversi hue modifichino ogni pixel, specialmente con PartialHue.
- Un vero file .bmp necessita di un output binario dei byte esatti senza codifica del testo. Un file normale.WriteLine o JsonSave non crea BMP. Gli esempi seguenti elaborano l'array in memoria e non promettono la presenza di un File inesistente.WriteBytes.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Controlla la dimensione dell'icona prima di elaborarla tu stesso: script diretto

**Parametri e flusso di esecuzione:**

- ObjType=0x0EED seleziona la risorsa, Tonalità=0 lascia i colori originali. L'array viene controllato prima di leggere gli offset 18 e 22. 64 è il limite dell'esempio, non un limite di comando.
- ArtSizeField è una funzione definita dall'utente C#, non un comando UO. Aggiunge quattro byte con i pesi 1, 256, 65536, 16777216. Lo script ti aiuta a scegliere la dimensione della tua cella; Non crea automaticamente un gump.

```csharp
var bmp = UO.GetStaticArt(0x0EED, 0);
if (Truth(ArrayLength(bmp) < 54))
{
    UO.Print("Gold art is unavailable");
    return null;
}
var width = ArtSizeField(bmp, 18);
var height = ArtSizeField(bmp, 22);
if (Truth(width > 64) || Truth(height > 64))
{
    UO.Print("Use a larger cell for this icon");
    return null;
}
UO.Print("Icon fits: " + Convert.ToString(width) + " x " + Convert.ToString(height));

dynamic ArtSizeField(dynamic bytes, dynamic offset)
{
    return bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Calcola RGB di un pixel tenendo conto delle linee invertite BMP - funzione script

**Parametri e flusso di esecuzione:**

- GetStaticArt restituisce BMP; ArtPixelRGB è una funzione di esempio separata per questo formato. x=0,y=0 indica il pixel in alto a sinistra dell'immagine, non le coordinate mondiali. L'altezza sostitutiva-1-y è necessaria a causa dell'ordine delle linee dal basso verso l'alto.
- La funzione restituisce RGB int 0..16777215 e utilizza -1 solo come indicatore dell'assenza di un pixel. Il nero 0 è un colore valido, non false e non è un errore. Pertanto, il test per if rgb < 0 è separato da if rgb = 0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bmp = UO.GetStaticArt(0x0EED, 0);
    var rgb = ArtPixelRGB(bmp, 0, 0);
    if (Truth(rgb < 0))
    {
        UO.Print("No pixel at this position");
        return null;
    }

    if (Truth(rgb == 0))
    {
        UO.Print("Black pixel: may also be the original transparent background");
    }

    return null;
}

dynamic ArtPixelRGB(dynamic bmp, dynamic x, dynamic y)
{
    if (Truth(ArrayLength(bmp) < 54))
    {
        return -1;
    }

    var width = bmp[18] + bmp[19] * 256 + bmp[20] * 65536 + bmp[21] * 16777216;
    var height = bmp[22] + bmp[23] * 256 + bmp[24] * 65536 + bmp[25] * 16777216;
    if (Truth(x < 0) || Truth(y < 0) || Truth(x >= width) || Truth(y >= height))
    {
        return -1;
    }

    var stride = Math.Floor((width * 3 + 3) / 4) * 4;
    var offset = 54 + (height - 1 - y) * stride + x * 3;
    if (Truth(offset + 2 >= ArrayLength(bmp)))
    {
        return -1;
    }

    return bmp[offset + 2] * 65536 + bmp[offset + 1] * 256 + bmp[offset];
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Confronta le versioni originali e colorate della stessa lezione di grafica e sceneggiatura

**Parametri e flusso di esecuzione:**

- 0x1F03 — Vesti grafiche; 0 e 0x0044 sono hue originali e selezionati. La stessa grafica dà le stesse dimensioni. Se il risultato è vuoto, il confronto non inizia.
- modificato conta diversi byte di canali di colore, non oggetti o numero di pixel. Un pixel può cambiare fino a tre byte. PartialHue, la tabella dei colori e i colori originali possono lasciare inalterata parte o tutta l'immagine; questa non è la prova di un errore di squadra.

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
        var original = UO.GetStaticArt(0x1F03, 0);
        var colored = UO.GetStaticArt(0x1F03, 0x0044);
        var size = ArrayLength(original);
        if (Truth(size < 54) || Truth(size != ArrayLength(colored)))
        {
            UO.Print("Cannot compare these art resources");
            return null;
        }

        var changed = 0;
        for (int offset = (int)(54); offset <= size - 1; offset += (int)(1))
        {
            if (Truth(original[offset] != colored[offset]))
            {
                changed = changed + 1;
            }
        }

        if (Truth(changed == 0))
        {
            UO.Print("This hue did not change the exported bytes");
        }
        else
        {
            UO.Print("Changed color bytes: " + Convert.ToString(changed));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
