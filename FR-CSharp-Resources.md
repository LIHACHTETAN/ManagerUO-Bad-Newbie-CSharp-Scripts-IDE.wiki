[Українська](CSharp-Resources) · [Русский](RU-CSharp-Resources) · [English](EN-CSharp-Resources) · [Deutsch](DE-CSharp-Resources) · [Français](FR-CSharp-Resources) · [Italiano](IT-CSharp-Resources) · [Español](ES-CSharp-Resources) · [繁體中文](ZH-TW-CSharp-Resources) · [日本語](JA-CSharp-Resources) · [한국어](KO-CSharp-Resources)

# Ressources de version : `IDisposable`, `using` et `await using`

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

`IDisposable.Dispose` libère une ressource lorsqu'elle n'est plus nécessaire. `using` associe la version à la zone de code ; `await using` attend `IAsyncDisposable.DisposeAsync`. Le garbage collector libère la mémoire gérée et ne remplace pas la fermeture des fichiers et autres ressources externes en temps opportun.




<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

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

Résultat:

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

Documentation officielle : [Ressources de version : `IDisposable`, `using` et `await using` - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/using).

