[Українська](CSharp-Using-System-Net-Http-Json) · [Русский](RU-CSharp-Using-System-Net-Http-Json) · [English](EN-CSharp-Using-System-Net-Http-Json) · [Deutsch](DE-CSharp-Using-System-Net-Http-Json) · [Français](FR-CSharp-Using-System-Net-Http-Json) · [Italiano](IT-CSharp-Using-System-Net-Http-Json) · [Español](ES-CSharp-Using-System-Net-Http-Json) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http-Json) · [日本語](JA-CSharp-Using-System-Net-Http-Json) · [한국어](KO-CSharp-Using-System-Net-Http-Json)

# `using System.Net.Http.Json;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Serializza il corpo delle richieste HTTP e deserializza le risposte JSON.

Tipo rappresentativo `JsonContent`.

## Quando usarlo

Usa `JsonContent.Create` per convertire dati tipizzati in un corpo HTTP JSON e controllare il risultato prima dell’invio.

## Disponibilità nel motore

- Direttiva esplicita `using System.Net.Http.Json;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.Http.Json.dll`

## Esempio breve · .cs

```csharp
using System.Net.Http.Json;

System.Console.WriteLine(typeof(JsonContent).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.Http.Json;
using System;

using var content = JsonContent.Create(new { Count = 3 });
Console.WriteLine(await content.ReadAsStringAsync());
```

## Argomenti correlati

- [Microsoft Learn · System.Net.Http.Json](https://learn.microsoft.com/dotnet/api/system.net.http.json?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
