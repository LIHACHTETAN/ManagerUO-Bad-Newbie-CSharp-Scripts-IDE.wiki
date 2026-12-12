[Українська](CSharp-Using-System-Data) · [Русский](RU-CSharp-Using-System-Data) · [English](EN-CSharp-Using-System-Data) · [Deutsch](DE-CSharp-Using-System-Data) · [Français](FR-CSharp-Using-System-Data) · [Italiano](IT-CSharp-Using-System-Data) · [Español](ES-CSharp-Using-System-Data) · [繁體中文](ZH-TW-CSharp-Using-System-Data) · [日本語](JA-CSharp-Using-System-Data) · [한국어](KO-CSharp-Using-System-Data)

# `using System.Data;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Relationale Tabellen und Datasets im Arbeitsspeicher sowie Datenenumerationen.

Beispieltyp `DataTable`.

## Wann verwenden

Sammle tabellarische Ergebnisse, während ein Werkzeug einen Bericht oder Export vorbereitet.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Data;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Data.Common.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Data.Common.dll`, `System.Data.SqlClient.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Data;

System.Console.WriteLine(typeof(DataTable).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Data;

using var table = new DataTable("Loot");
table.Columns.Add("Quantity", typeof(int));
table.Rows.Add(42);
Console.WriteLine(table.Rows.Count);
```

## Verwandte Themen

- [Microsoft Learn · System.Data](https://learn.microsoft.com/dotnet/api/system.data?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data?view=net-10.0`
