[Українська](CSharp-Keyword-scoped) · [Русский](RU-CSharp-Keyword-scoped) · [English](EN-CSharp-Keyword-scoped) · [Deutsch](DE-CSharp-Keyword-scoped) · [Français](FR-CSharp-Keyword-scoped) · [Italiano](IT-CSharp-Keyword-scoped) · [Español](ES-CSharp-Keyword-scoped) · [繁體中文](ZH-TW-CSharp-Keyword-scoped) · [日本語](JA-CSharp-Keyword-scoped) · [한국어](KO-CSharp-Keyword-scoped)

# C#: `scoped`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

scoped limita la durata valida di un valore di parametro di riferimento o simile a un riferimento. Il compilatore non consentirà la restituzione di tale riferimento in un modo che superi la durata impostata. Il modificatore non rende i dati immutabili: il ref con ambito consente di modificare il valore del chiamante.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
void Add(scoped ref int value) { value += 2; }
int count = 3;
Add(ref count);
System.Console.WriteLine(count);
```

Risultato:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
static int Sum(scoped ReadOnlySpan<int> values);
static void Add(scoped ref int value, int amount);
```

## Lettura dei dati da stackalloc nel parametro con ambito

```csharp
using System;

internal static class Program
{
    public static void Main()
    {
        ReadOnlySpan<int> readings = stackalloc int[] { 3, 5, 7 };
        Console.WriteLine(Sum(readings));
    }
    private static int Sum(scoped ReadOnlySpan<int> values)
    {
        int total = 0;
        foreach (int value in values) total += value;
        return total;
    }
}
```

Risultato:

```text
15
```

## Modifica di un numero tramite un riferimento con ambito senza restituire un riferimento

```csharp
using System;

internal static class Program
{
    public static void Main()
    {
        int points = 10;
        Add(ref points, 4);
        Add(ref points, 6);
        Console.WriteLine(points);
    }
    private static void Add(scoped ref int value, int amount)
    {
        value += amount;
    }
}
```

Risultato:

```text
20
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/declarations#scoped-ref).
