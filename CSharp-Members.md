[Українська](CSharp-Members) · [Русский](RU-CSharp-Members) · [English](EN-CSharp-Members) · [Deutsch](DE-CSharp-Members) · [Français](FR-CSharp-Members) · [Italiano](IT-CSharp-Members) · [Español](ES-CSharp-Members) · [繁體中文](ZH-TW-CSharp-Members) · [日本語](JA-CSharp-Members) · [한국어](KO-CSharp-Members)

# Поля, властивості, індексатори та модифікатори

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

`public`, `private`, `protected`, `internal`, `protected internal` і `private protected` задають доступність. `static` відноситься до типу, `readonly` обмежує запис поля, `const` задає константу. Властивість використовує `get`, `set` або `init`; індексатор надає доступ через `[]`.




<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var item = new Item();
item.Count = 7;
System.Console.WriteLine(item.Count);
class Item { public int Count { get; set; } }
```

Результат:

```text
7
```

<!-- SIMPLE-CSharp-END -->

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

`required` вимагає заповнити член під час створення об'єкта. Ініціалізатори об'єктів та колекцій не замінюють перевірки допустимих ігрових значень. Часткові типи `partial` об'єднують кілька оголошень під час компіляції одного проекту.

Офіційна документація: [Поля, властивості, індексатори та модифікатори – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/properties).

