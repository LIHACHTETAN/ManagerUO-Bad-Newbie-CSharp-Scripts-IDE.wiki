[Українська](CSharp-Using-System-IO-Pipes) · [Русский](RU-CSharp-Using-System-IO-Pipes) · [English](EN-CSharp-Using-System-IO-Pipes) · [Deutsch](DE-CSharp-Using-System-IO-Pipes) · [Français](FR-CSharp-Using-System-IO-Pipes) · [Italiano](IT-CSharp-Using-System-IO-Pipes) · [Español](ES-CSharp-Using-System-IO-Pipes) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Pipes) · [日本語](JA-CSharp-Using-System-IO-Pipes) · [한국어](KO-CSharp-Using-System-IO-Pipes)

# `using System.IO.Pipes;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Stellt anonyme und benannte Pipes für die lokale Prozesskommunikation bereit.

Beispieltyp `NamedPipeClientStream`.

## Wann verwenden

Nutzen Sie `NamedPipeClientStream`, wenn ein Clientprozess einen lokalen Dienst über einen vereinbarten Pipe-Namen anspricht.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.IO.Pipes;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.IO.Pipes.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.IO.Pipes.AccessControl.dll`, `System.IO.Pipes.dll`

## Kurzes Beispiel · .cs

```csharp
using System.IO.Pipes;

System.Console.WriteLine(typeof(NamedPipeClientStream).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.IO.Pipes;
using System;

using var connection = new NamedPipeClientStream(".", "example-pipe");
Console.WriteLine(connection.IsConnected);
```

## Verwandte Themen

- [Microsoft Learn · System.IO.Pipes](https://learn.microsoft.com/dotnet/api/system.io.pipes?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
