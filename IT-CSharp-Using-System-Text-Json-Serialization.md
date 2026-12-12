[Українська](CSharp-Using-System-Text-Json-Serialization) · [Русский](RU-CSharp-Using-System-Text-Json-Serialization) · [English](EN-CSharp-Using-System-Text-Json-Serialization) · [Deutsch](DE-CSharp-Using-System-Text-Json-Serialization) · [Français](FR-CSharp-Using-System-Text-Json-Serialization) · [Italiano](IT-CSharp-Using-System-Text-Json-Serialization) · [Español](ES-CSharp-Using-System-Text-Json-Serialization) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json-Serialization) · [日本語](JA-CSharp-Using-System-Text-Json-Serialization) · [한국어](KO-CSharp-Using-System-Text-Json-Serialization)

# `using System.Text.Json.Serialization;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Controlla i nomi JSON, i convertitori e i contratti creati tramite generazione del codice sorgente.

Tipo rappresentativo `JsonPropertyNameAttribute`.

## Quando usarlo

Imposta `JsonPropertyName` se un campo JSON deve conservare il nome esterno anche dopo aver rinominato la proprietà C#.

## Disponibilità nel motore

- Direttiva esplicita `using System.Text.Json.Serialization;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Text.Json.dll`

## Esempio breve · .cs

```csharp
using System.Text.Json.Serialization;

System.Console.WriteLine(typeof(JsonPropertyNameAttribute).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Text.Json.Serialization;
using System;

var value = new Reading(3);
Console.WriteLine(System.Text.Json.JsonSerializer.Serialize(value));
record Reading([property: JsonPropertyName("count")] int Count);
```

## Argomenti correlati

- [Microsoft Learn · System.Text.Json.Serialization](https://learn.microsoft.com/dotnet/api/system.text.json.serialization?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
