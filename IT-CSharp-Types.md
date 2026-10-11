[Українська](CSharp-Types) · [Русский](RU-CSharp-Types) · [English](EN-CSharp-Types) · [Deutsch](DE-CSharp-Types) · [Français](FR-CSharp-Types) · [Italiano](IT-CSharp-Types) · [Español](ES-CSharp-Types) · [繁體中文](ZH-TW-CSharp-Types) · [日本語](JA-CSharp-Types) · [한국어](KO-CSharp-Types)

# Tutti i tipi integrati

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

| Digitare | Destinazione |
| --- | --- |
| `bool` | Booleano |
| `byte`, `sbyte`, `short`, `ushort` | Interi piccoli |
| `int`, `uint`, `long`, `ulong` | Interi con segno e senza segno |
| `nint`, `nuint` | Interi la dimensione di un puntatore al processo |
| `float`, `double` | Numeri in virgola mobile |
| `decimal` | Calcoli decimali |
| `char` | Unità di codice UTF-16 |
| `string` | Testo immutabile |
| `object` | Tipo base comune |
| `dynamic` | Collegamento delle operazioni in fase di esecuzione |

I tipi di valore includono numeri, `bool`, `char`, strutture ed enumerazioni. Classi, matrici, stringhe, interfacce e delegati sono tipi di riferimento. Assegnare ad una struttura ne copia il valore; l'assegnazione di riferimento può lasciare due variabili con un oggetto.




<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 3;
string name = "Ore";
bool ready = true;
System.Console.WriteLine($"{name}:{count}:{ready}");
```

Risultato:

```text
Ore:3:True
```

<!-- SIMPLE-CSharp-END -->

```csharp
int hp = 50;
double fraction = hp / 100.0;
decimal price = 12.50m;
string text = $"HP={hp}, fraction={fraction:F2}, price={price}";
UO.Print(text);
```

`var` deduce il tipo dall'espressione iniziale; non è un tipo dinamico separato. `void` significa che non esiste alcun valore di ritorno per il metodo. `default(T)` crea un valore predefinito per `T`.

```csharp
var count = 3;
object boxed = count;
int restored = (int)boxed;
UO.Print(restored.ToString());
```

Documentazione ufficiale: [Tutti i tipi integrati - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/built-in-types).

