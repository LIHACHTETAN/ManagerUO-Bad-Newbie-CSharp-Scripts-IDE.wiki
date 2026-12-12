[Українська](CSharp-Using-Internal) · [Русский](RU-CSharp-Using-Internal) · [English](EN-CSharp-Using-Internal) · [Deutsch](DE-CSharp-Using-Internal) · [Français](FR-CSharp-Using-Internal) · [Italiano](IT-CSharp-Using-Internal) · [Español](ES-CSharp-Using-Internal) · [繁體中文](ZH-TW-CSharp-Using-Internal) · [日本語](JA-CSharp-Using-Internal) · [한국어](KO-CSharp-Using-Internal)

# `using Internal;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Contiene funciones de consola internas de la implementación de CLR.

Tipo representativo `Internal.Console`.

## Cuándo usarlo

Comprueba qué ensamblado declara `Internal.Console` al investigar dependencias del CLR. Para escribir en la consola de la aplicación usa `System.Console`.

## Disponibilidad en el motor

- Directiva explícita `using Internal;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`

## Ejemplo breve · .cs

```csharp
using Internal;

System.Console.WriteLine(typeof(Internal.Console).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using Internal;
using System;

System.Console.WriteLine(typeof(Internal.Console).Assembly.GetName().Name);
```

## Temas relacionados

- [Microsoft Learn · .NET 10](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
