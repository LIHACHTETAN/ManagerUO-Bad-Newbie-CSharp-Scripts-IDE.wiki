[Українська](CSharp-Using-System-Threading-Tasks-Dataflow) · [Русский](RU-CSharp-Using-System-Threading-Tasks-Dataflow) · [English](EN-CSharp-Using-System-Threading-Tasks-Dataflow) · [Deutsch](DE-CSharp-Using-System-Threading-Tasks-Dataflow) · [Français](FR-CSharp-Using-System-Threading-Tasks-Dataflow) · [Italiano](IT-CSharp-Using-System-Threading-Tasks-Dataflow) · [Español](ES-CSharp-Using-System-Threading-Tasks-Dataflow) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Tasks-Dataflow) · [日本語](JA-CSharp-Using-System-Threading-Tasks-Dataflow) · [한국어](KO-CSharp-Using-System-Threading-Tasks-Dataflow)

# `using System.Threading.Tasks.Dataflow;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Collega le fasi di elaborazione asincrona mediante blocchi configurabili.

Tipo rappresentativo `BufferBlock<int>`.

## Quando usarlo

Usa `BufferBlock<T>` fra fasi asincrone quando i messaggi intermedi devono attendere la fase successiva.

## Disponibilità nel motore

- Direttiva esplicita `using System.Threading.Tasks.Dataflow;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Threading.Tasks.Dataflow.dll`

## Esempio breve · .cs

```csharp
using System.Threading.Tasks.Dataflow;

System.Console.WriteLine(typeof(BufferBlock<int>).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Threading.Tasks.Dataflow;
using System;

var buffer = new BufferBlock<int>();
buffer.Post(42);
Console.WriteLine(await buffer.ReceiveAsync());
buffer.Complete();
```

## Argomenti correlati

- [Microsoft Learn · System.Threading.Tasks.Dataflow](https://learn.microsoft.com/dotnet/api/system.threading.tasks.dataflow?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
