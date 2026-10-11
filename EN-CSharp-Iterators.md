[Українська](CSharp-Iterators) · [Русский](RU-CSharp-Iterators) · [English](EN-CSharp-Iterators) · [Deutsch](DE-CSharp-Iterators) · [Français](FR-CSharp-Iterators) · [Italiano](IT-CSharp-Iterators) · [Español](ES-CSharp-Iterators) · [繁體中文](ZH-TW-CSharp-Iterators) · [日本語](JA-CSharp-Iterators) · [한국어](KO-CSharp-Iterators)

# Iterators, yield and async sequences

[Manual C#](EN-CSharp-Language-Manual) · [Examples UO](EN-Runtime-API-Alphabetical-Index)

The method with `yield return` gives the elements as they are enumerated, `yield break` completes the sequence. Its body usually begins to work not when creating a sequence, but when enumerating. `IAsyncEnumerable<T>` supports asynchronous receipt of elements via `await foreach`.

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

Do not return a sequence outside the active script that will later access its playable API. When enumerating, the source data may have already changed; `ToArray` captures the photo.

Official documentation: [Iterators, yield, and async sequences - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/iterators).
