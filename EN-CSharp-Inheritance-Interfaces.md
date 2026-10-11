[Українська](CSharp-Inheritance-Interfaces) · [Русский](RU-CSharp-Inheritance-Interfaces) · [English](EN-CSharp-Inheritance-Interfaces) · [Deutsch](DE-CSharp-Inheritance-Interfaces) · [Français](FR-CSharp-Inheritance-Interfaces) · [Italiano](IT-CSharp-Inheritance-Interfaces) · [Español](ES-CSharp-Inheritance-Interfaces) · [繁體中文](ZH-TW-CSharp-Inheritance-Interfaces) · [日本語](JA-CSharp-Inheritance-Interfaces) · [한국어](KO-CSharp-Inheritance-Interfaces)

# Inheritance, interfaces and polymorphism

[Manual C#](EN-CSharp-Language-Manual) · [Examples UO](EN-Runtime-API-Alphabetical-Index)

A class has one base class and can implement multiple interfaces. `virtual` allows override, `override` implements it, `abstract` requires implementation by the heir, `sealed` restricts inheritance. `base` refers to the underlying implementation; `new` hides the member and does not replace `override`.




<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
ILabel item = new Item();
System.Console.WriteLine(item.Label);
interface ILabel { string Label { get; } }
class Item : ILabel { public string Label => "Ore"; }
```

Result:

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

Interfaces describe a contract, not a finished game operation. Explicit implementation of the interface allows you to separate members of the same name. Modern C# supports default implementations and static abstract members of interfaces in suitable generic contracts.

Official Documentation: [Inheritance, Interfaces, and Polymorphism - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/inheritance).

