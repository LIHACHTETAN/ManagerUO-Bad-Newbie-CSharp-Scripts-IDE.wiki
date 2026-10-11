[Українська](CSharp-Classes) · [Русский](RU-CSharp-Classes) · [English](EN-CSharp-Classes) · [Deutsch](DE-CSharp-Classes) · [Français](FR-CSharp-Classes) · [Italiano](IT-CSharp-Classes) · [Español](ES-CSharp-Classes) · [繁體中文](ZH-TW-CSharp-Classes) · [日本語](JA-CSharp-Classes) · [한국어](KO-CSharp-Classes)

# Classi, oggetti e costruttori

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

Una classe descrive lo stato e il comportamento di un oggetto. `new` crea un'istanza, il costruttore imposta lo stato iniziale, i campi memorizzano i dati, le proprietà controllano l'accesso, i metodi eseguono azioni. `this` denota l'istanza corrente.




<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var player = new Player();
System.Console.WriteLine(player.Name);
class Player { public string Name = "Archer"; }
```

Risultato:

```text
Archer
```

<!-- SIMPLE-CSharp-END -->

```csharp
sealed class Report
{
    public string Name { get; }
    public int Count { get; private set; }
    public Report(string name) => Name = name;
    public void Add() => Count++;
    public override string ToString() => $"{Name}: {Count}";
}

var report = new Report("Attempts");
report.Add();
report.Add();
UO.Print(report.ToString());
```

In un normale progetto `.cs`, è conveniente separare i tipi in file. `.csx` può dichiarare i propri tipi, ma il codice all'interno della classe non ottiene automaticamente l'oggetto `UO`: passalo esplicitamente API o il delegato desiderato.

```csharp
sealed class MessageWriter
{
    private readonly Action<string> write;
    public MessageWriter(Action<string> write) => this.write = write;
    public void Send(string text) => write(text);
}

var writer = new MessageWriter(text => UO.Print(text));
writer.Send("A class uses the current session API");
```

Documentazione ufficiale: [Classi, oggetti e costruttori - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/classes).

