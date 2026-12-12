[Українська](CSharp-Using-System-Data-OleDb) · [Русский](RU-CSharp-Using-System-Data-OleDb) · [English](EN-CSharp-Using-System-Data-OleDb) · [Deutsch](DE-CSharp-Using-System-Data-OleDb) · [Français](FR-CSharp-Using-System-Data-OleDb) · [Italiano](IT-CSharp-Using-System-Data-OleDb) · [Español](ES-CSharp-Using-System-Data-OleDb) · [繁體中文](ZH-TW-CSharp-Using-System-Data-OleDb) · [日本語](JA-CSharp-Using-System-Data-OleDb) · [한국어](KO-CSharp-Using-System-Data-OleDb)

# `using System.Data.OleDb;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Tipos ADO.NET para proveedores OLE DB existentes en Windows.

Tipo representativo `OleDbType`.

## Cuándo usarlo

Selecciona el tipo de columna OLE DB en una herramienta que lee una base Access local. Agrega el proveedor.

## Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Data.OleDb;`
- Ensamblados `System.Data.OleDb.dll`
- El ensamblado reenvía tipos a otra DLL `System.Data.OleDb.dll`, `System.Security.Permissions.dll`

## Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Data.OleDb;

System.Console.WriteLine(typeof(OleDbType).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Data.OleDb;

OleDbType quantity = OleDbType.Integer;
Console.WriteLine(quantity);
```

## Temas relacionados

- [Microsoft Learn · System.Data.OleDb](https://learn.microsoft.com/dotnet/api/system.data.oledb?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.oledb?view=dotnet-plat-ext-10.0`
