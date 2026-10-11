[Українська](CSharp-Iterators) · [Русский](RU-CSharp-Iterators) · [English](EN-CSharp-Iterators) · [Deutsch](DE-CSharp-Iterators) · [Français](FR-CSharp-Iterators) · [Italiano](IT-CSharp-Iterators) · [Español](ES-CSharp-Iterators) · [繁體中文](ZH-TW-CSharp-Iterators) · [日本語](JA-CSharp-Iterators) · [한국어](KO-CSharp-Iterators)

# Itérateurs, séquences de rendement et asynchrones

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

La méthode avec `yield return` donne les éléments tels qu'ils sont énumérés, `yield break` complète la séquence. Son corps commence généralement à fonctionner non pas lors de la création d'une séquence, mais lors de l'énumération. `IAsyncEnumerable<T>` prend en charge la réception asynchrone d'éléments via `await foreach`.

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

Ne renvoyez pas une séquence en dehors du script actif qui accédera ultérieurement à son API jouable. Lors de l'énumération, les données sources peuvent avoir déjà changé ; `ToArray` capture la photo.

Documentation officielle : [Itérateurs, rendement et séquences asynchrones - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/iterators).
