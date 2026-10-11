[Українська](CSharp-Strings) · [Русский](RU-CSharp-Strings) · [English](EN-CSharp-Strings) · [Deutsch](DE-CSharp-Strings) · [Français](FR-CSharp-Strings) · [Italiano](IT-CSharp-Strings) · [Español](ES-CSharp-Strings) · [繁體中文](ZH-TW-CSharp-Strings) · [日本語](JA-CSharp-Strings) · [한국어](KO-CSharp-Strings)

# Cadenas, formato y expresiones regulares.

[Manual C#](ES-CSharp-Language-Manual) · [Ejemplos UO](ES-Runtime-API-Alphabetical-Index)

Las cadenas son inmutables. Una cadena normal utiliza secuencias de escape, una cadena textual `@"..."` conserva barras invertidas, una cadena interpolada `$"..."` sustituye expresiones, una cadena sin formato utiliza comillas múltiples para texto de varias líneas. El formato de los números depende del recorte seleccionado.




<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string name = "ore";
System.Console.WriteLine(name.ToUpperInvariant());
System.Console.WriteLine($"Length={name.Length}");
```

Resultado:

```text
ORE
Length=3
```

<!-- SIMPLE-CSharp-END -->

```csharp
string path = @"C:\Games\UltimaOnline";
int amount = 12;
string message = $"Amount={amount:D3}";
UO.Print(message);
UO.Print(path);
```

```csharp
using System.Text.RegularExpressions;
string text = "HP: 42";
Match match = Regex.Match(text, @"\d+");
if (match.Success && int.TryParse(match.Value, out int hp))
{
    UO.Print(hp.ToString());
}
```

Para acumular texto grande, use `StringBuilder`. Para comparaciones, seleccione explícitamente `StringComparison` o `StringComparer`. `char` no siempre representa el carácter completo visible para el usuario; Considere `Rune` y elementos de texto al procesar Unicode.

Documentación oficial: [Cadenas, formato y expresiones regulares - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/strings/).

