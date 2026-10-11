[Українська](CSharp-Iterators) · [Русский](RU-CSharp-Iterators) · [English](EN-CSharp-Iterators) · [Deutsch](DE-CSharp-Iterators) · [Français](FR-CSharp-Iterators) · [Italiano](IT-CSharp-Iterators) · [Español](ES-CSharp-Iterators) · [繁體中文](ZH-TW-CSharp-Iterators) · [日本語](JA-CSharp-Iterators) · [한국어](KO-CSharp-Iterators)

# Iterators, yield and async sequences

[Manual C#](EN-CSharp-Language-Manual) · [Examples UO](EN-Runtime-API-Alphabetical-Index)

The method with `yield return` gives the elements as they are enumerated, `yield break` completes the sequence. Its body usually begins to work not when creating a sequence, but when enumerating. `IAsyncEnumerable<T>` supports asynchronous receipt of elements via `await foreach`.




<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Collections.Generic.IEnumerable<int> Numbers()
{
    yield return 1;
    yield return 2;
}
foreach (int value in Numbers()) System.Console.WriteLine(value);
```

Result:

```text
1
2
```

<!-- SIMPLE-CSharp-END -->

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

Do not let a deferred sequence access the game API after its script has ended. Source data can change before enumeration. `ToArray` materializes the current elements; reference-valued elements still refer to the same objects.

Official documentation: [Iterators, yield, and async sequences - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/iterators).

