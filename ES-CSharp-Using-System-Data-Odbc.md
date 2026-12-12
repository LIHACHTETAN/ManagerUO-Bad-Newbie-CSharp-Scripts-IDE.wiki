[Українська](CSharp-Using-System-Data-Odbc) · [Русский](RU-CSharp-Using-System-Data-Odbc) · [English](EN-CSharp-Using-System-Data-Odbc) · [Deutsch](DE-CSharp-Using-System-Data-Odbc) · [Français](FR-CSharp-Using-System-Data-Odbc) · [Italiano](IT-CSharp-Using-System-Data-Odbc) · [Español](ES-CSharp-Using-System-Data-Odbc) · [繁體中文](ZH-TW-CSharp-Using-System-Data-Odbc) · [日本語](JA-CSharp-Using-System-Data-Odbc) · [한국어](KO-CSharp-Using-System-Data-Odbc)

# `using System.Data.Odbc;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Proveedor ADO.NET para orígenes de datos configurados mediante ODBC.

Tipo representativo `OdbcParameter`.

## Cuándo usarlo

Crea un parámetro con tipo en una aplicación con el paquete ODBC y un controlador compatible.

## Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Data.Odbc;`
- Ensamblados `System.Data.Odbc.dll`
- El ensamblado reenvía tipos a otra DLL `System.Data.Odbc.dll`, `System.Security.Permissions.dll`

## Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Data.Odbc;

System.Console.WriteLine(typeof(OdbcParameter).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Data.Odbc;

var quantity = new OdbcParameter("quantity", OdbcType.Int) { Value = 42 };
Console.WriteLine(quantity.OdbcType);
```

## Temas relacionados

- [Microsoft Learn · System.Data.Odbc](https://learn.microsoft.com/dotnet/api/system.data.odbc?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.odbc?view=dotnet-plat-ext-10.0`
