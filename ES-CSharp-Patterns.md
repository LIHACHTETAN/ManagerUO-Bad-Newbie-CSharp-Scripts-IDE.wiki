[Українська](CSharp-Patterns) · [Русский](RU-CSharp-Patterns) · [English](EN-CSharp-Patterns) · [Deutsch](DE-CSharp-Patterns) · [Français](FR-CSharp-Patterns) · [Italiano](IT-CSharp-Patterns) · [Español](ES-CSharp-Patterns) · [繁體中文](ZH-TW-CSharp-Patterns) · [日本語](JA-CSharp-Patterns) · [한국어](KO-CSharp-Patterns)

# Coincidencia de patrones

[Manual C#](ES-CSharp-Language-Manual) · [Ejemplos UO](ES-Runtime-API-Alphabetical-Index)

La plantilla verifica simultáneamente el valor y puede recuperar los datos. Hay disponibles plantillas para constantes, tipos, propiedades, posiciones, relaciones, listas y combinaciones lógicas `and`, `or`, `not`. `_` denota un valor descartado.




<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int value = 15;
System.Console.WriteLine(value is > 10 and < 20);
```

Resultado:

```text
True
```

<!-- SIMPLE-CSharp-END -->

```csharp
object value = "backpack";
if (value is string { Length: > 0 } name)
{
    UO.Print(name);
}
```

```csharp
int[] numbers = [1, 2, 3];
string shape = numbers switch
{
    [1, .., 3] => "starts with 1 and ends with 3",
    [] => "empty",
    _ => "other"
};
UO.Print(shape);
```

Documentación oficial: [Coincidencia de patrones - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/patterns).

