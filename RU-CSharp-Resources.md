[Українська](CSharp-Resources) · [Русский](RU-CSharp-Resources) · [English](EN-CSharp-Resources) · [Deutsch](DE-CSharp-Resources) · [Français](FR-CSharp-Resources) · [Italiano](IT-CSharp-Resources) · [Español](ES-CSharp-Resources) · [繁體中文](ZH-TW-CSharp-Resources) · [日本語](JA-CSharp-Resources) · [한국어](KO-CSharp-Resources)

# Освобождение ресурсов: `IDisposable`, `using` и `await using`

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

`IDisposable.Dispose` освобождает ресурс, когда он больше не нужен. `using` связывает освобождение с областью кода; `await using` ожидает `IAsyncDisposable.DisposeAsync`. Сборщик мусора освобождает управляемую память и не заменяет своевременное закрытие файлов и других внешних ресурсов.




<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System;
using (var stream = new System.IO.MemoryStream())
{
    stream.WriteByte(65);
    Console.WriteLine(stream.Length);
}
```

Результат:

```text
1
```

<!-- SIMPLE-CSharp-END -->

```csharp
{
    using var stream = new System.IO.MemoryStream();
    stream.WriteByte(42);
    stream.Position = 0;
    UO.Print(stream.ReadByte().ToString());
}
```

```csharp
sealed class Lease : IAsyncDisposable
{
    public bool Released { get; private set; }
    public ValueTask DisposeAsync()
    {
        Released = true;
        return ValueTask.CompletedTask;
    }
}

var lease = new Lease();
await using (lease)
{
    await WaitAsync(10);
}
UO.Print(lease.Released.ToString());
```

Официальная документация: [Освобождение ресурсов: `IDisposable`, `using` и `await using` — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/using).

