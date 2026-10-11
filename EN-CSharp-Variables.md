[Українська](CSharp-Variables) · [Русский](RU-CSharp-Variables) · [English](EN-CSharp-Variables) · [Deutsch](DE-CSharp-Variables) · [Français](FR-CSharp-Variables) · [Italiano](IT-CSharp-Variables) · [Español](ES-CSharp-Variables) · [繁體中文](ZH-TW-CSharp-Variables) · [日本語](JA-CSharp-Variables) · [한국어](KO-CSharp-Variables)

# Variables, Constants and Scope

[Manual C#](EN-CSharp-Language-Manual) · [Examples UO](EN-Runtime-API-Alphabetical-Index)

A variable must be declared before being used and given a value before being read. The local name is visible within its block; parameter - inside the method. `const` specifies a compile-time value, `readonly` limits the field assignment to a constructor or declaration.

```csharp
const int MaximumAttempts = 3;
int completed = 0;
for (int attempt = 0; attempt < MaximumAttempts; attempt++)
{
    completed++;
}
UO.Print($"Completed: {completed}");
```

In a script, regular variables and individual class instances are preferred. Static fields are owned by the type, so the cached compiled script can retain them between runs. Do not use `static` for specific character data.

```csharp
sealed class Options
{
    public readonly int Delay;
    public Options(int delay) => Delay = delay;
}

var options = new Options(100);
await WaitAsync(options.Delay);
```

Official Documentation: [Variables, Constants, and Scope - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/declarations).
