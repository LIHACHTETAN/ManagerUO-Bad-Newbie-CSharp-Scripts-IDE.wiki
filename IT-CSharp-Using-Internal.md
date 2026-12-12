[Українська](CSharp-Using-Internal) · [Русский](RU-CSharp-Using-Internal) · [English](EN-CSharp-Using-Internal) · [Deutsch](DE-CSharp-Using-Internal) · [Français](FR-CSharp-Using-Internal) · [Italiano](IT-CSharp-Using-Internal) · [Español](ES-CSharp-Using-Internal) · [繁體中文](ZH-TW-CSharp-Using-Internal) · [日本語](JA-CSharp-Using-Internal) · [한국어](KO-CSharp-Using-Internal)

# `using Internal;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Contiene funzionalità della console interne all’implementazione di CLR.

Tipo rappresentativo `Internal.Console`.

## Quando usarlo

Controlla l’assembly che dichiara `Internal.Console` quando analizzi le dipendenze del CLR. Per l’output dell’applicazione usa `System.Console`.

## Disponibilità nel motore

- Direttiva esplicita `using Internal;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`

## Esempio breve · .cs

```csharp
using Internal;

System.Console.WriteLine(typeof(Internal.Console).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using Internal;
using System;

System.Console.WriteLine(typeof(Internal.Console).Assembly.GetName().Name);
```

## Argomenti correlati

- [Microsoft Learn · .NET 10](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
