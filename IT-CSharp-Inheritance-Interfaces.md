[Українська](CSharp-Inheritance-Interfaces) · [Русский](RU-CSharp-Inheritance-Interfaces) · [English](EN-CSharp-Inheritance-Interfaces) · [Deutsch](DE-CSharp-Inheritance-Interfaces) · [Français](FR-CSharp-Inheritance-Interfaces) · [Italiano](IT-CSharp-Inheritance-Interfaces) · [Español](ES-CSharp-Inheritance-Interfaces) · [繁體中文](ZH-TW-CSharp-Inheritance-Interfaces) · [日本語](JA-CSharp-Inheritance-Interfaces) · [한국어](KO-CSharp-Inheritance-Interfaces)

# Ereditarietà, interfacce e polimorfismo

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

Una classe ha una classe base e può implementare più interfacce. `virtual` consente l'override, `override` lo implementa, `abstract` richiede l'implementazione da parte dell'erede, `sealed` limita l'ereditarietà. `base` si riferisce all'implementazione sottostante; `new` nasconde il membro e non sostituisce `override`.




<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
ILabel item = new Item();
System.Console.WriteLine(item.Label);
interface ILabel { string Label { get; } }
class Item : ILabel { public string Label => "Ore"; }
```

Risultato:

```text
Ore
```

<!-- SIMPLE-CSharp-END -->

```csharp
interface IDescription
{
    string Describe();
}

abstract class Job : IDescription
{
    public abstract string Describe();
}

sealed class GatherJob : Job
{
    public override string Describe() => "Gathering job";
}

IDescription job = new GatherJob();
UO.Print(job.Describe());
```

```csharp
class NamedJob
{
    public string Name { get; }
    public NamedJob(string name) => Name = name;
    public virtual string Report() => Name;
}

sealed class TimedJob : NamedJob
{
    public TimedJob(string name) : base(name) { }
    public override string Report() => base.Report() + " — timed";
}

UO.Print(new TimedJob("Search").Report());
```

Le interfacce descrivono un contratto, non un'operazione di gioco finita. L'implementazione esplicita dell'interfaccia consente di separare i membri con lo stesso nome. Il moderno C# supporta implementazioni predefinite e membri astratti statici delle interfacce in contratti generici adeguati.

Documentazione ufficiale: [Ereditarietà, interfacce e polimorfismo - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/inheritance).

