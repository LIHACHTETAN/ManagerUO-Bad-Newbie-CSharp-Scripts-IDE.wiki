[Українська](CSharp-Using-System-Configuration-Internal) · [Русский](RU-CSharp-Using-System-Configuration-Internal) · [English](EN-CSharp-Using-System-Configuration-Internal) · [Deutsch](DE-CSharp-Using-System-Configuration-Internal) · [Français](FR-CSharp-Using-System-Configuration-Internal) · [Italiano](IT-CSharp-Using-System-Configuration-Internal) · [Español](ES-CSharp-Using-System-Configuration-Internal) · [繁體中文](ZH-TW-CSharp-Using-System-Configuration-Internal) · [日本語](JA-CSharp-Using-System-Configuration-Internal) · [한국어](KO-CSharp-Using-System-Configuration-Internal)

# `using System.Configuration.Internal;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Contratos para integrar hosts con System.Configuration.

Tipo representativo `IConfigErrorInfo`.

## Cuándo usarlo

Identifica por tipo la interfaz de información de errores de un host de configuración heredado.

## Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Configuration.Internal;`
- Ensamblados `System.Configuration.ConfigurationManager.dll`
- El ensamblado reenvía tipos a otra DLL `System.Configuration.ConfigurationManager.dll`

## Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Configuration.Internal;

System.Console.WriteLine(typeof(IConfigErrorInfo).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Configuration.Internal;

Console.WriteLine(typeof(IConfigErrorInfo).IsInterface);
```

## Temas relacionados

- [Microsoft Learn · System.Configuration.Internal](https://learn.microsoft.com/dotnet/api/system.configuration.internal?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.internal?view=dotnet-plat-ext-10.0`
