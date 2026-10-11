[Українська](CSharp-Memory-Unsafe) · [Русский](RU-CSharp-Memory-Unsafe) · [English](EN-CSharp-Memory-Unsafe) · [Deutsch](DE-CSharp-Memory-Unsafe) · [Français](FR-CSharp-Memory-Unsafe) · [Italiano](IT-CSharp-Memory-Unsafe) · [Español](ES-CSharp-Memory-Unsafe) · [繁體中文](ZH-TW-CSharp-Memory-Unsafe) · [日本語](JA-CSharp-Memory-Unsafe) · [한국어](KO-CSharp-Memory-Unsafe)

# Memoria: `ref`, `Span`, `ref struct` e `unsafe`

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

`Span<T>` e `ReadOnlySpan<T>` danno una visione della memoria senza necessariamente copiare. `ref`-return e `ref`-variabile locale consentono di lavorare con una posizione di archiviazione esistente. Il compilatore controlla la durata dei riferimenti. `ref struct` non può essere utilizzato come un normale campo heap; i limiti attorno a `await` e `yield` dipendono dalla durata consentita.




<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Span<int> values = stackalloc int[] { 2, 3 };
System.Console.WriteLine(values[0] + values[1]);
```

Risultato:

```text
5
```

<!-- SIMPLE-CSharp-END -->

```csharp
static int SumSmall()
{
    Span<int> values = stackalloc int[] { 1, 2, 3 };
    int total = 0;
    foreach (int value in values) total += value;
    return total;
}
UO.Print(SumSmall().ToString());
```

`unsafe` abilita puntatori e funzioni di memoria se la compilazione include `AllowUnsafeBlocks`. `fixed` mantiene l'indirizzo dell'oggetto spostato nella posizione desiderata. Queste sono funzionalità standard di C# e non un modo per aggirare le regole sulla proprietà del mondo di gioco.

```csharp
// PROJECT-EXAMPLE
namespace UserTools;

public static class PointerExample
{
    public static unsafe int ReadLocal()
    {
        int value = 42;
        int* address = &value;
        return *address;
    }
}
```

Documentazione ufficiale: [Memoria: `ref`, `Span`, `ref struct` e `unsafe` - Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/unsafe-code).

