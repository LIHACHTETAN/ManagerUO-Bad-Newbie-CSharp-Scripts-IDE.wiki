[Українська](CSharp-Using-System-Text) · [Русский](RU-CSharp-Using-System-Text) · [English](EN-CSharp-Using-System-Text) · [Deutsch](DE-CSharp-Using-System-Text) · [Français](FR-CSharp-Using-System-Text) · [Italiano](IT-CSharp-Using-System-Text) · [Español](ES-CSharp-Using-System-Text) · [繁體中文](ZH-TW-CSharp-Using-System-Text) · [日本語](JA-CSharp-Using-System-Text) · [한국어](KO-CSharp-Using-System-Text)

# `using System.Text;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Construye y codifica texto y trabaja con valores escalares de Unicode.

Tipo representativo `StringBuilder`.

## Cuándo usarlo

Usa `StringBuilder` para construir un informe con muchas adiciones y obtener la cadena final después del bucle.

## Disponibilidad en el motor

- Directiva explícita `using System.Text;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Text.Encoding.CodePages.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Text.Encoding.Extensions.dll`

## Ejemplo breve · .cs

```csharp
using System.Text;

System.Console.WriteLine(typeof(StringBuilder).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Text;
using System;

var text = new StringBuilder();
text.Append("Count = ").Append(3);
Console.WriteLine(text.ToString());
```

## Temas relacionados

- [Microsoft Learn · System.Text](https://learn.microsoft.com/dotnet/api/system.text?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
