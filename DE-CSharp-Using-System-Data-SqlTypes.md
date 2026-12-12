[Українська](CSharp-Using-System-Data-SqlTypes) · [Русский](RU-CSharp-Using-System-Data-SqlTypes) · [English](EN-CSharp-Using-System-Data-SqlTypes) · [Deutsch](DE-CSharp-Using-System-Data-SqlTypes) · [Français](FR-CSharp-Using-System-Data-SqlTypes) · [Italiano](IT-CSharp-Using-System-Data-SqlTypes) · [Español](ES-CSharp-Using-System-Data-SqlTypes) · [繁體中文](ZH-TW-CSharp-Using-System-Data-SqlTypes) · [日本語](JA-CSharp-Using-System-Data-SqlTypes) · [한국어](KO-CSharp-Using-System-Data-SqlTypes)

# `using System.Data.SqlTypes;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

SQL-kompatible Skalartypen wie nullfähige Ganz- und Dezimalzahlen.

Beispieltyp `SqlInt32`.

## Wann verwenden

Unterscheide bei der Verarbeitung von Datenbankergebnissen SQL NULL und numerische Null.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Data.SqlTypes;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Data.Common.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Data.Common.dll`, `System.Data.SqlClient.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Data.SqlTypes;

System.Console.WriteLine(typeof(SqlInt32).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Data.SqlTypes;

SqlInt32 quantity = SqlInt32.Null;
Console.WriteLine(quantity.IsNull ? "Missing" : quantity.Value.ToString());
```

## Verwandte Themen

- [Microsoft Learn · System.Data.SqlTypes](https://learn.microsoft.com/dotnet/api/system.data.sqltypes?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqltypes?view=net-10.0`
