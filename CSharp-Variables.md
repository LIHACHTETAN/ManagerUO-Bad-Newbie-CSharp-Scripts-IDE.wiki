[Українська](CSharp-Variables) · [Русский](RU-CSharp-Variables) · [English](EN-CSharp-Variables) · [Deutsch](DE-CSharp-Variables) · [Français](FR-CSharp-Variables) · [Italiano](IT-CSharp-Variables) · [Español](ES-CSharp-Variables) · [繁體中文](ZH-TW-CSharp-Variables) · [日本語](JA-CSharp-Variables) · [한국어](KO-CSharp-Variables)

# Змінні, константи та області видимості

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

Змінна має бути оголошена до використання та отримати значення до читання. Локальне ім'я видно усередині свого блоку; параметр - усередині методу. `const` задає значення часу компіляції, `readonly` обмежує привласнення поля конструктором або оголошенням.




<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 2;
count += 3;
const int Limit = 10;
System.Console.WriteLine($"{count}/{Limit}");
```

Результат:

```text
5/10
```

<!-- SIMPLE-CSharp-END -->

```csharp
const int MaximumAttempts = 3;
int completed = 0;
for (int attempt = 0; attempt < MaximumAttempts; attempt++)
{
    completed++;
}
UO.Print($"Completed: {completed}");
```

Статичне поле належить типу й спільне для його екземплярів під час одного виконання. Тут кожен запуск `.csx`, `.cs` або `.csproj` ізолює користувацькі типи та їхні static-поля; кешування скомпільованого коду не зберігає їх між запусками. Статичні дані спільних бібліотек .NET і хоста залишаються спільними: не зберігайте в них дані конкретного персонажа.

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

