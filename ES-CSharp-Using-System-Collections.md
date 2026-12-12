[Українська](CSharp-Using-System-Collections) · [Русский](RU-CSharp-Using-System-Collections) · [English](EN-CSharp-Using-System-Collections) · [Deutsch](DE-CSharp-Using-System-Collections) · [Français](FR-CSharp-Using-System-Collections) · [Italiano](IT-CSharp-Using-System-Collections) · [Español](ES-CSharp-Using-System-Collections) · [繁體中文](ZH-TW-CSharp-Using-System-Collections) · [日本語](JA-CSharp-Using-System-Collections) · [한국어](KO-CSharp-Using-System-Collections)

# `using System.Collections;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Interfaces y contenedores de colecciones no genéricas.

Tipo representativo `ArrayList`.

## Cuándo usarlo

Adapta una API heredada que acepta IList y devuelve elementos como object.

## Disponibilidad en el motor

- Directiva explícita `using System.Collections;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Collections.NonGeneric.dll`, `System.Collections.dll`, `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Collections.NonGeneric.dll`, `System.Collections.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Ejemplo breve · .cs

```csharp
using System.Collections;

System.Console.WriteLine(typeof(ArrayList).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Collections;

IList oldList = new ArrayList { "iron", "copper" };
Console.WriteLine(oldList.Count);
```

## Temas relacionados

- [Microsoft Learn · System.Collections](https://learn.microsoft.com/dotnet/api/system.collections?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections?view=net-10.0`
