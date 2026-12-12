[Українська](CSharp-Engine-Libraries) · [Русский](RU-CSharp-Engine-Libraries) · [English](EN-CSharp-Engine-Libraries) · [Deutsch](DE-CSharp-Engine-Libraries) · [Français](FR-CSharp-Engine-Libraries) · [Italiano](IT-CSharp-Engine-Libraries) · [Español](ES-CSharp-Engine-Libraries) · [繁體中文](ZH-TW-CSharp-Engine-Libraries) · [日本語](JA-CSharp-Engine-Libraries) · [한국어](KO-CSharp-Engine-Libraries)

# Librerie del motore C#

[Spazi dei nomi C#](IT-CSharp-Using-Index)

Gli script vengono eseguiti su .NET 10. Gli assembly disponibili dipendono dal processo che richiede la compilazione. Il client autonomo, la sessione in background e l’editor offline possono fornire riferimenti diversi.

Per le azioni di gioco usa l’API pubblica `UO.*` di `ClassicUO.CSharp.dll`. L’editor offline verifica sintassi e tipi. Le azioni di gioco richiedono una sessione attiva. `InjectionScript.dll` contiene il livello di compatibilità `InjectionScript.Runtime`.

- [Comandi di gioco `UO`](IT-Runtime-API-Alphabetical-Index)
- [Assembly e NuGet](IT-CSharp-Libraries-NuGet)

Il motore importa automaticamente questi spazi dei nomi negli script `.csx`.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
```

`using` rende accessibili i nomi degli assembly già referenziati. Per aggiungere una DLL, usa `#r` se l’host lo supporta o aggiungi un riferimento nel file `.csproj`. Per `System.Globalization` e `System.Text.RegularExpressions` in genere basta una direttiva `using`.

## Esempio con la libreria standard

```csharp
using System.Globalization;
using System.Text.RegularExpressions;

int amount = int.Parse(Regex.Match("ore: 123", @"\d+").Value, CultureInfo.InvariantCulture);
UO.Print(amount.ToString(CultureInfo.InvariantCulture));
```

Stampa `123` nell’output dello script.

## Assembly interni della distribuzione

`cuo.dll`, `cuoapi.dll`, `ClassicUO.Assets.dll`, `ClassicUO.IO.dll`, `ClassicUO.Renderer.dll` e `ClassicUO.Utility.dll` appartengono al client e al motore. `ClassicUO.Manager.Core.dll`, `ClassicUO.SessionHost.dll` e `ClassicUO.SessionTools.dll` supportano Manager, le sessioni in background e l’editor. I tipi interni possono cambiare tra le versioni.

## Documentazione delle librerie

- [.NET 10 · Microsoft Learn](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [FNA · Microsoft.Xna.Framework](https://fna-xna.github.io/)
- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
