[Українська](CSharp-Keyword-unmanaged-generic-type-constraint) · [Русский](RU-CSharp-Keyword-unmanaged-generic-type-constraint) · [English](EN-CSharp-Keyword-unmanaged-generic-type-constraint) · [Deutsch](DE-CSharp-Keyword-unmanaged-generic-type-constraint) · [Français](FR-CSharp-Keyword-unmanaged-generic-type-constraint) · [Italiano](IT-CSharp-Keyword-unmanaged-generic-type-constraint) · [Español](ES-CSharp-Keyword-unmanaged-generic-type-constraint) · [繁體中文](ZH-TW-CSharp-Keyword-unmanaged-generic-type-constraint) · [日本語](JA-CSharp-Keyword-unmanaged-generic-type-constraint) · [한국어](KO-CSharp-Keyword-unmanaged-generic-type-constraint)

# C#: `unmanaged` — límite de parámetro de tipo

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

La restricción donde T: no administrada solo permite tipos de valores sin referencias administradas en su composición. Le permite usar sizeof(T) y T* en un contexto inseguro permitido. Esta es una restricción de tipo, no una convención de llamada a función. No se combina con estructuras separadas o nuevas ().






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Size<T>() where T : unmanaged
{
    unsafe { return sizeof(T); }
}
System.Console.WriteLine(Size<int>());
```

Resultado:

```text
4
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
static int ByteSize<T>() where T : unmanaged;
static void Swap<T>(T* left, T* right) where T : unmanaged;
```

## El tamaño de un tipo simple y estructura sin referencias.

Archivo `Example.csproj`:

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

Archivo `Program.cs`:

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

Resultado:

```text
4
8
```

## Intercambio generalizado de valores mediante punteros

Archivo `Example.csproj`:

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

Archivo `Program.cs`:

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

Resultado:

```text
25,10
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters#unmanaged-constraint).
