[Українська](CSharp-Inheritance-Interfaces) · [Русский](RU-CSharp-Inheritance-Interfaces) · [English](EN-CSharp-Inheritance-Interfaces) · [Deutsch](DE-CSharp-Inheritance-Interfaces) · [Français](FR-CSharp-Inheritance-Interfaces) · [Italiano](IT-CSharp-Inheritance-Interfaces) · [Español](ES-CSharp-Inheritance-Interfaces) · [繁體中文](ZH-TW-CSharp-Inheritance-Interfaces) · [日本語](JA-CSharp-Inheritance-Interfaces) · [한국어](KO-CSharp-Inheritance-Interfaces)

# Спадкування, інтерфейси та поліморфізм

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

Клас має один базовий клас і може продавати кілька інтерфейсів. "`virtual`" дозволяє перевизначення, "`override`" реалізує його, "`abstract`" вимагає реалізації спадкоємцем, "`sealed`" обмежує спадкування. `base` звертається до базової реалізації; `new` приховує член і не замінює `override`.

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

Інтерфейси описують контракт, а чи не готову ігрову операцію. Очевидна реалізація інтерфейсу дозволяє розділити однойменні члени. Сучасний C# підтримує default-реалізації та статичні абстрактні члени інтерфейсів у відповідних generic-контрактах.

Офіційна документація: [Спадкування, інтерфейси та поліморфізм – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/inheritance).
