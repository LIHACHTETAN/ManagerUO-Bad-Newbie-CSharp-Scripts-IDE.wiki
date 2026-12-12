[Українська](CSharp-Using-ClassicUO-SessionHost) · [Русский](RU-CSharp-Using-ClassicUO-SessionHost) · [English](EN-CSharp-Using-ClassicUO-SessionHost) · [Deutsch](DE-CSharp-Using-ClassicUO-SessionHost) · [Français](FR-CSharp-Using-ClassicUO-SessionHost) · [Italiano](IT-CSharp-Using-ClassicUO-SessionHost) · [Español](ES-CSharp-Using-ClassicUO-SessionHost) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-SessionHost) · [日本語](JA-CSharp-Using-ClassicUO-SessionHost) · [한국어](KO-CSharp-Using-ClassicUO-SessionHost)

# `using ClassicUO.SessionHost;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Tipi di ingresso pubblici degli strumenti di sessione nell’host.

Tipo rappresentativo `SessionTools`.

## Quando usarlo

Identifica l’assembly del processo che fornisce SessionTools.

## Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.SessionHost;`
- Sessione in background, Editor offline
- Assembly `ClassicUO.SessionHost.dll`

## Esempio breve · .cs

```csharp
using ClassicUO.SessionHost;

System.Console.WriteLine(typeof(SessionTools).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.SessionHost;

Console.WriteLine(typeof(SessionTools).Assembly.GetName().Name);
```

## Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
