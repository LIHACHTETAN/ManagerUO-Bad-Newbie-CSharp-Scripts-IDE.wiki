[Українська](CSharp-Using-System-Text-Unicode) · [Русский](RU-CSharp-Using-System-Text-Unicode) · [English](EN-CSharp-Using-System-Text-Unicode) · [Deutsch](DE-CSharp-Using-System-Text-Unicode) · [Français](FR-CSharp-Using-System-Text-Unicode) · [Italiano](IT-CSharp-Using-System-Text-Unicode) · [Español](ES-CSharp-Using-System-Text-Unicode) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Unicode) · [日本語](JA-CSharp-Using-System-Text-Unicode) · [한국어](KO-CSharp-Using-System-Text-Unicode)

# `using System.Text.Unicode;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Definisce i blocchi Unicode e le funzioni per elaborare direttamente il testo UTF-8.

Tipo rappresentativo `UnicodeRanges`.

## Quando usarlo

Usa `UnicodeRanges` per consentire un intervallo specifico nel codificatore, ad esempio il latino di base.

## Disponibilità nel motore

- Direttiva esplicita `using System.Text.Unicode;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`, `System.Text.Encodings.Web.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`

## Esempio breve · .cs

```csharp
using System.Text.Unicode;

System.Console.WriteLine(typeof(UnicodeRanges).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Text.Unicode;
using System;

Console.WriteLine(UnicodeRanges.BasicLatin.Length);
```

## Argomenti correlati

- [Microsoft Learn · System.Text.Unicode](https://learn.microsoft.com/dotnet/api/system.text.unicode?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
