[Українська](CSharp-Resources) · [Русский](RU-CSharp-Resources) · [English](EN-CSharp-Resources) · [Deutsch](DE-CSharp-Resources) · [Français](FR-CSharp-Resources) · [Italiano](IT-CSharp-Resources) · [Español](ES-CSharp-Resources) · [繁體中文](ZH-TW-CSharp-Resources) · [日本語](JA-CSharp-Resources) · [한국어](KO-CSharp-Resources)

# Звільнення ресурсів: `IDisposable`, `using` та `await using`

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

`IDisposable.Dispose` звільняє ресурс, коли він більше не потрібний. `using` пов'язує звільнення з областю коду; `await using` очікує `IAsyncDisposable.DisposeAsync`. Складальник сміття звільняє керовану пам'ять та не замінює своєчасне закриття файлів та інших зовнішніх ресурсів.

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

Офіційна документація: [Звільнення ресурсів: `IDisposable`, `using` та `await using` — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/using).
