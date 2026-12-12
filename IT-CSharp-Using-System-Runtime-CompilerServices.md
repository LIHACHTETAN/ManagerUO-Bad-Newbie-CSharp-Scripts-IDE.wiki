[Українська](CSharp-Using-System-Runtime-CompilerServices) · [Русский](RU-CSharp-Using-System-Runtime-CompilerServices) · [English](EN-CSharp-Using-System-Runtime-CompilerServices) · [Deutsch](DE-CSharp-Using-System-Runtime-CompilerServices) · [Français](FR-CSharp-Using-System-Runtime-CompilerServices) · [Italiano](IT-CSharp-Using-System-Runtime-CompilerServices) · [Español](ES-CSharp-Using-System-Runtime-CompilerServices) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-CompilerServices) · [日本語](JA-CSharp-Using-System-Runtime-CompilerServices) · [한국어](KO-CSharp-Using-System-Runtime-CompilerServices)

# `using System.Runtime.CompilerServices;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Espone attributi e utilità usati dal compilatore e dal runtime.

Tipo rappresentativo `CallerMemberNameAttribute`.

## Quando usarlo

Applica `[CallerMemberName]` a un parametro facoltativo per passare automaticamente al logger il nome del membro chiamante.

## Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.CompilerServices;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Diagnostics.Contracts.dll`, `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

## Esempio breve · .cs

```csharp
using System.Runtime.CompilerServices;

System.Console.WriteLine(typeof(CallerMemberNameAttribute).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.CompilerServices;
using System;

void ShowCaller([CallerMemberName] string caller = "") => Console.WriteLine(caller);
void Update() => ShowCaller();
Update();
```

## Argomenti correlati

- [Microsoft Learn · System.Runtime.CompilerServices](https://learn.microsoft.com/dotnet/api/system.runtime.compilerservices?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
