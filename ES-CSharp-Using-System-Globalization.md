[Українська](CSharp-Using-System-Globalization) · [Русский](RU-CSharp-Using-System-Globalization) · [English](EN-CSharp-Using-System-Globalization) · [Deutsch](DE-CSharp-Using-System-Globalization) · [Français](FR-CSharp-Using-System-Globalization) · [Italiano](IT-CSharp-Using-System-Globalization) · [Español](ES-CSharp-Using-System-Globalization) · [繁體中文](ZH-TW-CSharp-Using-System-Globalization) · [日本語](JA-CSharp-Using-System-Globalization) · [한국어](KO-CSharp-Using-System-Globalization)

# `using System.Globalization;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Referencias culturales y reglas de números, fechas y calendarios.

Tipo representativo `CultureInfo`.

## Cuándo usarlo

Usa InvariantCulture al guardar datos y una referencia cultural explícita al mostrarlos.

## Disponibilidad en el motor

- Directiva explícita `using System.Globalization;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Ejemplo breve · .cs

```csharp
using System.Globalization;

System.Console.WriteLine(typeof(CultureInfo).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Globalization;

decimal amount = decimal.Parse("42.5", CultureInfo.InvariantCulture);
Console.WriteLine(amount.ToString("0.00", CultureInfo.InvariantCulture));
```

## Temas relacionados

- [Microsoft Learn · System.Globalization](https://learn.microsoft.com/dotnet/api/system.globalization?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.globalization?view=net-10.0`
