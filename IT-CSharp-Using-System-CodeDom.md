[Українська](CSharp-Using-System-CodeDom) · [Русский](RU-CSharp-Using-System-CodeDom) · [English](EN-CSharp-Using-System-CodeDom) · [Deutsch](DE-CSharp-Using-System-CodeDom) · [Français](FR-CSharp-Using-System-CodeDom) · [Italiano](IT-CSharp-Using-System-CodeDom) · [Español](ES-CSharp-Using-System-CodeDom) · [繁體中文](ZH-TW-CSharp-Using-System-CodeDom) · [日本語](JA-CSharp-Using-System-CodeDom) · [한국어](KO-CSharp-Using-System-CodeDom)

# `using System.CodeDom;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Tipi per rappresentare codice come albero di oggetti.

Tipo rappresentativo `CodeTypeDeclaration`.

## Quando usarlo

Descrivi una classe e i suoi membri prima di generare il sorgente in una pipeline CodeDOM esistente. Richiede System.CodeDom.

## Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.CodeDom;`
- Assembly `System.CodeDom.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.CodeDom.dll`

## Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.CodeDom;

System.Console.WriteLine(typeof(CodeTypeDeclaration).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.CodeDom;

var model = new CodeTypeDeclaration("LootSummary");
model.Members.Add(new CodeMemberField(typeof(int), "Count"));
Console.WriteLine(model.Members.Count);
```

## Argomenti correlati

- [Microsoft Learn · System.CodeDom](https://learn.microsoft.com/dotnet/api/system.codedom?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.codedom?view=dotnet-plat-ext-10.0`
