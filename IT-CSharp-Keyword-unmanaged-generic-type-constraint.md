[Українська](CSharp-Keyword-unmanaged-generic-type-constraint) · [Русский](RU-CSharp-Keyword-unmanaged-generic-type-constraint) · [English](EN-CSharp-Keyword-unmanaged-generic-type-constraint) · [Deutsch](DE-CSharp-Keyword-unmanaged-generic-type-constraint) · [Français](FR-CSharp-Keyword-unmanaged-generic-type-constraint) · [Italiano](IT-CSharp-Keyword-unmanaged-generic-type-constraint) · [Español](ES-CSharp-Keyword-unmanaged-generic-type-constraint) · [繁體中文](ZH-TW-CSharp-Keyword-unmanaged-generic-type-constraint) · [日本語](JA-CSharp-Keyword-unmanaged-generic-type-constraint) · [한국어](KO-CSharp-Keyword-unmanaged-generic-type-constraint)

# C#: `unmanaged` — tipo limite del parametro

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Il vincolo where T: non gestito consente solo tipi di valore senza riferimenti gestiti nella loro composizione. Ti consente di utilizzare sizeof(T) e T* in un contesto non sicuro consentito. Si tratta di un vincolo di tipo, non di una convenzione di chiamata di funzione. Non è combinato con una struttura separata o new().






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Size<T>() where T : unmanaged
{
    unsafe { return sizeof(T); }
}
System.Console.WriteLine(Size<int>());
```

Risultato:

```text
4
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
static int ByteSize<T>() where T : unmanaged;
static void Swap<T>(T* left, T* right) where T : unmanaged;
```

## La dimensione di un tipo e di una struttura semplice senza riferimenti

File `Example.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>14.0</LangVersion>
    <Nullable>enable</Nullable>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
  </PropertyGroup>

</Project>
```

File `Program.cs`:

```csharp
using System;

public struct GridPoint { public int X; public int Y; }
internal static unsafe class Program
{
    public static void Main()
    {
        Console.WriteLine(ByteSize<int>());
        Console.WriteLine(ByteSize<GridPoint>());
    }
    private static int ByteSize<T>() where T : unmanaged => sizeof(T);
}
```

Risultato:

```text
4
8
```

## Scambio generalizzato di valori​​tramite puntatori

File `Example.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>14.0</LangVersion>
    <Nullable>enable</Nullable>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
  </PropertyGroup>

</Project>
```

File `Program.cs`:

```csharp
using System;

internal static unsafe class Program
{
    public static void Main()
    {
        int left = 10;
        int right = 25;
        Swap(&left, &right);
        Console.WriteLine($"{left},{right}");
    }
    private static void Swap<T>(T* left, T* right) where T : unmanaged
    {
        T temporary = *left;
        *left = *right;
        *right = temporary;
    }
}
```

Risultato:

```text
25,10
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters#unmanaged-constraint).
