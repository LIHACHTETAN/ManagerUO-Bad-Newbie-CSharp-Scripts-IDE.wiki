[Українська](CSharp-Using-System-Data) · [Русский](RU-CSharp-Using-System-Data) · [English](EN-CSharp-Using-System-Data) · [Deutsch](DE-CSharp-Using-System-Data) · [Français](FR-CSharp-Using-System-Data) · [Italiano](IT-CSharp-Using-System-Data) · [Español](ES-CSharp-Using-System-Data) · [繁體中文](ZH-TW-CSharp-Using-System-Data) · [日本語](JA-CSharp-Using-System-Data) · [한국어](KO-CSharp-Using-System-Data)

# `using System.Data;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Tablas relacionales, conjuntos de datos en memoria y enumeraciones relacionadas.

Tipo representativo `DataTable`.

## Cuándo usarlo

Reúne resultados tabulares mientras se prepara un informe o una exportación.

## Disponibilidad en el motor

- Directiva explícita `using System.Data;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Data.Common.dll`
- El ensamblado reenvía tipos a otra DLL `System.Data.Common.dll`, `System.Data.SqlClient.dll`

## Ejemplo breve · .cs

```csharp
using System.Data;

System.Console.WriteLine(typeof(DataTable).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Data;

using var table = new DataTable("Loot");
table.Columns.Add("Quantity", typeof(int));
table.Rows.Add(42);
Console.WriteLine(table.Rows.Count);
```

## Temas relacionados

- [Microsoft Learn · System.Data](https://learn.microsoft.com/dotnet/api/system.data?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data?view=net-10.0`
