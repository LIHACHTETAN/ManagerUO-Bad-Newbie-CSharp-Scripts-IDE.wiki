[Українська](CSharp-Keyword-fixed) · [Русский](RU-CSharp-Keyword-fixed) · [English](EN-CSharp-Keyword-fixed) · [Deutsch](DE-CSharp-Keyword-fixed) · [Français](FR-CSharp-Keyword-fixed) · [Italiano](IT-CSharp-Keyword-fixed) · [Español](ES-CSharp-Keyword-fixed) · [繁體中文](ZH-TW-CSharp-Keyword-fixed) · [日本語](JA-CSharp-Keyword-fixed) · [한국어](KO-CSharp-Keyword-fixed)

# C#: `fixed`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Per tutta la durata del blocco mantiene i dati gestiti immobili per la lavorazione tramite puntatore; buffer fisso: una dichiarazione separata di un campo di struttura.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int[] values = [3];
unsafe
{
    fixed (int* pointer = values) *pointer = 7;
}
System.Console.WriteLine(values[0]);
```

Abilitare `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>` nel progetto. Il puntatore è valido solo nell’ambito mostrato.

Risultato:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
fixed (Type* pointer = managedValue) { ... }
```

In .csproj, imposta <AllowUnsafeBlocks>true</AllowUnsafeBlocks>. Per i dati gestiti, in genere è più semplice utilizzare Span<T> senza puntatori non elaborati.

## Esempio 1: forma base

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        string text = "ore";
        unsafe { fixed (char* pointer = text) Console.WriteLine(*pointer); }
    }
}
```

## Esempio 2: un'altra forma pratica

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        int[] values = [2, 4, 6];
        unsafe { fixed (int* pointer = values) { pointer[1] = 9; Console.WriteLine(*(pointer + 1)); Console.WriteLine(sizeof(long)); } }
        Console.WriteLine(values[1]);
    }
}
```

## Esempio 3

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        unsafe { Packet packet = default; packet.Bytes[0] = 7; Console.WriteLine(packet.Bytes[0]); }
    }
}
public unsafe struct Packet { public fixed byte Bytes[4]; }
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/fixed).
