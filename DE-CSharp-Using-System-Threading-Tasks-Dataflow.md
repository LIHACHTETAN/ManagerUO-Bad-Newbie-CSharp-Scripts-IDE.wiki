[Українська](CSharp-Using-System-Threading-Tasks-Dataflow) · [Русский](RU-CSharp-Using-System-Threading-Tasks-Dataflow) · [English](EN-CSharp-Using-System-Threading-Tasks-Dataflow) · [Deutsch](DE-CSharp-Using-System-Threading-Tasks-Dataflow) · [Français](FR-CSharp-Using-System-Threading-Tasks-Dataflow) · [Italiano](IT-CSharp-Using-System-Threading-Tasks-Dataflow) · [Español](ES-CSharp-Using-System-Threading-Tasks-Dataflow) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Tasks-Dataflow) · [日本語](JA-CSharp-Using-System-Threading-Tasks-Dataflow) · [한국어](KO-CSharp-Using-System-Threading-Tasks-Dataflow)

# `using System.Threading.Tasks.Dataflow;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Verknüpft asynchrone Verarbeitungsschritte über konfigurierbare Blöcke.

Beispieltyp `BufferBlock<int>`.

## Wann verwenden

Verwenden Sie `BufferBlock<T>`, wenn Nachrichten zwischen asynchronen Verarbeitungsschritten warten können müssen.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Threading.Tasks.Dataflow;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Threading.Tasks.Dataflow.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Threading.Tasks.Dataflow;

System.Console.WriteLine(typeof(BufferBlock<int>).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Threading.Tasks.Dataflow;
using System;

var buffer = new BufferBlock<int>();
buffer.Post(42);
Console.WriteLine(await buffer.ReceiveAsync());
buffer.Complete();
```

## Verwandte Themen

- [Microsoft Learn · System.Threading.Tasks.Dataflow](https://learn.microsoft.com/dotnet/api/system.threading.tasks.dataflow?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
