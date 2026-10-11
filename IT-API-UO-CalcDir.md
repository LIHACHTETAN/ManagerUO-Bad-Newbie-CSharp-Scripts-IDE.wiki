[Українська](API-UO-CalcDir) · [Русский](RU-API-UO-CalcDir) · [English](EN-API-UO-CalcDir) · [Deutsch](DE-API-UO-CalcDir) · [Français](FR-API-UO-CalcDir) · [Italiano](IT-API-UO-CalcDir) · [Español](ES-API-UO-CalcDir) · [繁體中文](ZH-TW-API-UO-CalcDir) · [日本語](JA-API-UO-CalcDir) · [한국어](KO-API-UO-CalcDir)

# UO.CalcDir

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.CalcDir(object? arg0, object? arg1, object? arg2, object? arg3);
```

Calcola la direzione da un punto del mondo a un altro. Il personaggio non si muove.

## Parametri

- `Xfrom` — Coordinata X del punto iniziale.
- `Yfrom` — Coordinata Y del punto iniziale.
- `Xto` — La coordinata di assegnazione X.
- `Yto` — La coordinata di assegnazione Y.

## Valore restituito

int — codice direzione: 0=nord, 1=nordest, 2=est, 3=sudest, 4=sud, 5=sudovest, 6=ovest, 7=nordovest. I punti corrispondenti danno 100. Questo non è un bool: 0 significa nord, non fallimento; 1 significa nord-est, non successo. Non passare 100 al comando passo come direzione.

## Comportamento

- Calcola solo le coordinate: nessun batch, nessuna attesa, nessun caricamento della mappa, nessun controllo degli ostacoli, nessuna Z, nessuna mappa del mondo. La squadra non cerca un percorso percorribile e non garantisce il raggiungimento dell'obiettivo. I punti devono appartenere allo stesso sistema di coordinate; evitare gli ostacoli può allungare il percorso.
- Sono necessari tutti e quattro i parametri. Invia le coordinate mondiali int nell'intervallo documentato 0..65535. object? nella firma indica un adattatore universale, non il ID dell'articolo. Questi comandi non hanno valori predefiniti, coordinate all'interno del baule, quinto Z e sovraccarico con un oggetto.
- Si sottraggono le coordinate originali a quelle di destinazione, quindi si controllano i segni delle differenze. Y decrescente è il nord, X crescente è l'est. Se cambiano entrambe le coordinate, la diagonale viene scelta indipendentemente dall'entità delle differenze. Se entrambe le differenze sono zero - 100.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Calcolo diretto - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Origine (100,100), destinazione (101,100): X aumenta, Y non cambia. Ritorni principali int 2 - est. Il comando di spostamento non viene chiamato.
- int — codice direzione: 0=nord, 1=nordest, 2=est, 3=sudest, 4=sud, 5=sudovest, 6=ovest, 7=nordovest. I punti corrispondenti danno 100. Questo non è un bool: 0 significa nord, non fallimento; 1 significa nord-est, non successo. Non passare 100 al comando passo come direzione.
- Si sottraggono le coordinate originali a quelle di destinazione, quindi si controllano i segni delle differenze. Y decrescente è il nord, X crescente è l'est. Se cambiano entrambe le coordinate, la diagonale viene scelta indipendentemente dall'entità delle differenze. Se entrambe le differenze sono zero - 100.

```csharp
return UO.CalcDir(100,100,101,100);
```

### 2. Controllare correttamente il risultato è una funzione dello script

**Parametri e flusso di esecuzione:**

- Entrambi i punti sono uguali (100,100). direzione=100 significa una corrispondenza, quindi Main restituisce string "già lì". In punti diversi, funzionerà un altro ramo. Viene selezionato 100, non true.
- int — codice direzione: 0=nord, 1=nordest, 2=est, 3=sudest, 4=sud, 5=sudovest, 6=ovest, 7=nordovest. I punti corrispondenti danno 100. Questo non è un bool: 0 significa nord, non fallimento; 1 significa nord-est, non successo. Non passare 100 al comando passo come direzione.
- Si sottraggono le coordinate originali a quelle di destinazione, quindi si controllano i segni delle differenze. Y decrescente è il nord, X crescente è l'est. Se cambiano entrambe le coordinate, la diagonale viene scelta indipendentemente dall'entità delle differenze. Se entrambe le differenze sono zero - 100.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var direction = UO.CalcDir(100, 100, 100, 100);
    if (Truth(direction == 100))
    {
        return "already there";
    }

    return "different point";
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Analisi completa dello script: classe di script

**Parametri e flusso di esecuzione:**

- Passando da (20,20) a (19,21), X diminuisce, Y aumenta: UO.CalcDir restituisce 5. RebuildDirection mostra tutti i rami di questo algoritmo e fornisce anche 5. Ritorni principali "5:5". Tutti e quattro i parametri dell'assistente hanno lo stesso significato di coordinate.
- int — codice direzione: 0=nord, 1=nordest, 2=est, 3=sudest, 4=sud, 5=sudovest, 6=ovest, 7=nordovest. I punti corrispondenti danno 100. Questo non è un bool: 0 significa nord, non fallimento; 1 significa nord-est, non successo. Non passare 100 al comando passo come direzione.
- Si sottraggono le coordinate originali a quelle di destinazione, quindi si controllano i segni delle differenze. Y decrescente è il nord, X crescente è l'est. Se cambiano entrambe le coordinate, la diagonale viene scelta indipendentemente dall'entità delle differenze. Se entrambe le differenze sono zero - 100.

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
        var actual = UO.CalcDir(20, 20, 19, 21);
        var rebuilt = RebuildDirection(20, 20, 19, 21);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildDirection(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Xto - Xfrom;
        var dy = Yto - Yfrom;
        if (Truth(dx == 0) && Truth(dy == 0))
        {
            return 100;
        }

        if (Truth(dx == 0))
        {
            if (Truth(dy < 0))
            {
                return 0;
            }

            return 4;
        }

        if (Truth(dy == 0))
        {
            if (Truth(dx > 0))
            {
                return 2;
            }

            return 6;
        }

        if (Truth(dx > 0))
        {
            if (Truth(dy < 0))
            {
                return 1;
            }

            return 3;
        }

        if (Truth(dy > 0))
        {
            return 5;
        }

        return 7;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
