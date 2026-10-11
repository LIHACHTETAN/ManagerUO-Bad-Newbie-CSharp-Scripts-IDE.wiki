[Українська](CSharp-Classes) · [Русский](RU-CSharp-Classes) · [English](EN-CSharp-Classes) · [Deutsch](DE-CSharp-Classes) · [Français](FR-CSharp-Classes) · [Italiano](IT-CSharp-Classes) · [Español](ES-CSharp-Classes) · [繁體中文](ZH-TW-CSharp-Classes) · [日本語](JA-CSharp-Classes) · [한국어](KO-CSharp-Classes)

# Класи, об'єкти та конструктори

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

Клас визначає стан та поведінку об'єкта. `new` створює екземпляр, конструктор задає початковий стан, поля зберігають дані, властивості керують доступом, методи виконують дії. `this` позначає поточний екземпляр.




<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var player = new Player();
System.Console.WriteLine(player.Name);
class Player { public string Name = "Archer"; }
```

Результат:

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

У звичайному `.cs`-проекті типи зручно розділяти на файли. У `.csx` можна оголошувати власні типи, але код усередині класу не отримує об'єкт `UO` автоматично: передайте йому API або потрібний делегат явно.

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

Офіційна документація: [Класи, об'єкти та конструктори – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/classes).

