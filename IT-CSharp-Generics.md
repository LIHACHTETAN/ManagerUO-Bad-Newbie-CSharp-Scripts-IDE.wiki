[Українська](CSharp-Generics) · [Русский](RU-CSharp-Generics) · [English](EN-CSharp-Generics) · [Deutsch](DE-CSharp-Generics) · [Français](FR-CSharp-Generics) · [Italiano](IT-CSharp-Generics) · [Español](ES-CSharp-Generics) · [繁體中文](ZH-TW-CSharp-Generics) · [日本語](JA-CSharp-Generics) · [한국어](KO-CSharp-Generics)

# Generici e restrizioni di tipo

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

Un tipo o metodo generico riceve parametri di tipo, ad esempio `T`. Il compilatore controlla le chiamate a questi tipi. I vincoli `where` descrivono le proprietà necessarie: tipo base, interfaccia, `class`, `struct`, `notnull`, `unmanaged` o costruttore accessibile `new()`.




<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
T Echo<T>(T value) => value;
System.Console.WriteLine(Echo(7));
System.Console.WriteLine(Echo("ore"));
```

Risultato:

```text
7
ore
```

<!-- SIMPLE-CSharp-END -->

```csharp
T FirstOrFallback<T>(IReadOnlyList<T> values, T fallback)
{
    return values.Count > 0 ? values[0] : fallback;
}

int first = FirstOrFallback(new[] { 10, 20 }, 0);
UO.Print(first.ToString());
```

```csharp
sealed class Store<T> where T : notnull
{
    private readonly HashSet<T> values = new();
    public bool Add(T value) => values.Add(value);
    public int Count => values.Count;
}

var store = new Store<string>();
store.Add("self");
UO.Print(store.Count.ToString());
```

`in` e `out` per interfacce generiche e delegati esprimono controvarianza e covarianza; questo è un uso diverso delle parole rispetto ai parametri del metodo `in`/`out`. Specificano conversioni valide di tipi di riferimento compatibili.

Documentazione ufficiale: [Generici e vincoli di tipo - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/generics).

