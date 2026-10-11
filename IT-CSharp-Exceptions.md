[Українська](CSharp-Exceptions) · [Русский](RU-CSharp-Exceptions) · [English](EN-CSharp-Exceptions) · [Deutsch](DE-CSharp-Exceptions) · [Français](FR-CSharp-Exceptions) · [Italiano](IT-CSharp-Exceptions) · [Español](ES-CSharp-Exceptions) · [繁體中文](ZH-TW-CSharp-Exceptions) · [日本語](JA-CSharp-Exceptions) · [한국어](KO-CSharp-Exceptions)

# Eccezioni, provare/prendere/finalmente e lanciare

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

`try` limita la regione protetta, `catch` gestisce un'eccezione adeguata, `finally` ripulisce all'uscita. Il filtro `when` seleziona un gestore. `throw;` rilancia l'eccezione corrente, preservando lo stack originale; `throw exception;` cambia inizio.




<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
try { int.Parse("not a number"); }
catch (System.FormatException) { System.Console.WriteLine("Invalid"); }
```

Risultato:

```text
Invalid
```

<!-- SIMPLE-CSharp-END -->

```csharp
try
{
    int value = int.Parse("not a number");
    UO.Print(value.ToString());
}
catch (FormatException error)
{
    UO.Print(error.Message);
}
finally
{
    // Dispose resources owned by this scope.
}
```

```csharp
int RequirePositive(int value)
{
    if (value <= 0) throw new ArgumentOutOfRangeException(nameof(value));
    return value;
}
UO.Print(RequirePositive(3).ToString());
```

Non intercettare la cancellazione senza l'intenzione di terminare la sceneggiatura. La pulizia dovrebbe liberare le proprie risorse; una chiamata di gioco annullata a `finally` può generare nuovamente un'eccezione. L'errore di compilazione viene rilevato prima dell'esecuzione e non è un errore normale all'interno di `try` il codice in esecuzione.

Documentazione ufficiale: [Eccezioni, prova/cattura/finalmente e lancia - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/exceptions/).

