[Українська](CSharp-Using-System-Collections-Specialized) · [Русский](RU-CSharp-Using-System-Collections-Specialized) · [English](EN-CSharp-Using-System-Collections-Specialized) · [Deutsch](DE-CSharp-Using-System-Collections-Specialized) · [Français](FR-CSharp-Using-System-Collections-Specialized) · [Italiano](IT-CSharp-Using-System-Collections-Specialized) · [Español](ES-CSharp-Using-System-Collections-Specialized) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Specialized) · [日本語](JA-CSharp-Using-System-Collections-Specialized) · [한국어](KO-CSharp-Using-System-Collections-Specialized)

# `using System.Collections.Specialized;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Listas especializadas y colecciones de clave y valor.

Tipo representativo `NameValueCollection`.

## Cuándo usarlo

Lee varios valores de una clave heredada con NameValueCollection.

## Disponibilidad en el motor

- Directiva explícita `using System.Collections.Specialized;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Collections.NonGeneric.dll`, `System.Collections.Specialized.dll`, `System.ObjectModel.dll`
- El ensamblado reenvía tipos a otra DLL `System.Collections.NonGeneric.dll`, `System.Collections.Specialized.dll`, `System.ObjectModel.dll`

## Ejemplo breve · .cs

```csharp
using System.Collections.Specialized;

System.Console.WriteLine(typeof(NameValueCollection).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Collections.Specialized;

var options = new NameValueCollection();
options.Add("filter", "ore");
options.Add("filter", "wood");
Console.WriteLine(string.Join(", ", options.GetValues("filter")!));
```

## Temas relacionados

- [Microsoft Learn · System.Collections.Specialized](https://learn.microsoft.com/dotnet/api/system.collections.specialized?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.specialized?view=net-10.0`
