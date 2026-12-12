[Українська](CSharp-Using-System-IO-Pipelines) · [Русский](RU-CSharp-Using-System-IO-Pipelines) · [English](EN-CSharp-Using-System-IO-Pipelines) · [Deutsch](DE-CSharp-Using-System-IO-Pipelines) · [Français](FR-CSharp-Using-System-IO-Pipelines) · [Italiano](IT-CSharp-Using-System-IO-Pipelines) · [Español](ES-CSharp-Using-System-IO-Pipelines) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Pipelines) · [日本語](JA-CSharp-Using-System-IO-Pipelines) · [한국어](KO-CSharp-Using-System-IO-Pipelines)

# `using System.IO.Pipelines;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Verbindet die Erzeuger und Verbraucher gepufferter Bytesequenzen.

Beispieltyp `Pipe`.

## Wann verwenden

Setzen Sie `Pipe` ein, wenn eine Komponente Bytes blockweise erzeugt und eine andere sie schrittweise verarbeitet, und markieren Sie verbrauchte Bytes mit `AdvanceTo`.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.IO.Pipelines;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.IO.Pipelines.dll`

## Kurzes Beispiel · .cs

```csharp
using System.IO.Pipelines;

System.Console.WriteLine(typeof(Pipe).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.IO.Pipelines;
using System;

var pipe = new Pipe();
await pipe.Writer.WriteAsync(new byte[] { 1, 2 });
pipe.Writer.Complete();
var result = await pipe.Reader.ReadAsync();
Console.WriteLine(result.Buffer.Length);
pipe.Reader.AdvanceTo(result.Buffer.End);
pipe.Reader.Complete();
```

## Verwandte Themen

- [Microsoft Learn · System.IO.Pipelines](https://learn.microsoft.com/dotnet/api/system.io.pipelines?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
