[Українська](CSharp-Using-CUO_API) · [Русский](RU-CSharp-Using-CUO_API) · [English](EN-CSharp-Using-CUO_API) · [Deutsch](DE-CSharp-Using-CUO_API) · [Français](FR-CSharp-Using-CUO_API) · [Italiano](IT-CSharp-Using-CUO_API) · [Español](ES-CSharp-Using-CUO_API) · [繁體中文](ZH-TW-CSharp-Using-CUO_API) · [日本語](JA-CSharp-Using-CUO_API) · [한국어](KO-CSharp-Using-CUO_API)

# `using CUO_API;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Definiert systemnahe Plugin-Rückrufe und Datentypen für die Interoperabilität im Clientadapter.

Beispieltyp `OnCastSpell`.

## Wann verwenden

Prüfe die Signatur von `OnCastSpell`, wenn der Zauber-Callback eines Plugins zur Clientversion passen muss.

## Verfügbarkeit in der Engine

- Explizite Direktive `using CUO_API;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `cuoapi.dll`

## Kurzes Beispiel · .cs

```csharp
using CUO_API;

System.Console.WriteLine(typeof(OnCastSpell).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using CUO_API;
using System;

var signature = typeof(OnCastSpell).GetMethod("Invoke");
Console.WriteLine(signature?.GetParameters().Length);
```

## Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
