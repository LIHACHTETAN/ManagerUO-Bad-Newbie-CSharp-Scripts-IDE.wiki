[Українська](CSharp-Using-ClassicUO) · [Русский](RU-CSharp-Using-ClassicUO) · [English](EN-CSharp-Using-ClassicUO) · [Deutsch](DE-CSharp-Using-ClassicUO) · [Français](FR-CSharp-Using-ClassicUO) · [Italiano](IT-CSharp-Using-ClassicUO) · [Español](ES-CSharp-Using-ClassicUO) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO) · [日本語](JA-CSharp-Using-ClassicUO) · [한국어](KO-CSharp-Using-ClassicUO)

# `using ClassicUO;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Basistypen zur Einbindung des grafischen Clients in seinen Host.

Beispieltyp `HostBindings`.

## Wann verwenden

Identifiziere den Clientadapter eines Builds mit HostBindings.

## Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `cuo.dll`

## Kurzes Beispiel · .cs

```csharp
using ClassicUO;

System.Console.WriteLine(typeof(HostBindings).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO;

Console.WriteLine(typeof(HostBindings).Assembly.GetName().Name);
```

## Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
