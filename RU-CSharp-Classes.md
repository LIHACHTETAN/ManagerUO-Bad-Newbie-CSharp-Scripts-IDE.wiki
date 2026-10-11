[Українська](CSharp-Classes) · [Русский](RU-CSharp-Classes) · [English](EN-CSharp-Classes) · [Deutsch](DE-CSharp-Classes) · [Français](FR-CSharp-Classes) · [Italiano](IT-CSharp-Classes) · [Español](ES-CSharp-Classes) · [繁體中文](ZH-TW-CSharp-Classes) · [日本語](JA-CSharp-Classes) · [한국어](KO-CSharp-Classes)

# Классы, объекты и конструкторы

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

Класс описывает состояние и поведение объекта. `new` создаёт экземпляр, конструктор задаёт начальное состояние, поля хранят данные, свойства управляют доступом, методы выполняют действия. `this` обозначает текущий экземпляр.




<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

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

В обычном `.cs`-проекте типы удобно разделять на файлы. В `.csx` можно объявлять собственные типы, но код внутри класса не получает объект `UO` автоматически: передайте ему API или нужный делегат явно.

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

Официальная документация: [Классы, объекты и конструкторы — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/classes).

