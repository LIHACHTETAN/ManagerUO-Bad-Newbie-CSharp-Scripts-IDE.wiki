[Українська](CSharp-Namespaces-Extensions) · [Русский](RU-CSharp-Namespaces-Extensions) · [English](EN-CSharp-Namespaces-Extensions) · [Deutsch](DE-CSharp-Namespaces-Extensions) · [Français](FR-CSharp-Namespaces-Extensions) · [Italiano](IT-CSharp-Namespaces-Extensions) · [Español](ES-CSharp-Namespaces-Extensions) · [繁體中文](ZH-TW-CSharp-Namespaces-Extensions) · [日本語](JA-CSharp-Namespaces-Extensions) · [한국어](KO-CSharp-Namespaces-Extensions)

# Spazi dei nomi, utilizzo e metodi di estensione

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

`namespace` raggruppa i tipi e aiuta a evitare nomi duplicati. `using` include uno spazio dei nomi, alias specifica un nome diverso per il tipo, `using static` include membri statici. `global using` è valido in tutti i file di un progetto normale.




<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System;
Console.WriteLine("ore".Twice());
static class TextTools { public static string Twice(this string value) => value + value; }
```

Risultato:

```text
oreore
```

<!-- SIMPLE-CSharp-END -->

```csharp
// PROJECT-EXAMPLE
using System;
using Number = System.Int32;
using static System.Math;

namespace UserTools;

public static class Calculation
{
    public static Number Clamp(Number value) => Max(0, Min(100, value));
}
```

Il metodo di estensione è dichiarato in un tipo statico adatto del normale progetto `.cs`. Consente di chiamare un metodo statico come membro di un oggetto senza modificare la dichiarazione di tipo originale. Il codice dell'estensione può modificare lo stato dell'oggetto passato se il suo API consente tale modifica. In `.csx` puoi utilizzare interni già collegati, ad esempio LINQ; Progetta dichiarazioni di spazi dei nomi ed estensioni di libreria in fonti regolari.

```csharp
// PROJECT-EXAMPLE
using System;

namespace UserTools;

public static class NumberExtensions
{
    public static bool IsPositive(this int value) => value > 0;
}

public static class Example
{
    public static bool Run() => (3).IsPositive();
}
```

Documentazione ufficiale: [Spazi dei nomi, utilizzo e metodi di estensione - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods).

