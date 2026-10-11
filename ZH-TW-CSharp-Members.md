[Українська](CSharp-Members) · [Русский](RU-CSharp-Members) · [English](EN-CSharp-Members) · [Deutsch](DE-CSharp-Members) · [Français](FR-CSharp-Members) · [Italiano](IT-CSharp-Members) · [Español](ES-CSharp-Members) · [繁體中文](ZH-TW-CSharp-Members) · [日本語](JA-CSharp-Members) · [한국어](KO-CSharp-Members)

# 欄位、屬性、索引器和修飾符

[手冊C#](ZH-TW-CSharp-Language-Manual) · [範例UO](ZH-TW-Runtime-API-Alphabetical-Index)

`public`、`private`、`protected`、`internal`、`protected internal` 和 `private protected` 指定可用性。 `static`指類型，`readonly`限製字段條目，`const`指定常數。此屬性使用`get`、`set`或`init`；索引器透過`[]`提供存取。




<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var item = new Item();
item.Count = 7;
System.Console.WriteLine(item.Count);
class Item { public int Count { get; set; } }
```

結果:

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

`required` 要求在建立物件時填入成員。物件和集合初始值設定項不會取代對有效遊戲值的檢查。部分類型`partial`在編譯單一專案時組合多個宣告。

官方文件：[欄位、屬性、索引器和修飾符 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/properties)。

