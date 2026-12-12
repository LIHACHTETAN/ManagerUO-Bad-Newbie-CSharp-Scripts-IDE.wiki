[Українська](CSharp-Using-System-Threading-Tasks-Sources) · [Русский](RU-CSharp-Using-System-Threading-Tasks-Sources) · [English](EN-CSharp-Using-System-Threading-Tasks-Sources) · [Deutsch](DE-CSharp-Using-System-Threading-Tasks-Sources) · [Français](FR-CSharp-Using-System-Threading-Tasks-Sources) · [Italiano](IT-CSharp-Using-System-Threading-Tasks-Sources) · [Español](ES-CSharp-Using-System-Threading-Tasks-Sources) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Tasks-Sources) · [日本語](JA-CSharp-Using-System-Threading-Tasks-Sources) · [한국어](KO-CSharp-Using-System-Threading-Tasks-Sources)

# `using System.Threading.Tasks.Sources;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Contiene sorgenti di basso livello per fornire e pianificare i risultati di ValueTask.

Tipo rappresentativo `ManualResetValueTaskSourceCore<int>`.

## Quando usarlo

In una sorgente `ValueTask` riutilizzabile, inserisci `Version` nel token e chiama `Reset` dopo la lettura del risultato.

## Disponibilità nel motore

- Direttiva esplicita `using System.Threading.Tasks.Sources;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Esempio breve · .cs

```csharp
using System.Threading.Tasks.Sources;

System.Console.WriteLine(typeof(ManualResetValueTaskSourceCore<int>).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Threading.Tasks.Sources;
using System;

var source = new ManualResetValueTaskSourceCore<int>();
short token = source.Version;
source.SetResult(42);
Console.WriteLine(source.GetResult(token));
```

## Argomenti correlati

- [Microsoft Learn · System.Threading.Tasks.Sources](https://learn.microsoft.com/dotnet/api/system.threading.tasks.sources?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
