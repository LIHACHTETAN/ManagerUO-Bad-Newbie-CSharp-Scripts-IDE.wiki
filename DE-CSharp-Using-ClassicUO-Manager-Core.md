[Українська](CSharp-Using-ClassicUO-Manager-Core) · [Русский](RU-CSharp-Using-ClassicUO-Manager-Core) · [English](EN-CSharp-Using-ClassicUO-Manager-Core) · [Deutsch](DE-CSharp-Using-ClassicUO-Manager-Core) · [Français](FR-CSharp-Using-ClassicUO-Manager-Core) · [Italiano](IT-CSharp-Using-ClassicUO-Manager-Core) · [Español](ES-CSharp-Using-ClassicUO-Manager-Core) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Manager-Core) · [日本語](JA-CSharp-Using-ClassicUO-Manager-Core) · [한국어](KO-CSharp-Using-ClassicUO-Manager-Core)

# `using ClassicUO.Manager.Core;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Datenmodelle und Dienste für Profile, Sitzungen und Managerdiagnose.

Beispieltyp `ManagerBuildInfo`.

## Wann verwenden

Lies die veröffentlichte Manager-Version in einem Integrationsbericht.

## Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Manager.Core;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Manager.Core.dll`

## Kurzes Beispiel · .cs

```csharp
using ClassicUO.Manager.Core;

System.Console.WriteLine(typeof(ManagerBuildInfo).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Manager.Core;

Console.WriteLine(ManagerBuildInfo.DisplayVersion);
```

## Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
