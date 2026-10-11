[Українська](CSharp-Memory-Unsafe) · [Русский](RU-CSharp-Memory-Unsafe) · [English](EN-CSharp-Memory-Unsafe) · [Deutsch](DE-CSharp-Memory-Unsafe) · [Français](FR-CSharp-Memory-Unsafe) · [Italiano](IT-CSharp-Memory-Unsafe) · [Español](ES-CSharp-Memory-Unsafe) · [繁體中文](ZH-TW-CSharp-Memory-Unsafe) · [日本語](JA-CSharp-Memory-Unsafe) · [한국어](KO-CSharp-Memory-Unsafe)

# Memory: `ref`, `Span`, `ref struct` and `unsafe`

[Manual C#](EN-CSharp-Language-Manual) · [Examples UO](EN-Runtime-API-Alphabetical-Index)

`Span<T>` and `ReadOnlySpan<T>` give a view over the memory without necessarily copying. `ref`-return and `ref`-local variable allow you to work with an existing storage location. The compiler controls the lifetime of references. `ref struct` cannot be used as a regular heap field; the limits around `await` and `yield` depend on the allowed lifetime.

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

`unsafe` enables pointers and memory functions if the compilation includes `AllowUnsafeBlocks`. `fixed` holds the address of the moved object to the desired location. These are standard C# features and not a way to bypass the game world ownership rules.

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

Official documentation: [Memory: `ref`, `Span`, `ref struct` and `unsafe` - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/unsafe-code).
