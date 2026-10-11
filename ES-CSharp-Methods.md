[Українська](CSharp-Methods) · [Русский](RU-CSharp-Methods) · [English](EN-CSharp-Methods) · [Deutsch](DE-CSharp-Methods) · [Français](FR-CSharp-Methods) · [Italiano](IT-CSharp-Methods) · [Español](ES-CSharp-Methods) · [繁體中文](ZH-TW-CSharp-Methods) · [日本語](JA-CSharp-Methods) · [한국어](KO-CSharp-Methods)

# Métodos, parámetros y funciones locales.

[Manual C#](ES-CSharp-Language-Manual) · [Ejemplos UO](ES-Runtime-API-Alphabetical-Index)

El método declara el tipo de resultado, el nombre y los parámetros. `void` significa ningún resultado; otros métodos devuelven un valor a través de `return`. Las sobrecargas difieren en los parámetros. Los parámetros con nombre y opcionales se refieren a la declaración del método específico.




<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Double(int value) => value * 2;
System.Console.WriteLine(Double(4));
```

Resultado:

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

Los parámetros regulares pasan el valor de una variable; Para una referencia a un objeto, se copia la referencia misma. `ref` le permite leer y cambiar la variable del código de llamada, `out` requiere asignar un valor de salida, `in` pasa un argumento a través de un enlace de solo lectura. Devolver un resultado, llamar a un método y declararlo son acciones diferentes.

```csharp
void Increment(ref int number) => number++;
int current = 1;
Increment(ref current);
bool parsed = int.TryParse("42", out int result);
UO.Print($"Current={current}, parsed={parsed}, result={result}");
```

Documentación oficial: [Métodos, parámetros y funciones locales - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/methods).

