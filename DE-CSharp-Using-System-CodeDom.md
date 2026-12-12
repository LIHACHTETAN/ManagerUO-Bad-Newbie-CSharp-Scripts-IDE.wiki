[Українська](CSharp-Using-System-CodeDom) · [Русский](RU-CSharp-Using-System-CodeDom) · [English](EN-CSharp-Using-System-CodeDom) · [Deutsch](DE-CSharp-Using-System-CodeDom) · [Français](FR-CSharp-Using-System-CodeDom) · [Italiano](IT-CSharp-Using-System-CodeDom) · [Español](ES-CSharp-Using-System-CodeDom) · [繁體中文](ZH-TW-CSharp-Using-System-CodeDom) · [日本語](JA-CSharp-Using-System-CodeDom) · [한국어](KO-CSharp-Using-System-CodeDom)

# `using System.CodeDom;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Typen, die Quellcode als Objektbaum darstellen.

Beispieltyp `CodeTypeDeclaration`.

## Wann verwenden

Beschreibe eine Klasse und ihre Member, bevor eine bestehende CodeDOM-Pipeline daraus Quelltext rendert. Benötigt System.CodeDom.

## Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.CodeDom;`
- Assemblys `System.CodeDom.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.CodeDom.dll`

## Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.CodeDom;

System.Console.WriteLine(typeof(CodeTypeDeclaration).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.CodeDom;

var model = new CodeTypeDeclaration("LootSummary");
model.Members.Add(new CodeMemberField(typeof(int), "Count"));
Console.WriteLine(model.Members.Count);
```

## Verwandte Themen

- [Microsoft Learn · System.CodeDom](https://learn.microsoft.com/dotnet/api/system.codedom?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.codedom?view=dotnet-plat-ext-10.0`
