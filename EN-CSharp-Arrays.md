[Українська](CSharp-Arrays) · [Русский](RU-CSharp-Arrays) · [English](EN-CSharp-Arrays) · [Deutsch](DE-CSharp-Arrays) · [Français](FR-CSharp-Arrays) · [Italiano](IT-CSharp-Arrays) · [Español](ES-CSharp-Arrays) · [繁體中文](ZH-TW-CSharp-Arrays) · [日本語](JA-CSharp-Arrays) · [한국어](KO-CSharp-Arrays)

# Arrays, Indexes and Ranges

[Manual C#](EN-CSharp-Language-Manual) · [Examples UO](EN-Runtime-API-Alphabetical-Index)

An array has a fixed length when created and stores elements of the same type. The index starts from zero. `Length` returns the number of elements. A jagged array contains other arrays; multidimensional uses multiple indexes.




<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int[] counts = [2, 3, 4];
System.Console.WriteLine(counts[0]);
System.Console.WriteLine(counts[^1]);
```

Result:

```text
2
4
```

<!-- SIMPLE-CSharp-END -->

```csharp
int[] values = [10, 20, 30, 40];
int last = values[^1];
int[] middle = values[1..3];
UO.Print($"Last={last}, middle={string.Join(",", middle)}");
```

```csharp
int[,] grid = new int[2, 3];
grid[1, 2] = 7;
int[][] groups = [[1, 2], [3]];
UO.Print($"Grid={grid[1, 2]}, group={groups[0].Length}");
```

`^1` denotes the last element, the range of `start..end` does not include `end`. For arrays with unknown content, check the length first, then access the element. Creating an array range creates a new array.

Official Documentation: [Arrays, Indexes, and Ranges - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/arrays).

