[Українська](CSharp-Variables) · [Русский](RU-CSharp-Variables) · [English](EN-CSharp-Variables) · [Deutsch](DE-CSharp-Variables) · [Français](FR-CSharp-Variables) · [Italiano](IT-CSharp-Variables) · [Español](ES-CSharp-Variables) · [繁體中文](ZH-TW-CSharp-Variables) · [日本語](JA-CSharp-Variables) · [한국어](KO-CSharp-Variables)

# Переменные, константы и области видимости

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

Переменная должна быть объявлена до использования и получить значение до чтения. Локальное имя видно внутри своего блока; параметр — внутри метода. `const` задаёт значение времени компиляции, `readonly` ограничивает присваивание поля конструктором или объявлением.

```csharp
const int MaximumAttempts = 3;
int completed = 0;
for (int attempt = 0; attempt < MaximumAttempts; attempt++)
{
    completed++;
}
UO.Print($"Completed: {completed}");
```

В скрипте предпочтительны обычные переменные и отдельные экземпляры классов. Статические поля принадлежат типу, поэтому кэшируемый скомпилированный сценарий может сохранять их между запусками. Не используйте `static` для данных конкретного персонажа.

```csharp
sealed class Options
{
    public readonly int Delay;
    public Options(int delay) => Delay = delay;
}

var options = new Options(100);
await WaitAsync(options.Delay);
```

Официальная документация: [Переменные, константы и области видимости — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/declarations).
