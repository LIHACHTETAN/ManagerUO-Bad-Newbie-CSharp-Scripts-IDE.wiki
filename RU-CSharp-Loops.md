[Українська](CSharp-Loops) · [Русский](RU-CSharp-Loops) · [English](EN-CSharp-Loops) · [Deutsch](DE-CSharp-Loops) · [Français](FR-CSharp-Loops) · [Italiano](IT-CSharp-Loops) · [Español](ES-CSharp-Loops) · [繁體中文](ZH-TW-CSharp-Loops) · [日本語](JA-CSharp-Loops) · [한국어](KO-CSharp-Loops)

# Циклы, break, continue и return

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

`for` задаёт начальное действие, условие и изменение; `foreach` перебирает последовательность; `while` проверяет условие до итерации; `do` — после неё. `break` завершает цикл, `continue` переходит к следующей итерации, `return` выходит из метода или сценария.




<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
for (int i = 0; i < 3; i++)
    System.Console.WriteLine(i);
```

Результат:

```text
0
1
2
```

<!-- SIMPLE-CSharp-END -->

```csharp
for (int attempt = 1; attempt <= 3; attempt++)
{
    UO.Print($"Attempt {attempt}");
    await WaitAsync(100);
}
```

```csharp
string[] names = ["self", "backpack", "lasttarget"];
foreach (string name in names)
{
    if (name == "backpack") continue;
    UO.Print(UO.GetSerial(name));
}
```

```csharp
int left = 3;
while (left > 0)
{
    left--;
    await WaitAsync(50);
}
do
{
    UO.Print("Runs at least once");
} while (false);
```

Бесконечные фоновые сценарии должны иметь понятное условие остановки и ожидания, когда ожидают внешнее состояние. `goto` существует в языке, но обычные циклы и методы обычно яснее.

Официальная документация: [Циклы, break, continue и return — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements).

