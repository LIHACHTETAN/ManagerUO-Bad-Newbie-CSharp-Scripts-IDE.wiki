[Українська](CSharp-Using-System-Data-SqlTypes) · [Русский](RU-CSharp-Using-System-Data-SqlTypes) · [English](EN-CSharp-Using-System-Data-SqlTypes) · [Deutsch](DE-CSharp-Using-System-Data-SqlTypes) · [Français](FR-CSharp-Using-System-Data-SqlTypes) · [Italiano](IT-CSharp-Using-System-Data-SqlTypes) · [Español](ES-CSharp-Using-System-Data-SqlTypes) · [繁體中文](ZH-TW-CSharp-Using-System-Data-SqlTypes) · [日本語](JA-CSharp-Using-System-Data-SqlTypes) · [한국어](KO-CSharp-Using-System-Data-SqlTypes)

# `using System.Data.SqlTypes;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Tipos escalares compatibles con SQL, como enteros y decimales que admiten nulos.

Tipo representativo `SqlInt32`.

## Cuándo usarlo

Distingue SQL NULL del cero numérico al procesar resultados de una base de datos.

## Disponibilidad en el motor

- Directiva explícita `using System.Data.SqlTypes;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Data.Common.dll`
- El ensamblado reenvía tipos a otra DLL `System.Data.Common.dll`, `System.Data.SqlClient.dll`

## Ejemplo breve · .cs

```csharp
using System.Data.SqlTypes;

System.Console.WriteLine(typeof(SqlInt32).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Data.SqlTypes;

SqlInt32 quantity = SqlInt32.Null;
Console.WriteLine(quantity.IsNull ? "Missing" : quantity.Value.ToString());
```

## Temas relacionados

- [Microsoft Learn · System.Data.SqlTypes](https://learn.microsoft.com/dotnet/api/system.data.sqltypes?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqltypes?view=net-10.0`
