[Українська](CSharp-Resources) · [Русский](RU-CSharp-Resources) · [English](EN-CSharp-Resources) · [Deutsch](DE-CSharp-Resources) · [Français](FR-CSharp-Resources) · [Italiano](IT-CSharp-Resources) · [Español](ES-CSharp-Resources) · [繁體中文](ZH-TW-CSharp-Resources) · [日本語](JA-CSharp-Resources) · [한국어](KO-CSharp-Resources)

# 리소스 해제: `IDisposable`, `using` 및 `await using`

[설명서 C#](KO-CSharp-Language-Manual) · [예시 UO](KO-Runtime-API-Alphabetical-Index)

`IDisposable.Dispose`는 더 이상 필요하지 않은 리소스를 해제합니다. `using`는 릴리스를 코드 영역과 연결합니다. `await using`가 `IAsyncDisposable.DisposeAsync`를 기다리고 있습니다. 가비지 수집기는 관리되는 메모리를 해제하며 적시에 파일 및 기타 외부 리소스를 닫는 대신 사용할 수 없습니다.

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

공식 문서: [릴리스 리소스: `IDisposable`, `using` 및 `await using` - Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/using).
