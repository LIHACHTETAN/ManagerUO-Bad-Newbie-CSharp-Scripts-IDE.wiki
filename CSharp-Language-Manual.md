# C# в скриптах ClassicUO

Формат сценария — `.csx`. Roslyn компилирует обычный синтаксис C# для выполнения в .NET.

## Переменные, условия и циклы

```csharp
int attempts = 3;
for (int i = 0; i < attempts; i++)
{
    UO.Print($"Attempt {i + 1}");
    await WaitAsync(100);
}
```

Используйте `int`, `double`, `bool`, `string`, `var`, `if`, `switch`, `for`, `foreach`, `while`, классы и методы. Текст можно форматировать интерполяцией `$"...{value}..."`.

## Коллекции и стандартная библиотека

```csharp
var values = new List<int> { 2, 3, 4 };
UO.Print($"Sum = {values.Sum()}");
```

Для файлов используйте `System.IO`, для коллекций — `System.Collections.Generic`, для асинхронного кода — `Task` и `await`. Пространства `System`, `System.Linq`, `System.Threading` и `System.Threading.Tasks` подключены по умолчанию.

## Ошибки и освобождение ресурсов

```csharp
try
{
    await WaitAsync(100);
    UO.Print("Finished");
}
finally
{
    // Dispose owned resources here. Keep cleanup independent from game calls.
}
```

`using` освобождает ресурсы при выходе. `finally` сохраняется при остановке сценария. Ошибки компиляции показываются с файлом, строкой и колонкой.

## Игровой API

`UO` — объект игровых команд. Часть адаптеров принимает `object`, поскольку допускает несколько форм serial и аргументов. Компилятор проверяет обычный код C#, а допустимые игровые значения дополнительно проверяет API.

[Сигнатуры UO](Runtime-API-Alphabetical-Index) · [Среда выполнения](CSharp-Runtime)

Официальные материалы: [C#](https://learn.microsoft.com/en-us/dotnet/csharp/), [стандартная библиотека .NET](https://learn.microsoft.com/en-us/dotnet/standard/class-library-overview).
