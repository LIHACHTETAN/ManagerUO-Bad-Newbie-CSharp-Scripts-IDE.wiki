[Українська](CSharp-Using-System-Configuration-Provider) · [Русский](RU-CSharp-Using-System-Configuration-Provider) · [English](EN-CSharp-Using-System-Configuration-Provider) · [Deutsch](DE-CSharp-Using-System-Configuration-Provider) · [Français](FR-CSharp-Using-System-Configuration-Provider) · [Italiano](IT-CSharp-Using-System-Configuration-Provider) · [Español](ES-CSharp-Using-System-Configuration-Provider) · [繁體中文](ZH-TW-CSharp-Using-System-Configuration-Provider) · [日本語](JA-CSharp-Using-System-Configuration-Provider) · [한국어](KO-CSharp-Using-System-Configuration-Provider)

# `using System.Configuration.Provider;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Tipos heredados para ampliar registros de proveedores de configuración.

Tipo representativo `ProviderCollection`.

## Cuándo usarlo

Crea un registro de proveedores con nombre al mantener una aplicación .NET existente.

## Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Configuration.Provider;`
- Ensamblados `System.Configuration.ConfigurationManager.dll`
- El ensamblado reenvía tipos a otra DLL `System.Configuration.ConfigurationManager.dll`

## Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Configuration.Provider;

System.Console.WriteLine(typeof(ProviderCollection).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Configuration.Provider;

var entries = new ProviderCollection();
Console.WriteLine(entries.Count);
```

## Temas relacionados

- [Microsoft Learn · System.Configuration.Provider](https://learn.microsoft.com/dotnet/api/system.configuration.provider?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.provider?view=dotnet-plat-ext-10.0`
