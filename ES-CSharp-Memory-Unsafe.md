[Українська](CSharp-Memory-Unsafe) · [Русский](RU-CSharp-Memory-Unsafe) · [English](EN-CSharp-Memory-Unsafe) · [Deutsch](DE-CSharp-Memory-Unsafe) · [Français](FR-CSharp-Memory-Unsafe) · [Italiano](IT-CSharp-Memory-Unsafe) · [Español](ES-CSharp-Memory-Unsafe) · [繁體中文](ZH-TW-CSharp-Memory-Unsafe) · [日本語](JA-CSharp-Memory-Unsafe) · [한국어](KO-CSharp-Memory-Unsafe)

# Memoria: `ref`, `Span`, `ref struct` y `unsafe`

[Manual C#](ES-CSharp-Language-Manual) · [Ejemplos UO](ES-Runtime-API-Alphabetical-Index)

`Span<T>` y `ReadOnlySpan<T>` dan una vista de la memoria sin necesariamente copiar. Las variables `ref`-return y `ref`-local le permiten trabajar con una ubicación de almacenamiento existente. El compilador controla la vida útil de las referencias. `ref struct` no se puede utilizar como un campo de montón normal; los límites alrededor de `await` y `yield` dependen de la vida útil permitida.




<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Span<int> values = stackalloc int[] { 2, 3 };
System.Console.WriteLine(values[0] + values[1]);
```

Resultado:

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

`unsafe` habilita punteros y funciones de memoria si la compilación incluye `AllowUnsafeBlocks`. `fixed` contiene la dirección del objeto movido a la ubicación deseada. Estas son características estándar de C# y no una forma de eludir las reglas de propiedad del mundo del juego.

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

Documentación oficial: [Memoria: `ref`, `Span`, `ref struct` y `unsafe` - Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/unsafe-code).

