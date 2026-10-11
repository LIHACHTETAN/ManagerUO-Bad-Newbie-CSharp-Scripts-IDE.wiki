[Українська](CSharp-Resources) · [Русский](RU-CSharp-Resources) · [English](EN-CSharp-Resources) · [Deutsch](DE-CSharp-Resources) · [Français](FR-CSharp-Resources) · [Italiano](IT-CSharp-Resources) · [Español](ES-CSharp-Resources) · [繁體中文](ZH-TW-CSharp-Resources) · [日本語](JA-CSharp-Resources) · [한국어](KO-CSharp-Resources)

# リソースのリリース: `IDisposable`、`using`、`await using`

[マニュアルC#](JA-CSharp-Language-Manual) · [例題UO](JA-Runtime-API-Alphabetical-Index)

`IDisposable.Dispose` は、リソースが不要になったときにリソースを解放します。 `using` はリリースをコード領域に関連付けます。 `await using` は `IAsyncDisposable.DisposeAsync` を待っています。ガベージ コレクターは管理メモリを解放しますが、ファイルやその他の外部リソースを適切なタイミングで閉じることに代わるものではありません。




<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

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

結果:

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

公式ドキュメント: [リリースリソース: `IDisposable`、`using`、`await using` - Microsoft 学習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/using)。

