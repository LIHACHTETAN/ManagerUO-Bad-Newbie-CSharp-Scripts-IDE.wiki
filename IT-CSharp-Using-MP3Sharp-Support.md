[Українська](CSharp-Using-MP3Sharp-Support) · [Русский](RU-CSharp-Using-MP3Sharp-Support) · [English](EN-CSharp-Using-MP3Sharp-Support) · [Deutsch](DE-CSharp-Using-MP3Sharp-Support) · [Français](FR-CSharp-Using-MP3Sharp-Support) · [Italiano](IT-CSharp-Using-MP3Sharp-Support) · [Español](ES-CSharp-Using-MP3Sharp-Support) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Support) · [日本語](JA-CSharp-Using-MP3Sharp-Support) · [한국어](KO-CSharp-Using-MP3Sharp-Support)

# `using MP3Sharp.Support;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Contiene funzioni di compatibilità usate dall’implementazione del decoder MP3.

Tipo rappresentativo `SupportClass`.

## Quando usarlo

Consulta `SupportClass` durante la manutenzione di codice MP3 portato che usa ancora i suoi metodi di compatibilità.

## Disponibilità nel motore

- Direttiva esplicita `using MP3Sharp.Support;`
- Client grafico, Sessione in background, Editor offline
- Assembly `MP3Sharp.dll`

## Esempio breve · .cs

```csharp
using MP3Sharp.Support;

System.Console.WriteLine(typeof(SupportClass).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using MP3Sharp.Support;
using System;

Console.WriteLine(typeof(SupportClass).Assembly.GetName().Name);
```

## Argomenti correlati

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
