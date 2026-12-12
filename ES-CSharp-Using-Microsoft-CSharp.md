[Українська](CSharp-Using-Microsoft-CSharp) · [Русский](RU-CSharp-Using-Microsoft-CSharp) · [English](EN-CSharp-Using-Microsoft-CSharp) · [Deutsch](DE-CSharp-Using-Microsoft-CSharp) · [Français](FR-CSharp-Using-Microsoft-CSharp) · [Italiano](IT-CSharp-Using-Microsoft-CSharp) · [Español](ES-CSharp-Using-Microsoft-CSharp) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-CSharp) · [日本語](JA-CSharp-Using-Microsoft-CSharp) · [한국어](KO-CSharp-Using-Microsoft-CSharp)

# `using Microsoft.CSharp;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Proveedor C# para generadores CodeDOM antiguos.

Tipo representativo `CSharpCodeProvider`.

## Cuándo usarlo

Úsalo al mantener una canalización CodeDOM con el paquete System.CodeDom. FileExtension se puede consultar directamente.

## Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using Microsoft.CSharp;`
- Ensamblados `System.CodeDom.dll`
- El ensamblado reenvía tipos a otra DLL `System.CodeDom.dll`

## Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using Microsoft.CSharp;

System.Console.WriteLine(typeof(CSharpCodeProvider).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.CSharp;

using var provider = new CSharpCodeProvider();
Console.WriteLine(provider.FileExtension);
```

## Temas relacionados

- [Microsoft Learn · Microsoft.CSharp](https://learn.microsoft.com/dotnet/api/microsoft.csharp?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.csharp?view=dotnet-plat-ext-10.0`
