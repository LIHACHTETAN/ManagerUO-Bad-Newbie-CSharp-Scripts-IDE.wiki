[Українська](CSharp-Using-System-Threading-Channels) · [Русский](RU-CSharp-Using-System-Threading-Channels) · [English](EN-CSharp-Using-System-Threading-Channels) · [Deutsch](DE-CSharp-Using-System-Threading-Channels) · [Français](FR-CSharp-Using-System-Threading-Channels) · [Italiano](IT-CSharp-Using-System-Threading-Channels) · [Español](ES-CSharp-Using-System-Threading-Channels) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Channels) · [日本語](JA-CSharp-Using-System-Threading-Channels) · [한국어](KO-CSharp-Using-System-Threading-Channels)

# `using System.Threading.Channels;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Stellt asynchrone Producer-Consumer-Warteschlangen mit oder ohne Kapazitätsgrenze bereit.

Beispieltyp `Channel`.

## Wann verwenden

Verwenden Sie `Channel.CreateBounded`, wenn Erzeuger schneller als Verbraucher sind und wartende Elemente im Speicher begrenzt werden sollen.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Threading.Channels;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Threading.Channels.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Threading.Channels;

System.Console.WriteLine(typeof(Channel).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Threading.Channels;
using System;

var queue = Channel.CreateBounded<int>(2);
await queue.Writer.WriteAsync(42);
queue.Writer.Complete();
Console.WriteLine(await queue.Reader.ReadAsync());
```

## Verwandte Themen

- [Microsoft Learn · System.Threading.Channels](https://learn.microsoft.com/dotnet/api/system.threading.channels?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
