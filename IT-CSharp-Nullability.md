[Українська](CSharp-Nullability) · [Русский](RU-CSharp-Nullability) · [English](EN-CSharp-Nullability) · [Deutsch](DE-CSharp-Nullability) · [Français](FR-CSharp-Nullability) · [Italiano](IT-CSharp-Nullability) · [Español](ES-CSharp-Nullability) · [繁體中文](ZH-TW-CSharp-Nullability) · [日本語](JA-CSharp-Nullability) · [한국어](KO-CSharp-Nullability)

# null, tipi e controlli nullable

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

`T?` per un tipo di valore non consente alcun valore, ad esempio `int?`. Le annotazioni nullable sui tipi di riferimento aiutano il compilatore a trovare potenziali riferimenti a `null`; non aggiungono il controllo automatico del runtime. `?.` esegue l'accesso condizionato, `??` specifica la sostituzione, `??=` assegna sotto `null`.




<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
System.Console.WriteLine(name ?? "Unknown");
```

Risultato:

```text
Unknown
```

<!-- SIMPLE-CSharp-END -->

```csharp
string? name = null;
string display = name ?? "unknown";
int length = name?.Length ?? 0;
UO.Print($"{display}: {length}");
```

```csharp
int? amount = null;
amount ??= 1;
if (amount is int value)
{
    UO.Print(value.ToString());
}
```

L'operatore `!` sopprime l'avviso di analisi null, ma non impedisce l'eccezione. Per un tipo di valore nullable, seleziona `HasValue`, utilizza un carattere jolly o `GetValueOrDefault`. Un oggetto mancante e uno zero numerico sono stati diversi.

Documentazione ufficiale: [tipi null, nullable e convalide - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/nullable-references).

