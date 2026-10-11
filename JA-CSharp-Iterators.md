[Українська](CSharp-Iterators) · [Русский](RU-CSharp-Iterators) · [English](EN-CSharp-Iterators) · [Deutsch](DE-CSharp-Iterators) · [Français](FR-CSharp-Iterators) · [Italiano](IT-CSharp-Iterators) · [Español](ES-CSharp-Iterators) · [繁體中文](ZH-TW-CSharp-Iterators) · [日本語](JA-CSharp-Iterators) · [한국어](KO-CSharp-Iterators)

# イテレータ、yield、および非同期シーケンス

[マニュアルC#](JA-CSharp-Language-Manual) · [例題UO](JA-Runtime-API-Alphabetical-Index)

`yield return` を使用したメソッドは列挙されたとおりに要素を提供し、`yield break` でシーケンスを完了します。その本体は通常、シーケンスを作成するときではなく、列挙するときに機能し始めます。 `IAsyncEnumerable<T>` は、`await foreach` を介した要素の非同期受信をサポートします。

```csharp
IEnumerable<int> Range(int count)
{
    for (int i = 0; i < count; i++) yield return i;
}
foreach (int value in Range(3))
{
    UO.Print(value.ToString());
}
```

```csharp
async IAsyncEnumerable<int> Ticks()
{
    for (int i = 0; i < 3; i++)
    {
        await WaitAsync(10);
        yield return i;
    }
}
await foreach (int tick in Ticks())
{
    UO.Print($"Tick={tick}");
}
```

後で再生可能な API にアクセスするアクティブなスクリプトの外部にあるシーケンスを返さないでください。列挙するときに、ソース データがすでに変更されている可能性があります。 `ToArray` が写真をキャプチャします。

公式ドキュメント: [反復子、yield、および非同期シーケンス - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/iterators)。
