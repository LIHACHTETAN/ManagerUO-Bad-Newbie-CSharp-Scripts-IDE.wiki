[Українська](CSharp-Inheritance-Interfaces) · [Русский](RU-CSharp-Inheritance-Interfaces) · [English](EN-CSharp-Inheritance-Interfaces) · [Deutsch](DE-CSharp-Inheritance-Interfaces) · [Français](FR-CSharp-Inheritance-Interfaces) · [Italiano](IT-CSharp-Inheritance-Interfaces) · [Español](ES-CSharp-Inheritance-Interfaces) · [繁體中文](ZH-TW-CSharp-Inheritance-Interfaces) · [日本語](JA-CSharp-Inheritance-Interfaces) · [한국어](KO-CSharp-Inheritance-Interfaces)

# Vererbung, Schnittstellen und Polymorphismus

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

Eine Klasse hat eine Basisklasse und kann mehrere Schnittstellen implementieren. `virtual` ermöglicht das Überschreiben, `override` implementiert es, `abstract` erfordert die Implementierung durch den Erben, `sealed` schränkt die Vererbung ein. `base` bezieht sich auf die zugrunde liegende Implementierung; `new` verbirgt das Mitglied und ersetzt nicht `override`.




<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
ILabel item = new Item();
System.Console.WriteLine(item.Label);
interface ILabel { string Label { get; } }
class Item : ILabel { public string Label => "Ore"; }
```

Ergebnis:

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

Schnittstellen beschreiben einen Vertrag, keinen abgeschlossenen Spielbetrieb. Durch die explizite Implementierung der Schnittstelle können Sie Mitglieder mit demselben Namen trennen. Modern C# unterstützt Standardimplementierungen und statische abstrakte Mitglieder von Schnittstellen in geeigneten generischen Verträgen.

Offizielle Dokumentation: [Vererbung, Schnittstellen und Polymorphismus – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/inheritance).

