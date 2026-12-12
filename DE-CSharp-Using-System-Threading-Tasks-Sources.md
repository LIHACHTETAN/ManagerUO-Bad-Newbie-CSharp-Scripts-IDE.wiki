[Українська](CSharp-Using-System-Threading-Tasks-Sources) · [Русский](RU-CSharp-Using-System-Threading-Tasks-Sources) · [English](EN-CSharp-Using-System-Threading-Tasks-Sources) · [Deutsch](DE-CSharp-Using-System-Threading-Tasks-Sources) · [Français](FR-CSharp-Using-System-Threading-Tasks-Sources) · [Italiano](IT-CSharp-Using-System-Threading-Tasks-Sources) · [Español](ES-CSharp-Using-System-Threading-Tasks-Sources) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Tasks-Sources) · [日本語](JA-CSharp-Using-System-Threading-Tasks-Sources) · [한국어](KO-CSharp-Using-System-Threading-Tasks-Sources)

# `using System.Threading.Tasks.Sources;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Enthält systemnahe Quellen für die Bereitstellung und Planung von ValueTask-Ergebnissen.

Beispieltyp `ManualResetValueTaskSourceCore<int>`.

## Wann verwenden

Führen Sie in einer wiederverwendbaren `ValueTask`-Quelle `Version` im Token mit und rufen Sie nach dem Lesen des Ergebnisses `Reset` auf.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Threading.Tasks.Sources;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Threading.Tasks.Sources;

System.Console.WriteLine(typeof(ManualResetValueTaskSourceCore<int>).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Threading.Tasks.Sources;
using System;

var source = new ManualResetValueTaskSourceCore<int>();
short token = source.Version;
source.SetResult(42);
Console.WriteLine(source.GetResult(token));
```

## Verwandte Themen

- [Microsoft Learn · System.Threading.Tasks.Sources](https://learn.microsoft.com/dotnet/api/system.threading.tasks.sources?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
