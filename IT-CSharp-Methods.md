[Українська](CSharp-Methods) · [Русский](RU-CSharp-Methods) · [English](EN-CSharp-Methods) · [Deutsch](DE-CSharp-Methods) · [Français](FR-CSharp-Methods) · [Italiano](IT-CSharp-Methods) · [Español](ES-CSharp-Methods) · [繁體中文](ZH-TW-CSharp-Methods) · [日本語](JA-CSharp-Methods) · [한국어](KO-CSharp-Methods)

# Metodi, parametri e funzioni locali

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

Il metodo dichiara il tipo di risultato, il nome e i parametri. `void` significa nessun risultato; altri metodi restituiscono un valore tramite `return`. I sovraccarichi differiscono nei parametri. I parametri nominati e facoltativi si riferiscono alla dichiarazione del metodo specifico.




<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Double(int value) => value * 2;
System.Console.WriteLine(Double(4));
```

Risultato:

```text
8
```

<!-- SIMPLE-CSharp-END -->

```csharp
string MakeMessage(string name, int count = 1)
{
    return $"{name}: {count}";
}
UO.Print(MakeMessage(name: "Items", count: 3));
UO.Print(MakeMessage("Attempt"));
```

```csharp
int Total(params int[] numbers) => numbers.Sum();
int value = Total(2, 3, 4);
UO.Print(value.ToString());
```

I parametri regolari trasmettono il valore di una variabile; Per un riferimento a un oggetto, viene copiato il riferimento stesso. `ref` permette di leggere e modificare la variabile del codice chiamante, `out` richiede l'assegnazione di un valore di output, `in` passa un argomento tramite un collegamento di sola lettura. Restituire un risultato, chiamare un metodo e dichiararlo sono azioni diverse.

```csharp
void Increment(ref int number) => number++;
int current = 1;
Increment(ref current);
bool parsed = int.TryParse("42", out int result);
UO.Print($"Current={current}, parsed={parsed}, result={result}");
```

Documentazione ufficiale: [Metodi, parametri e funzioni locali - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/methods).

