[Українська](CSharp-Methods) · [Русский](RU-CSharp-Methods) · [English](EN-CSharp-Methods) · [Deutsch](DE-CSharp-Methods) · [Français](FR-CSharp-Methods) · [Italiano](IT-CSharp-Methods) · [Español](ES-CSharp-Methods) · [繁體中文](ZH-TW-CSharp-Methods) · [日本語](JA-CSharp-Methods) · [한국어](KO-CSharp-Methods)

# Methods, parameters and local functions

[Manual C#](EN-CSharp-Language-Manual) · [Examples UO](EN-Runtime-API-Alphabetical-Index)

The method declares the result type, name and parameters. `void` means no result; other methods return a value via `return`. Overloads differ in parameters. Named and optional parameters refer to the specific method declaration.




<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Double(int value) => value * 2;
System.Console.WriteLine(Double(4));
```

Result:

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

Regular parameters pass the value of a variable; For a reference to an object, the reference itself is copied. `ref` allows you to read and change the variable of the calling code, `out` requires assigning an output value, `in` passes an argument via a readonly link. Returning a result, calling a method, and declaring it are different actions.

```csharp
void Increment(ref int number) => number++;
int current = 1;
Increment(ref current);
bool parsed = int.TryParse("42", out int result);
UO.Print($"Current={current}, parsed={parsed}, result={result}");
```

Official documentation: [Methods, parameters, and local functions - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/methods).

