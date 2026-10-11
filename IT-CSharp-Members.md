[Українська](CSharp-Members) · [Русский](RU-CSharp-Members) · [English](EN-CSharp-Members) · [Deutsch](DE-CSharp-Members) · [Français](FR-CSharp-Members) · [Italiano](IT-CSharp-Members) · [Español](ES-CSharp-Members) · [繁體中文](ZH-TW-CSharp-Members) · [日本語](JA-CSharp-Members) · [한국어](KO-CSharp-Members)

# Campi, proprietà, indicizzatori e modificatori

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

`public`, `private`, `protected`, `internal`, `protected internal` e `private protected` specificano la disponibilità. `static` si riferisce a un tipo, `readonly` limita l'immissione del campo, `const` specifica una costante. La struttura utilizza `get`, `set` o `init`; l'indicizzatore fornisce l'accesso tramite `[]`.

```csharp
sealed class Config
{
    private int delay = 100;
    public string Name { get; init; } = "default";
    public int Delay
    {
        get => delay;
        set => delay = Math.Clamp(value, 0, 5000);
    }
}

var config = new Config { Name = "Gather", Delay = 150 };
await WaitAsync(config.Delay);
UO.Print(config.Name);
```

```csharp
sealed class Counters
{
    private readonly Dictionary<string, int> values = new();
    public int this[string name]
    {
        get => values.TryGetValue(name, out int value) ? value : 0;
        set => values[name] = value;
    }
}

var counters = new Counters();
counters["items"] = 3;
UO.Print(counters["items"].ToString());
```

`required` richiede che un membro venga popolato quando viene creato un oggetto. Gli inizializzatori di oggetti e raccolte non sostituiscono il controllo dei valori di gioco validi. I tipi parziali `partial` combinano più dichiarazioni durante la compilazione di un singolo progetto.

Documentazione ufficiale: [Campi, proprietà, indicizzatori e modificatori - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/properties).
