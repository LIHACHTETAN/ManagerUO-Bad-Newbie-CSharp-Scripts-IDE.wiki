[Українська](API-UO-GetResist) · [Русский](RU-API-UO-GetResist) · [English](EN-API-UO-GetResist) · [Deutsch](DE-API-UO-GetResist) · [Français](FR-API-UO-GetResist) · [Italiano](IT-API-UO-GetResist) · [Español](ES-API-UO-GetResist) · [繁體中文](ZH-TW-API-UO-GetResist) · [日本語](JA-API-UO-GetResist) · [한국어](KO-API-UO-GetResist)

# UO.GetResist

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.GetResist(object? arg0);
```

Legge una delle resistenze del tuo personaggio utilizzando un selettore numerico o di stringa.

## Parametri

- `resistance` — è richiesta la resistenza. Numeri: 0=fisico, 1=fuoco, 2=freddo, 3=veleno, 4=energia. Linee: fisico/fisico/armatura, fuoco, freddo, veleno, energia. Le maiuscole e gli spazi finali vengono ignorati. Non c'è serial, type, hue, vista o secondo argomento.

## Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

## Comportamento

- GetResistance distingue innanzitutto il tipo di valore: le stringhe "1" e "0" sono nomi sconosciuti, danno 0 e non sono selettori numerici. Una non stringa double scarta la frazione a zero: 1.9 -> fuoco, -0.9 -> fisico. true=1 seleziona il fuoco, false=0 seleziona il fisico; Anche l'array/null viene convertito in 0. Utilizzare un numero intero esplicito o un nome valido. I nomi AddObject non sono ammessi.
- GetResistance seleziona esattamente un campo bridge. Numeri/nomi sconosciuti danno int 0 senza leggere il campo. Il comando non rimuove atomicamente cinque valori e non modifica la resistenza.
- PhysicalResistance - campo armatura/stato del server: il server classico può trasmettere il valore dell'armatura e le regole con resistenze possono trasmettere resistenza fisica. API non converte dall'uno all'altro e non calcola la percentuale di riduzione del danno. Armor e gli alias fisici leggono lo stesso campo.
- I campi elementari sono estesi CharacterStatus (0x11), type >= 4. Il comando stesso non controlla l'epoca del server. Lo stato compatto/vecchio senza questi campi lascia la cache precedente; Il nuovo Giocatore è inizialmente 0. La Resistenza al Veleno non è una bandiera Poisoned; Inoltre non è un'abilità di resistenza agli incantesimi.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Invoca letture sul flusso di gioco con la possibilità di annullare l'attesa tramite script. Non interroga lo stato, non apre il target, non invia un pacchetto, non cambia le caratteristiche e non aggiunge ritardo.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Seleziona per nome con maiuscole e minuscole diverse - script diretto

**Parametri e flusso di esecuzione:**

- Resistance=" FiRe " seleziona il fuoco dopo aver rimosso gli spazi finali e non fa distinzione tra maiuscole e minuscole. il valore rimane un numero con segno; la vista non appare.

```csharp
var value = UO.GetResist(" FiRe ");
UO.Print("Fire resistance: " + Convert.ToString(value));
```

### 2. Confronta selettori numerici e di stringa - funzione script

**Parametri e flusso di esecuzione:**

- 2 seleziona freddo; "veleno" - veleno. Questi sono selettori, non serial. Il confronto di due istantanee restituisce bool; La Resistenza al Veleno non dice se un personaggio è avvelenato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cold = UO.GetResist(2);
    var poison = UO.GetResist("poison");
    if (Truth(cold < poison))
    {
        UO.Print("Cold resistance is lower");
    }
    else
    {
        UO.Print("Cold resistance is equal or higher");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione completa di test della resistenza minima - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=50 è un esempio di requisito, non di limite del cliente. ResistanceAtLeast rifiuta il Giocatore mancante, legge un valore e restituisce bool: true o false se valore >= minimo. La resistenza stessa non è bool. La funzione è completamente dichiarata di seguito.
- il selettore viene passato dalla funzione a GetResist senza modifiche; l'esempio usa "fuoco". La funzione verifica la presenza del Giocatore, ma non convalida il selettore arbitrario e non conferma la freschezza dello stato. Utilizza il selettore dall'elenco sopra.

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
        if (Truth(Truth(ResistanceAtLeast("fire", 50)) == true))
        {
            UO.Print("Local fire resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic selector, dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResist(selector);
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
