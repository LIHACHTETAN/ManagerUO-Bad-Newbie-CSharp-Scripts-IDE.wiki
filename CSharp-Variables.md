[Українська](CSharp-Variables) · [Русский](RU-CSharp-Variables) · [English](EN-CSharp-Variables) · [Deutsch](DE-CSharp-Variables) · [Français](FR-CSharp-Variables) · [Italiano](IT-CSharp-Variables) · [Español](ES-CSharp-Variables) · [繁體中文](ZH-TW-CSharp-Variables) · [日本語](JA-CSharp-Variables) · [한국어](KO-CSharp-Variables)

# Змінні, константи та області видимості

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

Змінна має бути оголошена до використання та отримати значення до читання. Локальне ім'я видно усередині свого блоку; параметр - усередині методу. `const` задає значення часу компіляції, `readonly` обмежує привласнення поля конструктором або оголошенням.

```csharp
const int MaximumAttempts = 3;
int completed = 0;
for (int attempt = 0; attempt < MaximumAttempts; attempt++)
{
    completed++;
}
UO.Print($"Completed: {completed}");
```

У скрипті кращі звичайні змінні та окремі екземпляри класів. Статичні поля належать типу, тому скомпільований сценарій, що кешується, може зберігати їх між запусками. Не використовуйте `static` для даних конкретного персонажа.

```csharp
sealed class Options
{
    public readonly int Delay;
    public Options(int delay) => Delay = delay;
}

var options = new Options(100);
await WaitAsync(options.Delay);
```

Офіційна документація: [Змінні, константи та області видимості – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/declarations).
