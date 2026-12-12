[Українська](CSharp-Using-System-Threading-Tasks) · [Русский](RU-CSharp-Using-System-Threading-Tasks) · [English](EN-CSharp-Using-System-Threading-Tasks) · [Deutsch](DE-CSharp-Using-System-Threading-Tasks) · [Français](FR-CSharp-Using-System-Threading-Tasks) · [Italiano](IT-CSharp-Using-System-Threading-Tasks) · [Español](ES-CSharp-Using-System-Threading-Tasks) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Tasks) · [日本語](JA-CSharp-Using-System-Threading-Tasks) · [한국어](KO-CSharp-Using-System-Threading-Tasks)

# `using System.Threading.Tasks;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Rappresenta il lavoro asincrono e supporta l’annullamento e le operazioni concorrenti.

Tipo rappresentativo `Task`.

## Quando usarlo

Usa `Task.WhenAll` se operazioni asincrone indipendenti sono già partite e il passo successivo richiede tutti i risultati.

## Disponibilità nel motore

- Importato automaticamente in .csx `using System.Threading.Tasks;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`, `System.Threading.Tasks.Parallel.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Threading.Tasks.Parallel.dll`

## Esempio breve · .cs

```csharp
using System.Threading.Tasks;

System.Console.WriteLine(typeof(Task).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Threading.Tasks;
using System;
using System.Linq;

int[] data = await Task.WhenAll(Task.FromResult(2), Task.FromResult(3));
Console.WriteLine(data.Sum());
```

## Argomenti correlati

- [Microsoft Learn · System.Threading.Tasks](https://learn.microsoft.com/dotnet/api/system.threading.tasks?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
