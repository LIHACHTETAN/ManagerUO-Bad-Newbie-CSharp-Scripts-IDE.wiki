[Українська](CSharp-Using-System-Text-Json-Nodes) · [Русский](RU-CSharp-Using-System-Text-Json-Nodes) · [English](EN-CSharp-Using-System-Text-Json-Nodes) · [Deutsch](DE-CSharp-Using-System-Text-Json-Nodes) · [Français](FR-CSharp-Using-System-Text-Json-Nodes) · [Italiano](IT-CSharp-Using-System-Text-Json-Nodes) · [Español](ES-CSharp-Using-System-Text-Json-Nodes) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json-Nodes) · [日本語](JA-CSharp-Using-System-Text-Json-Nodes) · [한국어](KO-CSharp-Using-System-Text-Json-Nodes)

# `using System.Text.Json.Nodes;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Fornisce un albero JSON modificabile per aggiornamenti mirati.

Tipo rappresentativo `JsonObject`.

## Quando usarlo

Usa `JsonObject` per aggiornare un campo in memoria prima di riscrivere l’intera struttura JSON.

## Disponibilità nel motore

- Direttiva esplicita `using System.Text.Json.Nodes;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Text.Json.dll`

## Esempio breve · .cs

```csharp
using System.Text.Json.Nodes;

System.Console.WriteLine(typeof(JsonObject).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Text.Json.Nodes;
using System;

var item = new JsonObject { ["count"] = 3 };
item["count"] = 4;
Console.WriteLine(item["count"]!.GetValue<int>());
```

## Argomenti correlati

- [Microsoft Learn · System.Text.Json.Nodes](https://learn.microsoft.com/dotnet/api/system.text.json.nodes?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
