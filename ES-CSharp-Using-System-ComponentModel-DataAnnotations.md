[Українська](CSharp-Using-System-ComponentModel-DataAnnotations) · [Русский](RU-CSharp-Using-System-ComponentModel-DataAnnotations) · [English](EN-CSharp-Using-System-ComponentModel-DataAnnotations) · [Deutsch](DE-CSharp-Using-System-ComponentModel-DataAnnotations) · [Français](FR-CSharp-Using-System-ComponentModel-DataAnnotations) · [Italiano](IT-CSharp-Using-System-ComponentModel-DataAnnotations) · [Español](ES-CSharp-Using-System-ComponentModel-DataAnnotations) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel-DataAnnotations) · [日本語](JA-CSharp-Using-System-ComponentModel-DataAnnotations) · [한국어](KO-CSharp-Using-System-ComponentModel-DataAnnotations)

# `using System.ComponentModel.DataAnnotations;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Reglas de validación declarativas y metadatos de presentación.

Tipo representativo `RangeAttribute`.

## Cuándo usarlo

Comprueba los límites de un intervalo antes de aplicar los ajustes.

## Disponibilidad en el motor

- Directiva explícita `using System.ComponentModel.DataAnnotations;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.ComponentModel.Annotations.dll`
- El ensamblado reenvía tipos a otra DLL `System.ComponentModel.Annotations.dll`

## Ejemplo breve · .cs

```csharp
using System.ComponentModel.DataAnnotations;

System.Console.WriteLine(typeof(RangeAttribute).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.ComponentModel.DataAnnotations;

var allowed = new RangeAttribute(1, 60);
Console.WriteLine(allowed.IsValid(30));
```

## Temas relacionados

- [Microsoft Learn · System.ComponentModel.DataAnnotations](https://learn.microsoft.com/dotnet/api/system.componentmodel.dataannotations?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations?view=net-10.0`
