[Українська](CSharp-Using-System-Text-Json) · [Русский](RU-CSharp-Using-System-Text-Json) · [English](EN-CSharp-Using-System-Text-Json) · [Deutsch](DE-CSharp-Using-System-Text-Json) · [Français](FR-CSharp-Using-System-Text-Json) · [Italiano](IT-CSharp-Using-System-Text-Json) · [Español](ES-CSharp-Using-System-Text-Json) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json) · [日本語](JA-CSharp-Using-System-Text-Json) · [한국어](KO-CSharp-Using-System-Text-Json)

# `using System.Text.Json;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Legge JSON strutturato e serializza oggetti .NET comuni.

Tipo rappresentativo `JsonDocument`.

## Quando usarlo

Usa `JsonDocument` per leggere alcune proprietà JSON e rilascialo dopo l’ispezione.

## Disponibilità nel motore

- Direttiva esplicita `using System.Text.Json;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Text.Json.dll`

## Esempio breve · .cs

```csharp
using System.Text.Json;

System.Console.WriteLine(typeof(JsonDocument).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Text.Json;
using System;

using var json = JsonDocument.Parse("""{"count":3}""");
Console.WriteLine(json.RootElement.GetProperty("count").GetInt32());
```

## Argomenti correlati

- [Microsoft Learn · System.Text.Json](https://learn.microsoft.com/dotnet/api/system.text.json?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
